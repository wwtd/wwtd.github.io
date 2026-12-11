---
title: esp-32的SDR初体验
date: 2026-12-05 20:00:00
tags:
  - esp32-c6
  - SDR
  - Zephyr
  - MCU
---

# 前言
最近看到了两个很有意思的项目，[esp-sdr-zephyr](https://github.com/cyber-murmel/esp-sdr-zephyr)和[esp-sdr](https://github.com/ESPARGOS/esp-sdr).
大致意思是，社区发现了esp32的工厂模式，可以直接以I/Q形式读写射频信号。裸I/Q读写，就意味着可以做SDR软件定义无线电。虽然射频性能有限，但是esp32社区流行度高，成本低，也不失为一个好的研究target。
本文将由如下几个部分组成
- 硬件介绍
- bring-up
- Zephyr移植与简单的应用
- esp32工厂模式
- SDR部分

# 硬件介绍
这次使用的硬件是[Seeed Studio ](https://wiki.seeedstudio.com/cn/xiao_esp32c6_getting_started/)，其使用的是ESP32-C6FH4模组，主要特点有
- 2个32位RISC-V内核（高性能core最高160MHz，低功耗核最高20MHz）；
- 512KB片上SRAM；
- 4MB Flash；
- 无线协议支持2.4GHz Wi-Fi6、Bluetooth LE 5.0、Zigbee、Thread、IEEE 802.15.4；
- 片上外设有UART 1、LP_UART 1、IIC 1、LP_IIC 1、SPI 1、SDIO 1、GPIO（PWM） 11、ADC 7；
- 体积小巧，整板仅 21 × 17.8 mm；
- 支持Type-C 5V 或 3.7V 电池供电；
- 功耗低，3.8V 下 Modem-sleep、Light-sleep、Deep-sleep 的典型电流分别为 30 mA、3.1 mA、15 μA；
- 工作温度范围 -40°C ~ 85°C

我实际的硬件拓扑如图
```
┌────────────────────────┐                      ┌────────────────────────┐
│       Host: eq59       │     C-to-C cable     │    Seeed XIAO ESP32    │
│        USB host        │                      │       USB device       │
│  [USB-C]◀══════════════╪══════════════════════╪══════════════▶[USB-C]  │
│       5V supply        │  USB 2.0 · 5V · GND  │       CDC serial       │
└────────────────────────┘                      └────────────────────────┘
```
# bring-up

## ESP32-C6启动流程
首先明确的是，ESP32-C6FH4正常情况下只支持内置的4MB SPI Flash一种启动介质。
同时支持另一种Download Boot，但这不算是一种启动介质，ROM在等待host灌数据进去，Download Boot支持UART0、USB-Serial-JTAG、SDIO三个通道。
- GPIO9默认内部弱上拉，悬空的时候默认就是1，所以正常上电就是从flash启动。
- GPIO9在XIAO上，对应到背面的BOOT引脚，如果要拉低可以使用镊子短接到GND。
- GPIO8在XIAO上，是一直上拉的。
{% asset_img esp32-c6-boot.png %}
{% asset_img XIAO-GPIO8.png %}
上述内容与ESP32-C6模组相关的内容可以参考[datasheet](https://documentation.espressif.com/esp32-c6_datasheet_cn.pdf)
与XIAO硬件相关的部分，可以参考[原理图](https://files.seeedstudio.com/wiki/SeeedStudio-XIAO-ESP32C6/XIAO_ESP32_C6_v1.0_SCH_260114.pdf)
综上，对于我们手边的XIAO C6，正常BOOT就是使用flash启动的，如果需要使用Download Boot模式，需要短接BOOT到GND。
而BROM具体的选择逻辑可以通过[TRM](https://documentation.espressif.com/esp32-c6_technical_reference_manual_cn.pdf)的这个图来总体看到
{% asset_img esp32-c6-boot1.png %}

需要注意的是，boot config生效的时间是服从如下逻辑的，像深睡眠唤醒是不会更改boot config的。
|操作|结果|
|----|---|
|上电/EN复位，BOOT悬空|GPIO9=1 → SPI Boot|
|上电/EN复位，BOOT拉低|GPIO9=0（GPIO8=1）→ Download Boot|
|运行中拉低 BOOT，不复位|无影响|
|深睡眠唤醒（RTC store 有效）|直接跳回 app，不采样|

这里面简单描述一下，关于Download Boot，固件的下载协议是做在BROM里的，不依赖flash的任何内容，所以不管什么情况下把flash里的固件搞坏了，都可以通过三个Download Boot通道救援。XIAO板子而言，USB通道是直连在type-C接口使用最方便，UART的D6/D7也有引脚引出可以作为备选，SDIO的数据线引出不完整只有DATA1-3实际不可用。没有找到三条通道之间的优先级或者其他描述。

### 初试程序烧录
本章只做一件事——把一个极简的blinky程序从源码编译并烧录到ESP32-C6，尽量少的使用ESP-IDF框架，希望大部分环境掌握在自己手里。整个过程分三段构建，再加一段调试验证：
1. `gcc交叉编译`：C/汇编 → ELF；
2. `elf2image`：ELF → ROM认可的`0xE9`镜像；
3. `刷写到flash`：bin → flash `0x0`，复位后 ROM 直接加载；
4. `debug`：用 USB-Serial/JTAG + OpenOCD/GDB 停住、单步、看寄存器/内存。

三段里唯一“[厂商定制](https://docs.espressif.com/projects/esptool/en/latest/esp32c6/advanced-topics/firmware-image-format.html)”的是第2段；第1段是标准RISC-V交叉编译，第3段是芯片[文档化](https://docs.espressif.com/projects/esptool/en/latest/esp32c6/advanced-topics/serial-protocol.html)的ROM下载协议。
#### 1.1 工具链
C6 的 HP 核是 32 位 RISC-V（RV32IMAC），用 `riscv32-esp-elf-gcc`。先把工具链、esptool、调试器的关系理清：
| 组件 | 作用 | 谁维护 | 本章是否必须 |
|---|---|---|---|
| `riscv32-esp-elf-gcc` | GNU 交叉工具链（GCC + binutils + newlib），带 Espressif 的补丁/多库 | Espressif，基于 upstream | 必须 |
| esptool | 主机侧 `elf2image` / flash 下载 | Espressif | 必须 |
| OpenOCD + GDB | JTAG 调试（第 4 节） | OpenOCD 社区 / Espressif 打包；GDB 来自 Espressif | 调试阶段必须 |
| ESP-IDF | SDK / 构建系统 | Espressif | **不需要** |

`riscv32-esp-elf-gcc` 不是 ESP-IDF 源码的一部分，而是独立发布的工具链；ESP-IDF 的安装器只是代为下载。社区也有 upstream 的 `riscv32-unknown-elf-gcc`、LLVM/clang + lld，能编这段 freestanding 代码；但 ESP-IDF 官方支持 Espressif 的工具链，本章也用它，避免链接/ABI 细节不一致。
结论：完整的 ESP-IDF 不需要。最小环境是 **工具链 + esptool**；因为本章有 debug，再加 **OpenOCD + GDB**。下面把这四样装在 `~/tools/esp-c6`，互不依赖 IDF。
##### 安装
本文用 x86_64 Linux；其他主机换对应资产。
```bash
mkdir -p ~/tools/esp-c6 && cd ~/tools/esp-c6

# 1) 工具链：GCC 16.2.0
curl -LO https://github.com/espressif/crosstool-NG/releases/download/esp-16.2.0_20261109/riscv32-esp-elf-16.2.0_20261109-x86_64-linux-gnu.tar.xz
tar -xf riscv32-esp-elf-16.2.0_20261109-x86_64-linux-gnu.tar.xz

# 2) esptool 5.7.0
python3 -m venv venv
venv/bin/pip install esptool==5.7.0

# 3) OpenOCD 0.12.0-esp32-20260831
curl -LO https://github.com/espressif/openocd-esp32/releases/download/v0.12.0-esp32-20260831/openocd-esp32-linux-amd64-0.12.0-esp32-20260831.tar.gz
tar -xzf openocd-esp32-linux-amd64-0.12.0-esp32-20260831.tar.gz

# 4) GDB 17.1
curl -LO https://github.com/espressif/binutils-gdb/releases/download/esp-gdb-v17.1_20260402/riscv32-esp-elf-gdb-17.1_20260402-x86_64-linux-gnu.tar.gz
tar -xzf riscv32-esp-elf-gdb-17.1_20260402-x86_64-linux-gnu.tar.gz
```
加 PATH（可以写进 `~/.bashrc`）：
```bash
export PATH=$HOME/tools/esp-c6/riscv32-esp-elf/bin:$HOME/tools/esp-c6/venv/bin:$HOME/tools/esp-c6/openocd-esp32/bin:$HOME/tools/esp-c6/riscv32-esp-elf-gdb/bin:$PATH
export OPENOCD_SCRIPTS=$HOME/tools/esp-c6/openocd-esp32/share/openocd/scripts
```
检查：
```bash
riscv32-esp-elf-gcc --version   # 16.2.0
esptool version                 # 5.7.0
openocd --version               # 0.12.0-esp32-20260831
riscv32-esp-elf-gdb --version   # 17.1
```
#### 1.2 文件布局
这一节的工程只有四个文件：
```
xiao-c6-blinky/
  start.S      # 启动代码：清 .bss、设 sp、call main
  blinky.c     # GPIO15 翻转
  linker.ld    # 链接脚本：0x40800000，512K
  Makefile     # 编译、elf2image、flash、debug
```
#### 1.3 链接脚本
C6 的 512KB SRAM 在 `0x40800000`–`0x40880000`（[TRM](https://documentation.espressif.com/esp32-c6_technical_reference_manual_cn.pdf) 内存映射）。我们的代码链接到 SRAM，而不是 flash：C6 的 SPI Boot（Normal Flash Boot）不是 XIP——ROM 从 flash `0x0` 读镜像，按镜像里记录的 load address 把内容加载到 RAM，再跳到入口（[TRM Figure 9.2-1](https://documentation.espressif.com/esp32-c6_technical_reference_manual_cn.pdf)）。镜像头/段表怎么组织、ROM 具体怎么搬，2.1–2.2 会拆开讲；这里只需要知道：链接脚本给的地址会变成镜像里的 load address。
```ld
ENTRY(_start)

MEMORY
{
    sram (rwx) : ORIGIN = 0x40800000, LENGTH = 512K
}

SECTIONS
{
    .text : {
        KEEP(*(.text.start))
        *(.text*)
        *(.rodata*)
    } > sram

    .data : {
        *(.data*)
        *(.sdata*)
    } > sram

    .bss (NOLOAD) : {
        __bss_start = .;
        *(.bss*)
        *(.sbss*)
        *(COMMON)
        __bss_end = .;
    } > sram

    _stack_top = ORIGIN(sram) + LENGTH(sram) - 16;
}
```
关键点：
- `ENTRY(_start)`：ELF 的入口，后面 `elf2image` 会把它写进镜像头。
- `ORIGIN = 0x40800000`：段的 load address；所有段都在 SRAM；ROM 按这个地址加载（2.1–2.2 展开）。
- `.text.start` 放最前：`_start` 落在镜像起始处，方便看；入口是显式指定的，不是必须。
- `_stack_top` 取 SRAM 末尾减 16，保证 16 字节对齐；`_start` 里把 `sp` 设过去。
- `.bss` 是 `NOLOAD`，不占镜像；`_start` 负责清零。
- 这里没有 FLASH 区域是故意的：flash `0x0` 是 `esptool write-flash 0x0` 的存储位置，不是代码的运行地址；镜像格式和 ROM 的加载逻辑在 2.1–2.2 展开。

#### 1.4 启动代码
```asm
    .section .text.start, "ax", @progbits
    .global _start
    .type _start, @function
_start:
    /* zero .bss */
    la      t0, __bss_start
    la      t1, __bss_end
1:  bgeu    t0, t1, 2f
    sw      zero, 0(t0)
    addi    t0, t0, 4
    j       1b

2:  la      sp, _stack_top
    call    main

3:  j       3b
    .size _start, . - _start
```
这段代码里没有跟中断相关的内容：一方面，blinky只是翻转GPIO，不需要中断；另一方面，RISC-V和ARM不同，不要求把中断向量表固定放在镜像最前面——要用中断时由`mtvec`指向表，表可以放在SRAM里。没有libc`main`不返回。
#### 1.5 blinky
```c
#include <stdint.h>

/*
 * ESP32-C6 GPIO base is 0x60091000 (NOT 0x60004000 like ESP32-C3).
 * See IDF: components/soc/esp32c6/register/soc/reg_base.h
 *
 * XIAO ESP32C6 user LED: +3V3 -- R25 1.5K -- D4 -- GPIO15
 * => active low: drive GPIO15 low to turn it on.
 */
#define GPIO_BASE        0x60091000u
#define GPIO_OUT_W1TS    (GPIO_BASE + 0x08u)
#define GPIO_OUT_W1TC    (GPIO_BASE + 0x0Cu)
#define GPIO_ENABLE_W1TS (GPIO_BASE + 0x24u)

#define LED_PIN 15u

static inline void reg_write(uint32_t addr, uint32_t val)
{
    *(volatile uint32_t *)addr = val;
}

static void delay(volatile uint32_t n)
{
    while (n--)
        __asm__ volatile("nop");
}

int main(void)
{
    reg_write(GPIO_ENABLE_W1TS, 1u << LED_PIN);

    for (;;) {
        reg_write(GPIO_OUT_W1TC, 1u << LED_PIN); /* LED on  */
        delay(3000000);
        reg_write(GPIO_OUT_W1TS, 1u << LED_PIN); /* LED off */
        delay(3000000);
    }
}
```
需要解释的有：
- **GPIO base 是 `0x60091000`**，不要写错，写错地址不会报错，但灯不亮。
- LED是低电平点亮（原理图：3V3 → R25 → D4 → GPIO15），所以 `OUT_W1TC`是亮，`OUT_W1TS`是灭。
- 没有配IO MUX：GPIO15复位后的默认功能就是GPIO15；只需要使能输出。

#### 1.6 Makefile
```make
# 独立工具链 + esptool + OpenOCD/GDB，默认装在 ~/tools/esp-c6
TOOLS         ?= $(HOME)/tools/esp-c6
TOOLCHAIN     ?= $(TOOLS)/riscv32-esp-elf/bin
CC            := $(TOOLCHAIN)/riscv32-esp-elf-gcc
PYTHON        ?= $(TOOLS)/venv/bin/python
ESPTOOL       ?= $(PYTHON) -m esptool
OPENOCD       ?= $(TOOLS)/openocd-esp32/bin/openocd
OPENOCD_SCRIPTS ?= $(TOOLS)/openocd-esp32/share/openocd/scripts
GDB           ?= $(TOOLS)/riscv32-esp-elf-gdb/bin/riscv32-esp-elf-gdb

PORT ?= /dev/ttyACM0

CFLAGS  := -march=rv32imac -mabi=ilp32 -O2 -g3 -Wall -Wextra \
           -ffreestanding -fno-builtin -nostdlib -nostartfiles
LDFLAGS := -T linker.ld -Wl,--build-id=none -Wl,-Map=blinky.map

all: blinky.bin

blinky.elf: start.S blinky.c linker.ld
	$(CC) $(CFLAGS) $(LDFLAGS) -o $@ start.S blinky.c

blinky.bin: blinky.elf
	$(ESPTOOL) --chip esp32c6 elf2image \
		--flash-mode dio --flash-freq 80m --flash-size 4MB \
		-o $@ $<

flash: blinky.bin
	$(ESPTOOL) --chip esp32c6 -p $(PORT) write-flash 0x0 $<

flash-force: blinky.bin
	$(ESPTOOL) --chip esp32c6 -p $(PORT) --before usb-reset write-flash 0x0 $<

flash-manual: blinky.bin
	$(ESPTOOL) --chip esp32c6 -p $(PORT) --before no-reset write-flash 0x0 $<

backup:
	$(ESPTOOL) --chip esp32c6 -p $(PORT) read-flash 0x0 0x400000 backup-4mb.bin

restore: backup-4mb.bin
	$(ESPTOOL) --chip esp32c6 -p $(PORT) --before usb-reset write-flash 0x0 backup-4mb.bin

restore-manual: backup-4mb.bin
	$(ESPTOOL) --chip esp32c6 -p $(PORT) --before no-reset write-flash 0x0 backup-4mb.bin

openocd:
	$(OPENOCD) -s $(OPENOCD_SCRIPTS) -f board/esp32c6-builtin.cfg

gdb: blinky.elf
	$(GDB) -q -ex "target extended-remote :3333" $<

clean:
	rm -f blinky.elf blinky.bin blinky.map

.PHONY: all flash flash-force flash-manual backup restore restore-manual openocd gdb clean
```
工具默认装在 `~/tools/esp-c6`；换路径覆盖 `TOOLS`：
```bash
make TOOLS=/path/to/esp-c6
```
调试用两个终端：
```bash
make openocd   # 终端 1
make gdb       # 终端 2
```
#### 1.7 编译与检查
```bash
make blinky.elf
```
检查：
```bash
riscv32-esp-elf-readelf -h blinky.elf | grep Entry
riscv32-esp-elf-readelf -l blinky.elf
```
应该看到：
```
Entry point address: 0x40800000
LOAD  0x001000 0x40800000 0x40800000 0x00062 0x00062 R E 0x1000
```
`LOAD` 段的 VMA 是 `0x40800000`，长度 0x62；入口也是 `0x40800000`。后面镜像里的 segment 会按 4 字节对齐成 0x64，以 `image-info` 为准。
编译参数：
```
-march=rv32imac -mabi=ilp32 -O2 -g3 -ffreestanding -fno-builtin -nostdlib -nostartfiles
```
- `rv32imac`：C6 HP 核的指令集；`ilp32`：32 位 ABI。
- `-ffreestanding -fno-builtin`：没有 libc，别让编译器把 `memcpy` 之类替换成库调用。
- `-nostdlib -nostartfiles`：不链接 crt0/libc；`_start`、栈、`.bss` 都由我们自己提供。
- 要看源码级单步，把 `-O2` 换成 `-Og`；Makefile 已经带 `-g3`，不加 `-g3` 只剩符号断点、寄存器和反汇编。

## 2. ELF → bin
先把这个 bin 做出来。1.6 的 Makefile 里已经有 `blinky.bin` 目标：
```bash
make blinky.bin
```
它调用 `esptool elf2image`，把 `blinky.elf` 包成 ROM 认识的镜像。下面拆这个文件。
### 2.1 ROM 要的是什么
ROM 不解析 ELF。SPI Boot 时它从 flash `0x0` 读一个**厂商镜像**，格式是文档化的（[esptool: Firmware Image Format](https://docs.espressif.com/projects/esptool/en/latest/esp32c6/advanced-topics/firmware-image-format.html)）：
```
+-----------------------------+
| 8-byte header               |  E9, seg count, flash mode, flash size/freq, entry
+-----------------------------+
| 16-byte extended header     |  WP pin, drive, chip ID, min/max revision, hash flag
+-----------------------------+
| segment 0 header (8 bytes)  |  load addr, length
| segment 0 data              |
+-----------------------------+
| ...                         |
+-----------------------------+
| checksum (1 byte)           |  0xEF seed XOR all data bytes
+-----------------------------+
| SHA256 digest (32 bytes)    |  optional; esptool appends by default
+-----------------------------+
```
对 C6 来说，扩展头里的 chip ID 是 13；`elf2image` 会填。`image-info` 可以直接看：
```bash
esptool --chip esp32c6 image-info blinky.bin
```
输出：
```
Entry point: 0x40800000
Segments: 1
  0: 0x00064 @ 0x40800000
Checksum: 0x9e (valid)
```
### 2.2 blinky.bin 拆开看
整个镜像 176 字节，全部 dump 出来：
```console
$ xxd blinky.bin
00000000: e901 0220 0000 8040 ee00 0000 0d00 0000  ... ...@........
00000010: 00ff ff00 0000 0001 0000 8040 6400 0000  ...........@d...
00000020: 9702 0000 9382 2206 1703 0000 1303 a305  ......".........
00000030: 63f6 6200 23a0 0200 9102 ddbf 1701 0800  c.b.#...........
00000040: 1301 41fd 1120 01a0 b717 0960 a166 b715  ..A.. .....`.f..
00000050: 0960 3716 0960 d4d3 b105 2106 b7c7 2d00  .`7..`....!...-.
00000060: 94c1 9387 f76b 0100 3e87 fd17 6dff b7c7  .....k..>...m...
00000070: 2d00 14c2 9387 f76b 0100 3e87 fd17 6dff  -......k..>...m.
00000080: f1bf 0000 0000 0000 0000 0000 0000 009e  ................
00000090: 714c 6c70 a896 72af 295d c1be 4786 0219  qLlp..r.)]..G...
000000a0: c78c 031d 79ec d9d7 d3d7 8510 9500 8443  ....y..........C
```
按偏移拆：
| 偏移 | 长度 | 内容 |
| --- | --- | --- |
| `0x00` | 8 | image header |
| `0x08` | 16 | extended header |
| `0x18` | 8 | segment header |
| `0x20` | `0x64` | segment data |
| `0x84` | 11 | padding，全 `00` |
| `0x8f` | 1 | checksum = `0x9e` |
| `0x90` | 32 | SHA-256 |
| 合计 | 176 (`0xb0`) | |

176 = 8（image header）+ 16（extended header）+ 8（segment header）+ `0x64`（segment data）+ 11（padding）+ 1（checksum）+ 32（SHA-256）。
下面逐段对照 [esptool: Firmware Image Format](https://docs.espressif.com/projects/esptool/en/latest/esp32c6/advanced-topics/firmware-image-format.html)。
#### 2.2.1 8 字节 image header（`0x00`–`0x07`）
```text
e9 01 02 20 | 00 00 80 40
```
| 偏移 | 字节 | 文档字段 | 实际值 |
| --- | --- | --- | --- |
| `0x00` | `e9` | magic | 固定 `0xE9` |
| `0x01` | `01` | segment 数量 | 1 个 |
| `0x02` | `02` | SPI flash mode | DIO |
| `0x03` | `20` | 高 4 位 flash size，低 4 位 freq | 4MB，80MHz |
| `0x04`–`0x07` | `00 00 80 40` | entry point | `0x40800000` |

`esptool` 的 `image-info` 输出可以直接对上：
```console
$ esptool --chip esp32c6 image-info blinky.bin
...
Entry point: 0x40800000
Segments: 1
Flash size: 4MB
Flash freq: 80m
Flash mode: DIO
```
#### 2.2.2 16 字节 extended header（`0x08`–`0x17`）
```text
ee 00 00 00 | 0d 00 | 00 | 00 00 | ff ff | 00 00 00 00 | 01
```
| 绝对偏移 | 字节 | 文档字段（相对扩展头） | 实际含义 |
| --- | --- | --- | --- |
| `0x08` | `ee` | byte 0：WP pin | `0xEE` = 禁用写保护 |
| `0x09`–`0x0b` | `00 00 00` | byte 1–3：SPI pin drive | 全 0 |
| `0x0c`–`0x0d` | `0d 00` | byte 4–5：chip ID | `0x000D` = ESP32-C6 |
| `0x0e` | `00` | byte 6：min rev（旧字段） | 0 |
| `0x0f`–`0x10` | `00 00` | byte 7–8：min rev full | v0.0 |
| `0x11`–`0x12` | `ff ff` | byte 9–10：max rev full | v655.35 |
| `0x13`–`0x16` | `00 00 00 00` | byte 11–14：reserved | 未用 |
| `0x17` | `01` | byte 15：hash appended | 后面有 SHA-256 |

`image-info` 的扩展头部分：
```console
WP pin: 0xee (disabled)
Chip ID: 13 (ESP32-C6)
Minimal chip revision: v0.0, (legacy min_rev = 0)
Maximal chip revision: v655.35
```
`0x17` 的 `01` 很关键：它告诉 ROM“checksum 后面还有 32 字节 SHA-256”。`esptool elf2image` 默认会加，`--dont-append-digest` 可以去掉；去掉时这个字节会变成 `00`，文件也少 32 字节。
#### 2.2.3 segment header（`0x18`–`0x1f`）
```text
00 00 80 40 | 64 00 00 00
```
| 偏移 | 字节 | 含义 |
| --- | --- | --- |
| `0x18`–`0x1b` | `00 00 80 40` | load address = `0x40800000` |
| `0x1c`–`0x1f` | `64 00 00 00` | segment size = `0x64` |
| `0x20` | `97 02 00 00 ...` | segment data 开始 |

`image-info` 里的 `File offs 0x00000018` 指的是 **segment header** 的偏移，不是数据偏移；数据实际从 `0x20` 开始：
```console
Segment   Length   Load addr   File offs  Memory types
-------  -------  ----------  ----------  ------------
      0  0x00064  0x40800000  0x00000018  DRAM, BYTE_ACCESSIBLE, IRAM
```
注意长度是 `0x64`，而 ELF 里这个 LOAD 的 `FileSiz` 是 `0x62`。差 2 字节是 segment data 按 4 字节对齐补的 `00`，在 `0x82`–`0x83`。
#### 2.2.4 segment data（`0x20`–`0x83`）和 objcopy 的对照
先看 ELF 的 program header：
```console
$ riscv32-esp-elf-readelf -l blinky.elf
...
  LOAD           0x001000 0x40800000 0x40800000 0x00062 0x00062 R E 0x1000
```
这里只有一个可加载段：文件偏移 `0x1000`，VMA/PA 都是 `0x40800000`，长度 `0x62`。`RISCV_ATTRIBUT` 不是 `PT_LOAD`，不会被加载；`GNU_STACK` 也不占文件内容。
用 objcopy 把它拍平：
```console
$ riscv32-esp-elf-objcopy -O binary blinky.elf /tmp/blinky.raw.bin
$ xxd /tmp/blinky.raw.bin
00000000: 9702 0000 9382 2206 1703 0000 1303 a305  ......".........
00000010: 63f6 6200 23a0 0200 9102 ddbf 1701 0800  c.b.#...........
00000020: 1301 41fd 1120 01a0 b717 0960 a166 b715  ..A.. .....`.f..
00000030: 0960 3716 0960 d4d3 b105 2106 b7c7 2d00  .`7..`....!...-.
00000040: 94c1 9387 f76b 0100 3e87 fd17 6dff b7c7  .....k..>...m...
00000050: 2d00 14c2 9387 f76b 0100 3e87 fd17 6dff  -......k..>...m...
00000060: f1bf                                     ..
```

大小是 98 字节 = `0x62`。再看 blob 里从 `0x20` 开始的 segment data：

```console
$ stat -c '%s' blinky.bin /tmp/blinky.raw.bin
176
98

$ cmp <(dd if=blinky.bin bs=1 skip=$((0x20)) count=$((0x62)) status=none) \
      /tmp/blinky.raw.bin && echo "payload[0x62] == objcopy"
payload[0x62] == objcopy
```
前 `0x62` 字节完全一样；blob 里多出来的 `0x82`–`0x83` 是 `00 00`，把 `0x62` 对齐到 4 的倍数 `0x64`。从完整 dump 的 `0x80` 行也能看到：
`0x80`–`0x81` 是最后一条 16 位指令 `f1bf`，`0x82`–`0x83` 是补齐的 `00 00`；`0x8f` 的 `9e` 是 checksum。
所以 **objcopy 的数据 = 镜像里的 payload**，但 objcopy 文件本身不是 ROM 镜像：
- `elf2image` 不是先跑 objcopy 再包壳；它直接读 ELF 的 `PT_LOAD`，拿每个段的 load address、size、data。
- `objcopy -O binary` 只保留“内容”，丢掉 load address、segment 边界和入口；多个 `PT_LOAD` 会被拼成一个平坦 blob，地址信息全没了。
- 镜像用 8 字节 segment header 把 load address 和 size 写回去；ROM 按这个表把数据搬到 `0x40800000`，再从 image header 的 entry 跳过去。
- 所以 raw blob 不能直接烧到 `0x0`：ROM 看到第一个字节 `97` 而不是 `0xE9`，不会当成启动镜像。第 2.3 节展开这一点。
#### 2.2.5 footer（`0x84`–`0xaf`）：checksum + SHA-256
完整 dump 的末尾：
```text
00000080: f1bf 0000 0000 0000 0000 0000 0000 009e
00000090: 714c 6c70 a896 72af 295d c1be 4786 0219
000000a0: c78c 031d 79ec d9d7 d3d7 8510 9500 8443
```
拆开：
| 偏移 | 长度 | 内容 |
| --- | --- | --- |
| `0x84`–`0x8e` | 11 | 全 `00` 填充 |
| `0x8f` | 1 | checksum = `0x9e` |
| `0x90`–`0xaf` | 32 | SHA-256 |

文档只规定了 footer 里有 checksum 和可选 SHA-256；checksum 的具体算法在 esptool 源码里：对全部 segment data 逐字节 XOR，初值 `0xEF`。这里 segment data 是 `0x64` 字节（含 2 字节对齐），算出来正好是 `0x9e`：
```console
$ python3 - <<'EOF'
d = open("blinky.bin", "rb").read()
c = 0xEF
for b in d[0x20:0x20+0x64]:
    c ^= b
print(hex(c), hex(d[0x8f]))
EOF
0x9e 0x9e
```
`0x84`–`0x8e` 的 11 字节填充是为了让 checksum 落在 `0x8f`，这样 SHA-256 从 16 字节对齐的 `0x90` 开始。`0x17` 的 `01` 表示这个 digest 存在；它是对 `0x00`–`0x8f`（包括 header、segment、checksum、填充）算的 SHA-256：
```console
$ head -c $((0x90)) blinky.bin | sha256sum
714c6c70a89672af295dc1be47860219c78c031d79ecd9d7d3d7851095008443  -

$ tail -c 32 blinky.bin | xxd -p
714c6c70a89672af295dc1be47860219c78c031d79ecd9d7d3d785109500
8443
```
和 `image-info` 的结论一致：
```console
Checksum: 0x9e (valid)
Validation hash: 714c6c70a89672af295dc1be47860219c78c031d79ecd9d7d3d7851095008443 (valid)
```
#### 2.2.6 把 `elf2image` 的动作串起来
1. 读 ELF 的 `PT_LOAD`：这里得到 load `0x40800000`、size `0x62`、data；`RISCV_ATTRIBUT` 不是 `PT_LOAD`，忽略。
2. 写 8 字节 image header：magic `0xE9`、segment 数、CLI 给的 flash mode/size/freq、ELF entry `0x40800000`。
3. 写 16 字节 extended header：chip ID 13、min/max revision、WP pin、pin drive、hash flag。
4. 写 segment header（load + padded size）和 data；`0x62` 补到 `0x64`。
5. 算 checksum（`0xEF` 起 XOR segment data）；在 segment data 后补零，让 checksum 落在 `0x8f`，SHA-256 从 16 字节对齐的 `0x90` 开始。
6. 默认追加 SHA-256（`--dont-append-digest` 可关），输出 ROM 能吃的 bin。

最终大小 176 = 98（objcopy payload）+ 78（8 header + 16 ext + 8 segment header + 2 segment 对齐 + 11 footer 填充 + 1 checksum + 32 SHA-256）。

### 2.3 为什么不用`objcopy`
`objcopy -O binary` 做的是“把 loadable section 拼成一个平坦 blob”。它不会：
- 加 `0xE9` 头；
- 写 segment 表（load 地址/长度）；
- 写入口地址；
- 算 checksum；
- 填 chip ID/revision/flash 配置。

ROM读到第一个字节不是`0xE9`，直接不认。所以不是`objcopy`坏了，是它解决的是另一个问题：ELF 的 section 内容 vs. ROM 的启动镜像格式。
这是不是“厂商私货”？格式是公开文档，`elf2image`也是开源的；所谓“私货”只是 ROM的ABI：magic、segment表、flash配置、chip ID、checksum。没有加密，也没有隐藏协议。真要说私货，是C6的扩展头（chip ID/revision）和esptool 默认追加的 SHA256——但都有文档/源码，且`--dont-append-digest`可以去掉 SHA256。
## 3. 刷写
### 3.1 基线：esptool
先把板子用 USB-C 接到 host：
```bash
lsusb | grep 303a
# 303a:1001 Espressif USB JTAG/serial debug unit
ls /dev/ttyACM0
```
直接把 `blinky.bin` 写到 flash `0x0`：
```bash
make flash
# 等价于
esptool --chip esp32c6 -p /dev/ttyACM0 write-flash 0x0 blinky.bin
```
看到的输出：
```
Uploading stub flasher...
Running stub flasher...
Stub flasher running.
Wrote 176 bytes ...
Verifying written data...
Hash of data verified.
Hard resetting via RTS pin...
```
LED 应该开始闪。`0x0` 是 ROM 的 SPI Boot 镜像槽，`write-flash 0x0` 会覆盖它原来的内容。
如果`esptool`连不上：把`BOOT`焊盘短到 GND，重新插USB，进去后再松开；或者直接用`--before no-reset`（芯片已经在下载模式时）。
> **旁注（可选）**：如果你确实需要保留板里原来的固件，或者以后想恢复原样，再做备份/回写；这不是本章的必经步骤。
>
> ```bash
> make backup
> # 等价于
> esptool --chip esp32c6 -p /dev/ttyACM0 read-flash 0x0 0x400000 backup-4mb.bin
> ```
>
> 回写：
>
> ```bash
> make restore
> # 等价于
> esptool --chip esp32c6 -p /dev/ttyACM0 --before usb-reset write-flash 0x0 backup-4mb.bin
> ```
>
> 4MB 是 XIAO C6FH4 的整片 flash。


### 3.2 手写 ROM 协议（可选）
下面这个脚本只用 pyserial，SLIP、包、checksum、ROM 命令全部手写；它不加载 stub，直接用 ROM 的 `FLASH_*` 写 flash。

> **为什么不用 shell 验证？**
>
> 一个很小的 bash 可以发 `SYNC`（`stty` + `printf` + `dd`），但完整刷写不是“发几行命令”：
>
> - **二进制不是文本**：bash 变量和 `$(...)` 按 C 字符串处理，不能安全保存 NUL；ROM 的响应和 payload 里都有 `0x00`/`0xC0`，`read`/命令替换会截断。
> - **SLIP 转义**：`0xC0`/`0xDB` 要转义，接收要反转义；逐字节做可行，但脚本会变成一堆 `od`/`printf`/`dd`。
> - **动态包**：命令头、长度、payload、`0xEF` XOR checksum 都是运行时拼的；bash 没有二进制缓冲区，算术也绕。
> - **有状态事务**：FLASH 分块、序号、响应状态、超时/短读、stub 加载、MD5 校验；bash 没有结构化错误处理，失败时容易卡在 `dd`。
> - 结论：`SYNC` 用 bash 演示协议可以；完整刷写用本节 Python 或 esptool。`raw_flash.py` 是为了把协议讲清楚，不是为了证明 shell 写不了。
>
> 下面继续用 Python 脚本做验证。
```python
#!/usr/bin/env python3
"""Flash an ESP32-C6 at 0x0 by speaking the ROM serial protocol directly.

No esptool code is used: only pyserial for the CDC port, plus hand-written
SLIP framing and the ROM command packets (SYNC / SPI_ATTACH / SPI_SET_PARAMS /
FLASH_BEGIN / FLASH_DATA / SPI_FLASH_MD5 / FLASH_END).

Reference: esptool "Serial Protocol" for ESP32-C6.
"""
import hashlib
import struct
import sys
import time

import serial

PORT = "/dev/ttyACM0"
OFFSET = 0
BLOCK = 0x400  # ROM write size

SYNC = 0x08
FLASH_BEGIN = 0x02
FLASH_DATA = 0x03
FLASH_END = 0x04
SPI_SET_PARAMS = 0x0B
SPI_ATTACH = 0x0D
SPI_FLASH_MD5 = 0x13


def slip_encode(pkt: bytes) -> bytes:
    out = bytearray(b"\xC0")
    for b in pkt:
        if b == 0xC0:
            out += b"\xDB\xDC"
        elif b == 0xDB:
            out += b"\xDB\xDD"
        else:
            out.append(b)
    out.append(0xC0)
    return bytes(out)


def slip_decode(pkt: bytes) -> bytes:
    out = bytearray()
    esc = False
    for b in pkt:
        if esc:
            out.append(0xDC if b == 0xDC else 0xDD)
            esc = False
        elif b == 0xDB:
            esc = True
        else:
            out.append(b)
    return bytes(out)


def read_frame(ser: serial.Serial, timeout: float):
    """Return the raw bytes between two 0xC0 delimiters, or None."""
    deadline = time.time() + timeout
    buf = bytearray()
    started = False
    while time.time() < deadline:
        b = ser.read(1)
        if not b:
            continue
        b = b[0]
        if b == 0xC0:
            if started and buf:
                return bytes(buf)
            started = True
            buf.clear()
            continue
        if started:
            buf.append(b)
    return None


def command(ser, op, data=b"", chk=0, timeout=5.0):
    pkt = struct.pack("<BBHI", 0x00, op, len(data), chk) + data
    ser.write(slip_encode(pkt))
    deadline = time.time() + timeout
    while time.time() < deadline:
        raw = read_frame(ser, max(0.05, deadline - time.time()))
        if not raw:
            continue
        p = slip_decode(raw)
        if len(p) < 8:
            continue
        direction, rop, size, value = struct.unpack("<BBHI", p[:8])
        if direction != 0x01 or rop != op:
            continue
        payload = p[8:8 + size]
        return value, payload
    raise TimeoutError(f"no response for cmd {op:#04x}")


def check(payload: bytes):
    # ROM response: the last 4 bytes are status, error, reserved, reserved.
    if len(payload) >= 4 and payload[-4] != 0:
        raise RuntimeError(f"ROM error {payload[-3]:#x} ({payload.hex()})")


def enter_download(ser: serial.Serial):
    """USB-Serial-JTAG bootloader reset sequence (TRM 32.4-1)."""
    ser.setRTS(False)
    ser.setDTR(False)
    time.sleep(0.1)
    ser.setDTR(True)        # set download flag
    ser.setRTS(False)
    time.sleep(0.1)
    ser.setRTS(True)        # assert reset
    ser.setDTR(False)
    ser.setRTS(True)
    time.sleep(0.1)
    ser.setDTR(False)
    ser.setRTS(False)       # release reset; ROM samples the flag
    time.sleep(0.3)


def sync(ser: serial.Serial):
    for _ in range(20):
        try:
            command(ser, SYNC, b"\x07\x07\x12\x20" + b"\x55" * 32, timeout=0.5)
            while read_frame(ser, 0.05):  # drain extra SYNC replies
                pass
            return
        except TimeoutError:
            time.sleep(0.1)
    raise RuntimeError("SYNC failed")


def main():
    image = open(sys.argv[1] if len(sys.argv) > 1 else "blinky.bin", "rb").read()
    ser = serial.Serial(PORT, 115200, timeout=0.1)
    try:
        enter_download(ser)
        ser.reset_input_buffer()
        sync(ser)
        print("SYNC ok")

        _, p = command(ser, SPI_ATTACH, struct.pack("<II", 0, 0))
        check(p)
        _, p = command(ser, SPI_SET_PARAMS,
                       struct.pack("<IIIIII", 0, 0x400000, 0x10000, 0x1000, 0x100, 0xFFFF))
        check(p)
        print("SPI attached (4MB)")

        nblocks = (len(image) + BLOCK - 1) // BLOCK
        erase = ((len(image) + 0xFFF) // 0x1000) * 0x1000
        _, p = command(ser, FLASH_BEGIN,
                       struct.pack("<IIIII", erase, nblocks, BLOCK, OFFSET, 0),
                       timeout=10)
        check(p)
        print(f"FLASH_BEGIN: {len(image)} bytes, {nblocks} blocks, erase {erase:#x}")

        for seq in range(nblocks):
            chunk = image[seq * BLOCK:(seq + 1) * BLOCK]
            chunk += b"\xFF" * (BLOCK - len(chunk))
            chk = 0xEF
            for b in chunk:
                chk ^= b
            payload = struct.pack("<IIII", len(chunk), seq, 0, 0) + chunk
            _, p = command(ser, FLASH_DATA, payload, chk=chk, timeout=5)
            check(p)
            print(f"  FLASH_DATA block {seq + 1}/{nblocks}")

        want = hashlib.md5(image).hexdigest()
        _, p = command(ser, SPI_FLASH_MD5,
                       struct.pack("<IIII", OFFSET, len(image), 0, 0), timeout=5)
        got = p[:32].decode("ascii", "replace").lower()
        check(p)
        print(f"MD5: {got} (want {want})")
        if got != want:
            raise RuntimeError("MD5 mismatch")

        try:
            command(ser, FLASH_END, struct.pack("<I", 0), timeout=2)
        except TimeoutError:
            pass  # chip reboots, no reply
        print("done; chip should reboot from flash")
    finally:
        ser.close()


if __name__ == "__main__":
    main()
```
运行：
```bash
python raw_flash.py blinky.bin
```
输出：
```
SYNC ok
SPI attached (4MB)
FLASH_BEGIN: 176 bytes, 1 blocks, erase 0x1000
  FLASH_DATA block 1/1
MD5: 3f01213339a5ed5a0b05f47b3c4c40a9 (want 3f01213339a5ed5a0b05f47b3c4c40a9)
done; chip should reboot from flash
```
你本地的 MD5 可能不同，只要 `got == want` 即可。
**实测坑**：这次ROM-only 刷写后，`FLASH_END`/core reset没有让芯片从 flash 启动，LED不亮；必须把USB-C完全拔掉再插上（真掉电），芯片才从flash 启动。同一份`blinky.bin`用esptool（带 stub）刷写后可以直接复位启动。具体是 flash模式还是复位状态，文档没写；作为现象记录，复现时刷完拔插一次即可。
### 3.3 刷不进去/变砖
- 正常：`esptool --before usb-reset` 或 `make flash-force`，通过 CDC 控制线复位进下载模式。
- 连不上：BOOT（GPIO9）拉低 + 上电（XIAO 的 `BOOT` 焊盘 = GPIO9，`EN` = CHIP_PU）；不依赖 USB-SJ。
- 如果 app 把 USB-SJ（USB Serial/JTAG）关了或复用 GPIO12/13，只能用 BOOT + 上电。
## 4. debug（可选）
USB-SJ 的 JTAG 是独立 interface，OpenOCD 走它，不占 `/dev/ttyACM0`。调试用两个终端：

```bash
make openocd   # 终端 1
make gdb       # 终端 2
```

```gdb
(gdb) monitor reset halt
(gdb) hbreak main
(gdb) continue
```

`hbreak` 是硬件断点，避免 ROM 拷贝覆盖内存断点；`info registers`/`x/`/`disassemble` 照常用。OpenOCD 报 `Target examination failed` 时，拔插 USB-C 复位调试模块再试。
## 5. 复现清单

```
xiao-c6-blinky/
  start.S
  blinky.c
  linker.ld
  Makefile
  raw_flash.py
  blinky.elf
  blinky.bin
  backup-4mb.bin  # 可选，若做了备份
```
```bash
# 1. 编译
make
# 2. esptool 刷写
make flash
# 3. 手写协议刷写（可选）
python raw_flash.py blinky.bin
# 刷完拔插 USB
# 4. debug（可选）
make openocd   # 终端 1
make gdb       # 终端 2
# 可选：备份/回写
make backup
make restore
```
版本：riscv32-esp-elf-gcc 16.2.0、esptool 5.7.0、OpenOCD 0.12.0-esp32-20260831、GDB 17.1；全部独立安装，不依赖 ESP-IDF；C6FH4 4MB、DIO 80MHz。

# Zephyr 开发环境搭建

这一章从 **Zephyr 上游主线** 出发，用主线里的 `xiao_esp32c6` 板级配置，搭一个可复现的 Zephyr 工作区，最后跑一个带串口 shell 的程序：`led on`、`led off`、`led toggle`。

约束：

- 不依赖 ESP-IDF；Zephyr 的 ESP32-C6 HAL、驱动、板级 DTS 全来自上游 `zephyrproject-rtos/zephyr` 和它的模块。
- 不修改 Zephyr 源码，不叠加本地板级 patch；如果已有的 Zephyr 环境来源不明，建议直接删掉或另建工作区，本文用**全新目录**。
- 版本可复现：记录 Zephyr 的 commit、`west manifest --freeze` 和 SDK 版本。

## 1. 工作区与工具链

### 1.1 为什么用 upstream workspace

Zephyr 的构建不是“编译器 + Makefile”那么简单：板级 DTS、SoC 配置、HAL、驱动都放在 `zephyr` 和 `west` 管理的模块里。用 `west init -m https://github.com/zephyrproject-rtos/zephyr` 拉一个完整 workspace，比手动拼 `ZEPHYR_BASE` 和模块路径可靠。

本文使用独立目录 `~/zephyr-xiao`，不碰系统里可能存在的旧 Zephyr 环境：

```bash
mkdir -p ~/zephyr-xiao
cd ~/zephyr-xiao
python3.12 -m venv .venv
. .venv/bin/activate
pip install -U pip west cmake esptool
```

`python3 -m venv` 不行就换 `python3.12`：Zephyr 主线的 `west build` 用到 `pathlib.Path.relative_to(..., walk_up=True)`，Python 3.11 会直接 `TypeError` 退出。`python3.12 --version` 确认版本。

`cmake` 也直接装进 venv：主线要求 CMake ≥ 3.28，系统自带 3.25 会在 `west build` 的 configure 阶段报 `CMake 3.28.0 or higher is required`。

这个 venv 把 `west` 和 Zephyr 的 Python 依赖装在本地，避免污染系统 Python。后面所有命令都在这个 venv 里执行。

### 1.2 拉主线 manifest

```bash
west init -m https://github.com/zephyrproject-rtos/zephyr --mr main .
west update
```

- `west init` 只拉 `zephyr` 的 manifest 仓库，并创建 `.west/`；`--mr main` 表示跟踪上游 `main` 分支。
- `west update` 按 `zephyr/west.yml` 拉取所有模块（`hal_espressif`、`cmsis`、`mbedtls` 等）。这一步比较慢，但只需要一次。
- 记录当前主线 commit：

```bash
git -C zephyr rev-parse HEAD
# 本次: 41dcb539e918ca648b61ce9949dec46ae97274e2
```

要复现同一套模块，后续用这个 commit 或 `west manifest --freeze`。

### 1.3 Python 依赖和 SDK

```bash
pip install -r zephyr/scripts/requirements.txt
# 当前 west 1.5.0 的 sdk 扩展在主线会抛 AttributeError，直接下载 SDK：
curl -L -o /tmp/zephyr-sdk.tar.xz \
  https://github.com/zephyrproject-rtos/sdk-ng/releases/download/v1.0.1/zephyr-sdk-1.0.1_linux-x86_64_minimal.tar.xz
tar -xf /tmp/zephyr-sdk.tar.xz -C ~
~/zephyr-sdk-1.0.1/setup.sh -t riscv64-zephyr-elf -h
export ZEPHYR_SDK_INSTALL_DIR=$HOME/zephyr-sdk-1.0.1
```

- `requirements.txt` 是 Zephyr 构建脚本依赖的 Python 包（`jsonschema`、`pyelftools`、`pykwalify` 等）。
- 官方文档的 `west sdk install` 在当前 west 1.5.0 + 主线组合下会走到 `AttributeError: 'NoneType' object has no attribute 'err'`；这里直接下载 SDK 1.0.1 的 minimal 包。
- `setup.sh -t riscv64-zephyr-elf -h` 只注册 RISC-V 工具链；`ZEPHYR_SDK_INSTALL_DIR` 指向解压目录。
- 如果使用已有的 SDK，设置 `ZEPHYR_SDK_INSTALL_DIR` 并跳过下载。

## 2. 确认上游板级配置

```bash
ls zephyr/boards/seeed/xiao_esp32c6
# 板名 xiao_esp32c6；完整 target = xiao_esp32c6/esp32c6/hpcore
```

板级文件在 `zephyr/boards/seeed/xiao_esp32c6/`，关键点直接从 DTS 读：

```bash
sed -n '15,45p' zephyr/boards/seeed/xiao_esp32c6/xiao_esp32c6_hpcore.dts
```

- `zephyr,console = &usb_serial`、`zephyr,shell-uart = &usb_serial`：串口 console/shell 走 XIAO USB-C 直连的 C6 USB-SJ，不占用排针上的 UART0。
- `led0 = &yellow_led`：用户 LED 在 `gpio0` 的 GPIO15，`GPIO_ACTIVE_LOW`。
- `zephyr,flash = &flash0`：4MB flash；`zephyr,code-partition = &slot0_partition`。

这就是“用主线里的板级配置”：app 只引用 `led0` alias 和默认 console，不写死 GPIO 编号。

## 3. 写一个带 shell 的 app

先说 `apps/` 放哪。Zephyr workspace 的顶层是 `~/zephyr-xiao`；`zephyr/` 和 `modules/` 是 `west update` 拉的上游代码，**不要把你的应用放进 `zephyr/`**（`west update`/git 操作会把它当上游仓库内容）。应用放在 workspace 顶层的 `apps/`：

```text
~/zephyr-xiao/
├── .venv/
├── .west/
├── zephyr/              # upstream manifest repo
├── modules/             # west modules
├── apps/                # 你自己的应用
│   └── led_shell/
│       ├── CMakeLists.txt
│       ├── prj.conf
│       └── src/main.c
└── build/               # west build 默认输出
```

`apps/` 不是 Zephyr 的一部分，只是本地目录；`west build` 的 source dir 指到它即可。应用也可以放在 workspace 外（`west build -b ... /path/to/app`），但命令必须在 west workspace 里执行，`west` 才能找到 `zephyr/`、模块和 `ZEPHYR_BASE`。

应用本身三个文件：

```text
apps/led_shell/
├── CMakeLists.txt
├── prj.conf
└── src/main.c
```

`apps/led_shell` 和 `~/zephyr-xiao/apps/led_shell` 是同一个路径；4.1 的 `west build` 是在 `~/zephyr-xiao` 下跑的，所以用相对路径。

### 3.1 CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(zephyr_led_shell)

target_sources(app PRIVATE src/main.c)
```

`find_package(Zephyr)` 载入 Zephyr 的构建系统、板级 DTS 和配置；`target_sources` 把 app 源文件挂到 `app` 库。

### 3.2 prj.conf

```ini
CONFIG_GPIO=y
CONFIG_SHELL=y
CONFIG_SHELL_HELP=y
CONFIG_LOG=y
```

- `CONFIG_GPIO`：LED 驱动。
- `CONFIG_SHELL`：串口命令行。
- `CONFIG_SHELL_HELP`：`help` 命令。
- `CONFIG_LOG`：保留 Zephyr 日志；app 的启动提示用 `printk`。

板级 defconfig 已经打开 `CONFIG_CONSOLE`、`CONFIG_SERIAL`、`CONFIG_UART_CONSOLE`，所以 shell 会直接挂在 `usb_serial` 上。

### 3.3 src/main.c

```c
#include <string.h>

#include <zephyr/kernel.h>
#include <zephyr/device.h>
#include <zephyr/drivers/gpio.h>
#include <zephyr/shell/shell.h>
#include <zephyr/sys/printk.h>

static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(DT_ALIAS(led0), gpios);

static int cmd_led(const struct shell *sh, size_t argc, char **argv)
{
    int ret;
    bool on;

    if (argc != 2) {
        shell_error(sh, "usage: led on|off|toggle");
        return -EINVAL;
    }

    if (!strcmp(argv[1], "toggle")) {
        ret = gpio_pin_toggle_dt(&led);
        if (ret < 0) {
            shell_error(sh, "gpio toggle failed: %d", ret);
            return ret;
        }
        shell_print(sh, "LED toggled");
        return 0;
    } else if (!strcmp(argv[1], "on")) {
        on = true;
    } else if (!strcmp(argv[1], "off")) {
        on = false;
    } else {
        shell_error(sh, "unknown: %s", argv[1]);
        return -EINVAL;
    }

    ret = gpio_pin_set_dt(&led, on);
    if (ret < 0) {
        shell_error(sh, "gpio set failed: %d", ret);
        return ret;
    }

    shell_print(sh, "LED %s", on ? "on" : "off");
    return 0;
}

SHELL_CMD_REGISTER(led, NULL, "LED on/off/toggle", cmd_led);

int main(void)
{
    if (!gpio_is_ready_dt(&led)) {
        printk("LED GPIO not ready\n");
        return -ENODEV;
    }

    if (gpio_pin_configure_dt(&led, GPIO_OUTPUT_ACTIVE) < 0) {
        printk("LED GPIO configure failed\n");
        return -EIO;
    }

    printk("Zephyr LED shell ready. Try 'led on', 'led off', 'led toggle'.\n");
    return 0;
}
```

- `GPIO_DT_SPEC_GET(DT_ALIAS(led0), gpios)` 从板级 DTS 的 `led0` alias 拿 GPIO 控制器、pin 和 active 极性；app 不关心 GPIO15。
- `SHELL_CMD_REGISTER` 把 `led` 注册到 Zephyr shell；`argc/argv` 是 shell 解析后的参数。
- `gpio_pin_configure_dt(..., GPIO_OUTPUT_ACTIVE)` 按 DTS 的 active-low 初始化为“逻辑关闭”。
- `main` 只做初始化；shell 由 Zephyr 的 shell 线程处理，不需要自己写 `while`。

## 4. 构建、烧录、连 shell

### 4.1 构建

```bash
west build -b xiao_esp32c6/esp32c6/hpcore apps/led_shell
```

实测末尾：

```text
[299/299] Linking C executable zephyr/zephyr.elf
Memory region         Used Size  Region Size  %age Used
           FLASH:      140788 B    4194048 B      3.36%
     sram0_0_seg:       72960 B     509456 B     14.32%
...
Successfully created ESP32-C6 image.
```

- `-b xiao_esp32c6/esp32c6/hpcore` 选上游板级和 HP core qualifier；`west build` 会生成 `build/`，跑 CMake/Ninja、编译 DTS、链接 `zephyr.elf`。
- 首次构建会编译 SoC/HAL/驱动；之后改 app 只重编 app。

### 4.2 烧录

```bash
west flash --esp-device /dev/ttyACM0
```

实测：

```text
Connecting...
Detecting chip type... ESP32-C6
Connected to ESP32-C6 on /dev/ttyACM0:
Chip type:          ESP32-C6FH4 (QFN32) (revision v0.2)
USB mode:           USB-Serial/JTAG
Uploading stub flasher...
Running stub flasher...
Stub flasher running.
Changing baud rate to 921600...
Wrote 175744 bytes at 0x00000000 in 0.8 seconds (1696.5 kbit/s).
Verifying written data...
Hash of data verified.
Hard resetting via RTS pin...
```

- `xiao_esp32c6` 的 `board.cmake` 使用 `esp32` runner（esptool）和 OpenOCD；`west flash` 默认走 esptool。
- `--esp-device` 指定 USB-SJ 的 CDC 串口；XIAO 上是 `/dev/ttyACM0`。默认 `/dev/ttyUSB0` 是外接 USB-UART 的名字，别用错。
- 烧录后板子复位，ROM 从 flash `0x0` 加载 Zephyr。

### 4.3 串口 shell

```bash
minicom -D /dev/ttyACM0
```

看到：

```text
Zephyr LED shell ready. Try 'led on', 'led off', 'led toggle'.
uart:~$
```

试命令：

```text
uart:~$ led on
LED on
uart:~$ led off
LED off
uart:~$ led toggle
LED toggled
uart:~$ help
...
  led      : LED on/off/toggle
...
uart:~$ kernel version
Zephyr version 4.5.99
```

- `led on/off/toggle` 是 app 注册的命令。
- `help`、`kernel version`、`device list` 是 Zephyr shell 自带的命令。
- shell 走 `usb_serial`，所以 USB-C 一根线同时负责烧录和命令；不需要额外 USB-UART。

## 5. 可复现记录

在 workspace 里保存：

```bash
git -C zephyr rev-parse HEAD
west manifest --freeze > manifest-freeze.yml
west list > west-list.txt
.venv/bin/pip freeze > pip-freeze.txt
west sdk list
```

- `zephyr` commit 固定上游代码。
- `west manifest --freeze` 固定所有模块的 revision。
- `pip freeze` 固定 west/构建脚本的 Python 依赖。
- SDK 版本固定编译器。

如果旧环境不可信，直接：

```bash
mv ~/zephyr-xiao ~/zephyr-xiao.old
```

然后按第 1 节重建；不要试图在来源不明的旧 workspace 上打补丁。

## 6. 常见问题

- `west: command not found`：没有激活 `.venv`，或 `pip install west` 没做。
- `west build` 找不到 board：`ls zephyr/boards/seeed/xiao_esp32c6` 确认目录；主线板级名是 `xiao_esp32c6`。
- `west flash` 连不上：确认 `/dev/ttyACM0`；如果 app 把 USB-SJ 关了，BOOT（GPIO9）拉低 + 上电进下载模式。
- 串口没输出：确认 `minicom` 打开的是 `/dev/ttyACM0`，不是 UART0 的排针；XIAO 的 USB-C 只接 USB-SJ。
- `led` 命令不存在：确认 `CONFIG_SHELL=y`、app 链接了 `main.c`，并重新 `west build`。

## 7. 本章产物

- 一个全新的上游 Zephyr workspace：`~/zephyr-xiao`。
- 一个不依赖 ESP-IDF、不修改 Zephyr 源码的 app：`apps/led_shell`。
- 一个通过 USB-C 串口提供 `led` 命令的 Zephyr 固件。
- 一套可复现记录：Zephyr commit + manifest freeze + SDK 版本。
