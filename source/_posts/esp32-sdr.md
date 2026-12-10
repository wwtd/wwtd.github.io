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

# 初试程序烧录
本章只做一件事——把一个极简的blinky程序从源码编译并烧录到ESP32-C6，尽量少的使用ESP-IDF框架，希望大部分环境掌握在自己手里。整个过程分三段构建，再加一段调试验证：
1. `gcc交叉编译`：C/汇编 → ELF；
2. `elf2image`：ELF → ROM认可的`0xE9`镜像；
3. `刷写到flash`：bin → flash `0x0`，复位后 ROM 直接加载；
4. `debug`：用 USB-Serial/JTAG + OpenOCD/GDB 停住、单步、看寄存器/内存。

三段里唯一“[厂商定制](https://docs.espressif.com/projects/esptool/en/latest/esp32c6/advanced-topics/firmware-image-format.html)”的是第2段；第1段是标准RISC-V交叉编译，第3段是芯片[文档化](https://docs.espressif.com/projects/esptool/en/latest/esp32c6/advanced-topics/serial-protocol.html)的ROM下载协议。
### 1.1 工具链
C6 的 HP 核是 32 位 RISC-V（RV32IMAC），用 `riscv32-esp-elf-gcc`。先把工具链、esptool、调试器的关系理清：
| 组件 | 作用 | 谁维护 | 本章是否必须 |
|---|---|---|---|
| `riscv32-esp-elf-gcc` | GNU 交叉工具链（GCC + binutils + newlib），带 Espressif 的补丁/多库 | Espressif，基于 upstream | 必须 |
| esptool | 主机侧 `elf2image` / flash 下载 | Espressif | 必须 |
| OpenOCD + GDB | JTAG 调试（第 4 节） | OpenOCD 社区 / Espressif 打包；GDB 来自 Espressif | 调试阶段必须 |
| ESP-IDF | SDK / 构建系统 | Espressif | **不需要** |

`riscv32-esp-elf-gcc` 不是 ESP-IDF 源码的一部分，而是独立发布的工具链；ESP-IDF 的安装器只是代为下载。社区也有 upstream 的 `riscv32-unknown-elf-gcc`、LLVM/clang + lld，能编这段 freestanding 代码；但 ESP-IDF 官方支持 Espressif 的工具链，本章也用它，避免链接/ABI 细节不一致。
结论：完整的 ESP-IDF 不需要。最小环境是 **工具链 + esptool**；因为本章有 debug，再加 **OpenOCD + GDB**。下面把这四样装在 `~/tools/esp-c6`，互不依赖 IDF。
#### 安装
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
### 1.2 文件布局
这一节的工程只有四个文件：
```
xiao-c6-blinky/
  start.S      # 启动代码：清 .bss、设 sp、call main
  blinky.c     # GPIO15 翻转
  linker.ld    # 链接脚本：0x40800000，512K
  Makefile     # 编译、elf2image、flash、debug
```
### 1.3 链接脚本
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

### 1.4 启动代码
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
### 1.5 blinky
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

### 1.6 Makefile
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
SHELL := /bin/bash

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

# 默认自动起 OpenOCD；如果 3333 已经有 OpenOCD，就直接复用
gdb: blinky.elf
	@ocd_pid=; \
	if ! (exec 3<>/dev/tcp/127.0.0.1/3333) 2>/dev/null; then \
		echo "starting OpenOCD (log: /tmp/esp-c6-openocd.log) ..."; \
		$(OPENOCD) -s $(OPENOCD_SCRIPTS) -f board/esp32c6-builtin.cfg >/tmp/esp-c6-openocd.log 2>&1 & \
		ocd_pid=$$!; \
		ok=; \
		for i in $$(seq 1 60); do \
			if grep -q "Examined RISC-V core" /tmp/esp-c6-openocd.log 2>/dev/null; then ok=1; break; fi; \
			if grep -q "Examination failed" /tmp/esp-c6-openocd.log 2>/dev/null; then break; fi; \
			sleep 0.1; \
		done; \
		if [ -z "$$ok" ]; then \
			echo "OpenOCD 目标检查失败：调试模块卡住，拔插 USB-C 后重试。" >&2; \
			kill $$ocd_pid 2>/dev/null; wait $$ocd_pid 2>/dev/null; \
			exit 1; \
		fi; \
	fi; \
	trap 'if [ -n "$$ocd_pid" ]; then kill $$ocd_pid 2>/dev/null; fi' EXIT INT TERM; \
	$(GDB) -q -ex "target extended-remote :3333" $<

clean:
	rm -f blinky.elf blinky.bin blinky.map

.PHONY: all flash flash-force flash-manual backup restore restore-manual openocd gdb clean
```
工具默认装在 `~/tools/esp-c6`；换路径覆盖 `TOOLS`：
```bash
make TOOLS=/path/to/esp-c6
```
`make gdb` 会自动起 OpenOCD；也可以手动开两个终端：
```bash
make openocd   # 终端 1
make gdb       # 终端 2
```
### 1.7 编译与检查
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
### 3.2 esptool 到底做了什么

不是“USB 直写 flash”。先把链路摆出来：

```text
host esptool
   │ USB CDC/SLIP（/dev/ttyACM0，CDC-ACM）
   ▼
ESP32-C6 USB-SJ (USB Serial/JTAG Controller)
   │ 片内外设：CDC-ACM + JTAG；不是 CH340/CP210x；JTAG 走同一个 USB，不占 CDC
   ▼
下载模式
   ├─ ROM：只带最小 FLASH_*（--no-stub）
   └─ stub：esptool 上传到 SRAM 的临时 flasher
        │
        ▼ SPI_ATTACH / FLASH_BEGIN / FLASH_DATA / MD5
   封装内 flash
```

host 看到的是一个 `303a:1001` USB 设备；CDC 部分对应 `/dev/ttyACM0`，JTAG 部分是另一个 interface，OpenOCD 走 libusb，不占串口。

#### 3.2.1 对端是谁：ROM、stub、还是 app？

host 的 `/dev/ttyACM0` 只有一份，但对端固件会换：

- **下载模式**：芯片刚复位，ROM 先跑；esptool 发 `SYNC`，ROM 回包。上传 stub 后，后续命令的对端是 SRAM 里的 stub。ROM 和 stub 都属于下载模式，stub 不是 app。
- **app 模式**：ROM 跳走后 app 在跑。如果 app 自己初始化了 USB-SJ CDC，`/dev/ttyACM0` 对端就是 app；esptool 的 `SYNC` 不会成功（除非 app 自己实现 ROM 协议）。
- “和 ROM 通信”和“app 正常运行”互斥：同一个 CPU、同一个 USB-SJ，同一时刻只有一个固件在跑。
- 想回下载模式：`esptool --before usb-reset`（通过 CDC 控制线置下载标志再复位），或者 BOOT+复位；USB-SJ 重新枚举。

#### 3.2.2 stub 是什么？

stub 是 esptool 在下载阶段临时上传到 C6 **SRAM** 的一小段 flasher 程序，不是 app，也不写进 flash：

- ROM 里的 `FLASH_*` 是最小实现；esptool 先用 `MEM_BEGIN`/`MEM_DATA`/`MEM_END` 把 stub 写进 SRAM，再跳到它的入口。
- stub 跑起来后回 `OHAI`，之后的 `SPI_ATTACH`、`FLASH_BEGIN`、`FLASH_DATA`、`SPI_FLASH_MD5` 都由 stub 在 C6 上执行；host 仍然只通过 USB-SJ 收发命令和数据。
- stub 的好处：快、支持压缩、能算 flash 区域 MD5；`esptool --no-stub` 则不传 stub，直接让 ROM 执行有限的 `FLASH_*`，慢且功能少。
- stub 在 RAM 里，复位/掉电即消失；下一次下载重新上传。它不是持久固件，也不是 app 的一部分。

#### 3.2.3 下载事务的命令顺序

1. `SYNC`（0x08）：`07 07 12 20` + 32×`55`，等 ROM 回包。
2. `GET_SECURITY_INFO`（0x14）：认出 chip ID 13。
3. `MEM_BEGIN`/`MEM_DATA`/`MEM_END`：上传 stub 到 SRAM，跳到入口；stub 回 `OHAI`。
4. `SPI_ATTACH`（0x0D）、`SPI_SET_PARAMS`（0x0B）。
5. `FLASH_BEGIN`（0x02）：擦除范围、块数、块大小、偏移。
6. `FLASH_DATA`（0x03，或压缩的 `FLASH_DEFL_DATA`）：每包带序号和 checksum（`0xEF` 种子 XOR）。
7. `FLASH_END`（0x04）。
8. `SPI_FLASH_MD5`（0x13）：stub 算 flash 区域的 MD5，host 比对。

所以 host 只负责发命令和数据；真正擦除、编程、轮询 SPI flash 的是 C6 的 CPU（ROM 或 stub）。

#### 3.2.4 CDC、JTAG、UART 不是一回事

| 东西 | host 侧 | 说明 |
| --- | --- | --- |
| CDC | `/dev/ttyACM0` | ROM 和 app 都可以用，但协议由当前对端固件决定 |
| JTAG | 不占 `/dev/ttyACM0` | 同一个 USB 设备的另一个 interface；OpenOCD 走 libusb；app 运行时也能 halt，前提是 USB-SJ 没被关 |
| 硬件 UART0/UART1 | 不在 USB 上 | C6 的 GPIO 串口；XIAO 的 USB-C 没有 CH340，UART0 的 log 不会出现在 `/dev/ttyACM0`，要接对应 GPIO 排针（XIAO 上是 D6/D7，即 GPIO16/17） |

host 侧 `lsusb -v` 能看到一个 `303a:1001 Espressif USB JTAG/serial debug unit` 设备下同时有 CDC 和 vendor JTAG 两个 interface；`/dev/ttyACM0` 只是 CDC 那一份。要区分对端，看的是“现在是下载模式还是 app 模式”，不是串口设备名。

#### 3.2.5 JTAG 走哪？不走 `ttyACM0`

USB-SJ 是一个 USB 设备、多个 interface：

```text
303a:1001 Espressif USB JTAG/serial debug unit
├── CDC-ACM interface      → /dev/ttyACM0   （esptool 下载 / app 自己的 USB 串口）
└── vendor JTAG interface  → libusb         （OpenOCD 的 esp_usb_jtag）
```

- `/dev/ttyACM0` 只是 CDC 那一份，JTAG 不经过它。OpenOCD 用 libusb 直接打开 vendor JTAG interface，`esp_usb_jtag` 把 TAP 操作翻译成 USB vendor 请求，USB-SJ 硬件再驱动 C6 的 JTAG。
- 下载模式（ROM 在跑）和 app 模式，只要 USB-SJ 没被关，这两个 interface 都在；所以 app 运行时也能用 OpenOCD halt，同时 CDC 还能当 app 的串口。ROM 下载模式下也一样：JTAG 是 USB-SJ 的另一个 function，不是 ROM 在 CDC 上“转发”JTAG。
- 如果 app 把 USB-SJ 关了/复用了 GPIO12/13，两个 interface 会一起消失；这时只能 BOOT+复位。

### 3.3 去掉 esptool：手写 ROM 协议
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
### 3.4 和拉 BOOT 的区别
两种进 ROM 下载模式的方式：
- **USB-SJ 控制线**：host 通过 CDC 的 `SET_CONTROL_LINE_STATE`（DTR/RTS）置 download flag，再复位。不需要 BOOT 焊盘；但要求 USB-SJ 外设还活着。app 不初始化 USB 也没关系（ROM 把外设留着了，控制端点仍能收复位命令），但如果 app 把 USB-SJ 关了或把 GPIO12/13 复用掉，这条路就断了。
- **拉 BOOT（GPIO9 低）+ 上电**：硬件 strapping，在复位瞬间由 ROM 采样；不依赖 app、不依赖 USB-SJ，是最终的救砖通道。XIAO 的 `BOOT` 焊盘 = GPIO9，`EN` = CHIP_PU。

两条路最终都进同一个ROM download mode，之后的刷写协议完全一样；区别只在“怎么进去”。所以esptool的`--before usb-reset`和“短接 BOOT 再上电”不是两种刷写方式，而是同一个ROM的两个入口。
## 4. debug：用 USB-Serial/JTAG 停住它
严格说 debug 不是构建阶段，而是刷完之后的验证/迭代；但它是 bring-up 的一部分，所以单独列一段。
### 4.1 为什么 C6 适合
XIAO 的 USB-C 直接接 C6 的 USB-Serial/JTAG。这个外设除了 CDC 串口，还带 JTAG；OpenOCD 通过它连 CPU，不需要额外探针、不需要第二根线。对裸机 bring-up，这比“烧完看灯”强太多：能 halt、单步、看寄存器/内存/反汇编，出错时能看到 PC 停在哪。
工具链本身不一定带 OpenOCD/GDB；1.1 已经把它们独立装在 `~/tools/esp-c6`，不依赖 ESP-IDF。
### 4.2 启动 OpenOCD 和 GDB
`make gdb` 会先检查 3333 端口：没有 OpenOCD 就后台起一个，等它打印 `Examined RISC-V core` 再连 GDB；已经有一个 OpenOCD 就直接复用。也可以手动开两个终端：
```bash
make openocd   # 终端 1
make gdb       # 终端 2
```
`make gdb` 等价于（自动 target extended-remote）：
```bash
riscv32-esp-elf-gdb -q -ex "target extended-remote :3333" blinky.elf
```
`target extended-remote` 是 OpenOCD 推荐的写法，本文的 OpenOCD 20260831 + GDB 17.1 正常；如果换成旧 OpenOCD 遇到 `vMustReplyEmpty`，改用 `target remote :3333` 也能连。
### 4.3 断点、单步、寄存器/内存
第一次在 `main` 下断点，用**硬件断点**：
```gdb
(gdb) monitor reset halt
(gdb) hbreak main
(gdb) continue
```
原因：`reset halt` 后 ROM 会把镜像从 flash 拷到 SRAM；普通 `break` 是往内存写 `ebreak`，会被这次拷贝覆盖，断点就丢了。`hbreak` 用的是调试模块的硬件断点，不受影响。
实测输出（`-O2` 构建）：
```
Hardware assisted breakpoint 1 at 0x40800036
Breakpoint 1, 0x40800036 in main ()
pc 0x40800036  <main+14>
```
之后就可以：
```gdb
(gdb) next / step        # 单步
(gdb) info registers     # 看寄存器
(gdb) x/8wx 0x60091000   # 看 GPIO 寄存器
(gdb) disassemble /m     # 反汇编（有 -g 时带源码）
```
`hbreak main` 落在 `main+14` 是 GDB 跳过 prologue 的结果；地址以你的构建为准。
### 4.4 调试和刷新的关系
- debug 不改变构建/刷写流程：`make` → `make flash` → attach；改代码后重刷，再 `monitor reset halt` / `hbreak main`。
- Makefile 已经带 `-g3`；想在源码行上单步，把 `-O2` 换成 `-Og` 更友好。去掉 `-g3` 只剩符号断点/反汇编。
- 如果 `make gdb` 提示 `OpenOCD 目标检查失败`（日志里是 `abstractcs ... busy` / `Examination failed`），说明调试模块被上一次 OpenOCD 崩溃/复位卡住了；拔插 USB-C 复位后再 `make gdb`。`make gdb` 现在会等目标 examine 成功再连 GDB，失败时直接提示，不再让 GDB 去撞崩 OpenOCD。
- OpenOCD 会警告 `Unknown magic number in partition table!` / `Could not get flash mapping`，因为它按 IDF 布局去解析 flash，而我们的 `0x0` 是裸机镜像；attach/断点不受影响。
- 它还会尝试 FreeRTOS 检测，裸机下报 `Don't have the number of threads in FreeRTOS!`，忽略。
- 如果 app 把 USB-SJ 关了/复用了 GPIO12/13，JTAG 也没了；BOOT 拉低 + 上电恢复——这就是 3.4 的救援通道。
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
# 2. 基线刷写
make flash
# 3. 手写协议刷写（可选，先确认 USB-SJ 入口可用）
python raw_flash.py blinky.bin
# 刷完拔插 USB
# 4. 调试（自动起 OpenOCD）
make gdb
# 可选：备份/回写（不是必经步骤）
make backup
make restore
```
版本：riscv32-esp-elf-gcc 16.2.0、esptool 5.7.0、OpenOCD 0.12.0-esp32-20260831、GDB 17.1；全部独立安装，不依赖 ESP-IDF；C6FH4 4MB、DIO 80MHz。



