---
title: 用 ESP-IDF 开发 XIAO ESP32C6
date: 2026-12-14 08:00:00
tags:
  - esp32-c6
  - ESP-IDF
  - ULP
  - LP core
  - MCU
---

# 前言
之前我们用独立工具链+esptool的方式完成了一个裸机blinky，尽量绕开了ESP-IDF。但是纯 bare metal 的编程方式用在真实开发上效率会比较低。
本篇走另一条路：大力拥抱Espressif官方的ESP-IDF，把C6的两个核都用起来——HP核跑 FreeRTOS 和 LED，LP 核跑一段独立的 RV32 程序，两个核通过 LP SRAM 里的共享变量交互。

这篇不准备把IDF的所有API列一遍，而是把下面这条链路讲通：
```text
IDF 工程 → 组件/CMake → sdkconfig → idf.py build
        → idf.py flash（USB-SJ）→ app 启动
        → HP: app_main → LED / 串口
        → LP: ulp_lp_core → LP SRAM / LP GPIO
        → HP 读共享变量 → LED 跟着 LP 的节奏闪
```
约束：
- 对IDF只用不改
- LP 程序用 IDF 的 `ulp_lp_core` 构建，不手搓 LP 启动序列。
- 应用相关命令都在 `~/xiao-c6-idf` 里执行；IDF 的安装/激活在 `$IDF_DIR` 下，路径可以换，命令不要变。

本文实测环境：

| 项 | 值 |
| --- | --- |
| ESP-IDF | commit `25fe69f9`（`idf.py --version` 报 `v6.2-dev-1264-g25fe69f9463`） |
| 工具链 | `riscv32-esp-elf-gcc 16.1.0`（`esp-16.1.0_20260609`） |
| OpenOCD | `v0.12.0-esp32-20260703` |
| 板子 | Seeed XIAO ESP32C6（ESP32-C6FH4，4MB flash） |
| 主机 | x86_64 Linux，USB-C 直连，`/dev/ttyACM0` |
| IDF 目录 | `~/esp/esp-idf`（下文用 `$IDF_DIR`） |

# 1. 安装 ESP-IDF

## 1.0 路径约定

本文只用 `$IDF_DIR` 指 IDF 目录：

```bash
export IDF_DIR=$HOME/esp/esp-idf
```

后面所有 `clone`/`install.sh`/`export.sh` 都用 `$IDF_DIR`，不再出现第二个 IDF 路径。

## 1.1 拉代码

```bash
export IDF_DIR=$HOME/esp/esp-idf
git clone https://github.com/espressif/esp-idf.git "$IDF_DIR"
cd "$IDF_DIR"
git checkout 25fe69f946311abdaf9ad56591f25fedbc20ac98
git submodule update --init --recursive
```

ESP-IDF 没有 `v6.2.0` 这个 tag（只有 `v6.2-beta1`、`v6.2-dev`），所以不能 `git clone -b v6.2.0`；本文固定 commit `25fe69f9`。
esp-idf 是一个由git submodule组织起来的带子仓库的项目，所以需要先 clone 默认分支，再 checkout 到这个 commit，最后拉子模块。这次 clone 没有加 `--recursive`；checkout 之后用 `git submodule update --init --recursive` 一次性拉子模块，并对齐到 `25fe69f9` 的 pin。
submodule 列表类似
``` shell
~/esp/esp-idf$ git submodule status
 24c60e243580c7868f4334a1ba3123481fe1aa48 components/bootloader/subproject/components/micro-ecc/micro-ecc (v1.1)
 98c6de2d5411a7297dbba00387dfca2bcc44fd18 components/bt/controller/lib_esp32 (98c6de2)
 6a5c0b8bfca1a2e984e89431b8ebf9b521dad5ea components/bt/controller/lib_esp32c2/esp32c2-bt-lib (6a5c0b8)
 0a08c4b32f3666003080b662a1a61794da24ff0f components/bt/controller/lib_esp32c3_family (heads/master)
 ac7885ea2fc76e56a814d10120812ccacf101f0b components/bt/controller/lib_esp32c5/esp32c5-bt-lib (ac7885e)
 eee922eaa95770d567f0939cc3d56c712a6ecf65 components/bt/controller/lib_esp32c6/esp32c6-bt-lib (eee922e)
 e0bb64a28b90247a349fbfc03a204df9194e40a1 components/bt/controller/lib_esp32h2/esp32h2-bt-lib (e0bb64a)
 2b03d4afe9de0abd8bce61df34e68a85b75be9d4 components/bt/controller/lib_esp32h4/esp32h4-bt-lib (2b03d4a)
 cf08b0ef0e37fc32fb31f20208622c1e12164a2c components/bt/controller/lib_esp32s31/esp32s31-bt-lib (cf08b0e)
 85a70fe6ff816defc7caf28fac0acb27fec21b36 components/bt/esp_ble_audio/lib/lib (85a70fe)
 a92032a53fd1f83f38e6ef31380dfab7d7d2bc90 components/bt/esp_ble_mesh/lib/lib (a92032a)
 1a714b03dcea55e58066e21213a5f150f2e50088 components/bt/host/nimble/nimble (nimble_1_6_0_tag-445-g1a714b03d)
 eeecc49ce8af123cf8ad40efdb9673e37b56230f components/cmock/CMock (v2.5.2-2-geeecc49)
 3c490f8059e0a7eeedda30aaa1e4b3afad06f632 components/esp_coex/lib (3c490f8)
 e294ff039e26b3486d6c9e5853d24d98ee3300b2 components/esp_phy/lib (e294ff0)
 77143eec456e1cdcbce3e1dad8d5983cd28a368f components/esp_wifi/lib (77143eec)
 2867f6883a12920b1969ff9624c0ab0e4185c2ce components/heap/tlsf (remotes/origin/master-48-g2867f68)
 c6f2f878e7b0f86033214b85547d579be43351e3 components/lwip/lwip (remotes/origin/master-769-gc6f2f878)
 a2b32072ea898afc1ed5b6caf6931e36028c91d6 components/mbedtls/mbedtls (mbedtls-4.1.0-22-ga2b32072ea)
 be3cf518ee046640e217baf52315665cd7798a32 components/openthread/lib (be3cf51)
 b678a4f63b6f9397d1a0fa8f31e5b8e0271a4d00 components/openthread/openthread (thread-reference-20250612-1270-gb678a4f63)
 abc67a11c6db271bedbb9f58be85d6f4e2ea8389 components/protobuf-c/protobuf-c (v1.4.1)
 ad902cadceb39d0825a97e25ecb5867641f606ba components/spiffs/spiffs (0.2-265-gad902ca)
 bf560290f6020737eafaa8b5cbd2177c3956c03f components/unity/unity (v2.6.0_RC1)
 ```

## 1.2 安装工具链

```bash
cd "$IDF_DIR"
./install.sh esp32c6
```
esp-idf 内置了工具链安装脚本`install.sh`,可以这样使用`install.sh esp32c6`，最终会安装：

- `riscv32-esp-elf` 交叉工具链；
- OpenOCD（`esp32c6` 的 board 脚本）；
- Python 虚拟环境（`~/.espressif/python_env/...`）；
- `esptool` 等主机工具。

不需要装全量的所有芯片，只装 `esp32c6` 就够。

## 1.3 激活环境
ESP-IDF 的 Python 工具装在 `~/.espressif/python_env/` 下的虚拟环境里（本环境是 `~/.espressif/python_env/idf6.2_py3.11_env`）；交叉编译器和 OpenOCD 在 `~/.espressif/tools/`。`export.sh` 会把这两部分都加进当前 shell：
```bash
. "$IDF_DIR/export.sh"
idf.py --version
```
输出：
```text
ESP-IDF v6.2-dev-1264-g25fe69f9463
```
`export.sh` 设置 `IDF_PATH`、`PATH`、`OPENOCD_SCRIPTS`。每开一个新 shell 都要重新 `source`；新 shell 里先 `export IDF_DIR=...`。本文实测 `IDF_DIR=$HOME/esp/esp-idf`。也可以把 `export.sh` 写进你的 shell 启动文件。

## 1.4 板子和串口
XIAO 的 USB-C 直接接 C6 的 USB-SJ，host 上出现：
```bash
lsusb | grep 303a
# 303a:1001 Espressif USB JTAG/serial debug unit
ls -l /dev/ttyACM0
```
后面 `idf.py flash` 和 `idf.py monitor` 都用 `/dev/ttyACM0`。如果你同时插了别的 USB 串口，确认端口号，不要写到 `/dev/ttyUSB0`。
# 2. 工程布局
## 2.1 目录
```text
xiao-c6-idf/
├── CMakeLists.txt
├── sdkconfig.defaults
└── main/
    ├── CMakeLists.txt
    ├── main.c
    └── ulp/
        └── main.c
```
构建后还会出现：
```text
xiao-c6-idf/
├── build/
│   ├── xiao_c6_idf.bin
│   ├── xiao_c6_idf.elf
│   ├── bootloader/bootloader.bin
│   ├── partition_table/partition-table.bin
│   └── esp-idf/main/ulp_led/
│       ├── ulp_led.bin
│       ├── ulp_led.elf
│       └── ulp_led.h
└── sdkconfig
```
- `main/` 是 IDF 的 `main` 组件；`main.c` 是 HP 核的入口。
- `main/ulp/` 是 LP 核的源码目录；它不参与 HP 组件的普通编译，只由 `ulp_embed_binary()` 调用 ULP 工具链编译。
- `build/esp-idf/main/ulp_led/ulp_led.bin` 是烧进 HP 镜像的 LP 二进制；`ulp_led.h` 是自动生成的共享变量声明。
- `sdkconfig` 是 `menuconfig` 的结果；`sdkconfig.defaults` 是首次生成 `sdkconfig` 时的默认值。

## 2.2 顶层 CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.16)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(xiao_c6_idf)
```

IDF 的 CMake 不是普通 `add_executable`：`project.cmake` 会加载组件、Kconfig、工具链、分区表、flash 参数。不要在它前面自己 `find_package`。

## 2.3 main/CMakeLists.txt

```cmake
idf_component_register(SRCS "main.c"
                       INCLUDE_DIRS "."
                       REQUIRES ulp driver)

set(ulp_app_name ulp_led)
set(ulp_sources "ulp/main.c")
set(ulp_exp_dep_srcs "main.c")
ulp_embed_binary(${ulp_app_name} "${ulp_sources}" "${ulp_exp_dep_srcs}")
```

逐行：

- `idf_component_register`：`main.c` 是组件源文件，`REQUIRES ulp driver` 让 `ulp_lp_core.h`、`driver/gpio.h`、`driver/rtc_io.h` 出现在 include 路径里。
- `ulp_app_name ulp_led`：LP 工程名。它决定生成的 `ulp_led.h`、`ulp_led.bin`、`build/esp-idf/main/ulp_led/` 目录，以及 HP 里的 `_binary_ulp_led_bin_start/end` 符号。
- `ulp_sources`：LP 源码；这里只有一个 `ulp/main.c`。
- `ulp_exp_dep_srcs`：哪些 HP 源文件会包含生成的 `ulp_led.h`；`main.c` 包含，所以传 `main.c`。
- `ulp_embed_binary`：把 LP 源码编译成 `ulp_led.bin`，再生成一个 `.S` 文件用 `.incbin` 把它嵌进 HP 镜像。

`ulp_app_name` 不是随便改的：HP 里 `#include "ulp_led.h"` 和 `_binary_ulp_led_bin_start` 都跟它绑定。改名时三处一起改。

## 2.4 sdkconfig.defaults

```ini
CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y
CONFIG_ULP_COPROC_ENABLED=y
CONFIG_ULP_COPROC_TYPE_LP_CORE=y
CONFIG_ULP_COPROC_RESERVE_MEM=4096
CONFIG_ESP_MAIN_TASK_STACK_SIZE=32768
```

这 5 行按“这个开关在配置什么”来解释；内存细节留到 HP/LP 两节展开：

| 开关 | 配置什么 | 落点 |
| --- | --- | --- |
| `CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y` | `printf`/console 走片内 USB-SJ，主机看到 `/dev/ttyACM0` | 不占排针 UART0 |
| `CONFIG_ULP_COPROC_ENABLED=y` | 启用 ULP 协处理器 | 构建会编 LP 程序 |
| `CONFIG_ULP_COPROC_TYPE_LP_CORE=y` | 选择 LP 核（`ulp_lp_core`），不是旧 ULP-RISC-V | C6 的 LP core |
| `CONFIG_ULP_COPROC_RESERVE_MEM=4096` | LP RAM（16 KB）开头 4 KB 给 LP 代码/数据；剩余约 12 KB 是 `lp_ram_seg`，留给 HP | LP RAM；细节见 4.2 |
| `CONFIG_ESP_MAIN_TASK_STACK_SIZE=32768` | HP main task 的栈预算 32 KiB；这是运行时 heap 分配，不是 linker 段 | HP SRAM；细节见 3.4 |

两个内存数字先有个概念：

- **LP RAM 16 KB**：`0x50000000`–`0x50004000`。`CONFIG_ULP_COPROC_RESERVE_MEM` 从低地址切 4096 B 给 LP；LP ELF 实际 text+data+bss 是 1506 B，所以 4096 B 留了约 2.5 KB 余量。剩下的 `lp_ram_seg` 是 `0x4000 - 4096 - 24 = 12264 B`，HP 还能用。
- **HP SRAM 512 KiB**：`0x40800000`–`0x40880000`。启动后除了静态段就是 heap；main task 的 32 KiB 和其它 FreeRTOS task 的栈都从 heap 里划。本 demo 实测 main task 高水位只用约 768 B，32 KiB 是顶层预算，不是需求。

这些项在 `idf.py menuconfig` 里对应：

```text
Component config → ESP System Settings → Channel for console output → USB Serial/JTAG
Component config → ULP → Enable ULP coprocessor
Component config → ULP → ULP coprocessor type → LP core
Component config → ULP → Reserve LP core memory
Component config → ESP System Settings → Main task stack size
```

`menuconfig` 的结果写到 `sdkconfig`；`sdkconfig.defaults` 只在 `sdkconfig` 不存在时生效。改了 defaults 想重来：

```bash
rm -f sdkconfig
idf.py set-target esp32c6
```

## 2.5 HP 和 LP 的两个 main.c：先放空实现

工程骨架先用两个空的入口验证可编译、可链接、能嵌入 LP 二进制；真正的逻辑在第 3、4 节展开。

`main/main.c`：

```c
void app_main(void)
{
}
```

`main/ulp/main.c`：

```c
int main(void)
{
    return 0;
}
```

- `app_main` 是 HP 的入口，由 IDF 的 `main` task 调用。
- LP 的 `main` 由 `ulp_embed_binary()` 用 ULP 工具链编译，生成 `ulp_led.elf`/`ulp_led.bin`，再嵌入 HP 镜像；这里的空实现只用来确认工具链和 CMake 配置链路是通的。
- 空实现构建后，第 3 节把 `main/main.c` 换成完整 HP 逻辑，第 4 节把 `main/ulp/main.c` 换成完整 LP 逻辑。

## 2.6 首次配置与构建

```bash
cd ~/xiao-c6-idf
# IDF_DIR 见 1.0；新 shell 先 export
. "$IDF_DIR/export.sh"
idf.py set-target esp32c6
idf.py build
```

`set-target` 只在首次配置跑；它生成 `sdkconfig`，把 target 固定为 `esp32c6`。之后直接 `idf.py build` 即可。这个 IDF commit 在 `set-target` 阶段可能打印 `esp_wifi`/`wpa_supplicant` 的 component validation 提示；本工程没有用 Wi-Fi，这个提示不影响构建。

空实现的实测末尾：

```text
Successfully created ESP32-C6 image.
Generated /home/tengfei/xiao-c6-idf/build/xiao_c6_idf.bin
xiao_c6_idf.bin binary size 0x26330 bytes. Smallest app partition is 0x100000 bytes. 0xd9cd0 bytes (85%) free.

Project build complete.
```

- 此时 app 约 156 KB（156464 字节），只是骨架；第 3、4 节填入完整逻辑后，第 5 节再构建完整 app 并烧录。

# 3. HP 核：LED 和串口

## 3.1 模型

```text
HP 核 (RV32IMAC, FreeRTOS)
  app_main
    ├─ gpio_config(GPIO15)          → 板载 LED，低电平点亮
    ├─ rtc_gpio_init(GPIO0)         → 把 D0 切到 LP/RTC IO
    ├─ ulp_lp_core_load_binary()    → 把 ulp_led.bin 拷到 LP SRAM
    ├─ ulp_lp_core_run()            → 启动 LP 核
    └─ while (1)
         读 ulp_loops / ulp_level   ← LP SRAM 共享变量
         翻 GPIO15                  → LED 跟着 LP 的计数闪
```

HP 不直接让 LP 去点 LED：板载 LED 是 GPIO15，不在 LP IO 0–7 范围内。LP 负责“节奏”，HP 负责“点灯”。

## 3.2 main.c

```c
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

#include "driver/gpio.h"
#include "driver/rtc_io.h"
#include "esp_err.h"
#include "esp_system.h"
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "ulp_lp_core.h"
#include "ulp_led.h"

extern const uint8_t ulp_led_bin_start[] asm("_binary_ulp_led_bin_start");
extern const uint8_t ulp_led_bin_end[] asm("_binary_ulp_led_bin_end");

#define LED_GPIO GPIO_NUM_15

void app_main(void)
{
    gpio_config_t io = {
        .pin_bit_mask = 1ULL << LED_GPIO,
        .mode = GPIO_MODE_OUTPUT,
        .pull_up_en = GPIO_PULLUP_DISABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_DISABLE,
    };
    ESP_ERROR_CHECK(gpio_config(&io));
    gpio_set_level(LED_GPIO, 1); /* off */

    ESP_ERROR_CHECK(rtc_gpio_init(GPIO_NUM_0));
    ESP_ERROR_CHECK(rtc_gpio_set_direction(GPIO_NUM_0, RTC_GPIO_MODE_OUTPUT_ONLY));
    rtc_gpio_pullup_dis(GPIO_NUM_0);
    rtc_gpio_pulldown_dis(GPIO_NUM_0);

    ulp_lp_core_cfg_t cfg = {
        .wakeup_source = ULP_LP_CORE_WAKEUP_SOURCE_HP_CPU,
    };

    ESP_ERROR_CHECK(ulp_lp_core_load_binary(ulp_led_bin_start,
                                            ulp_led_bin_end - ulp_led_bin_start));
    ESP_ERROR_CHECK(ulp_lp_core_run(&cfg));

    printf("LP core started; watching ulp_loops and ulp_level\n");
    printf("heap_free=%lu main_stack_hwm=%lu bytes\n",
           (unsigned long)esp_get_free_heap_size(),
           (unsigned long)uxTaskGetStackHighWaterMark(NULL) * sizeof(StackType_t));

    uint32_t last = 0;
    bool led_on = false;

    while (1) {
        uint32_t now = ulp_loops;

        if (now != last) {
            last = now;
            led_on = !led_on;
            gpio_set_level(LED_GPIO, led_on ? 0 : 1);
            printf("lp_loops=%lu level=%lu\n",
                   (unsigned long)now, (unsigned long)ulp_level);
        }

        vTaskDelay(pdMS_TO_TICKS(50));
    }
}
```

逐段：

- `gpio_config` 把 GPIO15 配成输出；`gpio_set_level(..., 1)` 先关灯（低电平点亮）。
- `rtc_gpio_init(GPIO_NUM_0)` 必须在 `ulp_lp_core_load_binary()` 之前：它把 D0/GPIO0 的 IO MUX 切到 RTC/LP 功能，LP 的 `ulp_lp_core_gpio_*` 才能控制这个 pad。头文件注释里写得很直接：“If IO is used in LP application, `rtc_gpio_init` must be called at least once for the using IO before loading LP core firmware in HP Code.”
- `ulp_lp_core_load_binary` 把嵌入的 `ulp_led.bin` 拷到 LP SRAM。
- `ulp_lp_core_run` 启动 LP；`wakeup_source = ULP_LP_CORE_WAKEUP_SOURCE_HP_CPU` 表示由 HP 触发，不依赖 LP timer。
- `ulp_loops`/`ulp_level` 是生成的 `ulp_led.h` 里的声明；LP 侧同名变量会被加 `ulp_` 前缀导出。
- HP 每 50 ms 看一次 `ulp_loops`；LP 每 0.5 s 加一，所以 LED 大约 1 Hz 翻转。
- `esp_get_free_heap_size()` 打印启动后的空闲 heap；`uxTaskGetStackHighWaterMark(NULL) * sizeof(StackType_t)` 是当前 main task 的栈高水位（API 返回 `StackType_t` 字数，乘 4 才是字节）。这两行用来验证 3.4 的 32 KiB main stack 预算，后面可以删掉。

## 3.3 为什么 LED 是 HP 点

C6 的 LP IO 是 RTC IO 的 0–7。XIAO 的映射：

| XIAO 丝印 | C6 GPIO | 能否给 LP 用 |
| --- | --- | --- |
| D0 | GPIO0 | 是，`LP_IO_NUM_0` |
| D1 | GPIO1 | 是，`LP_IO_NUM_1` |
| D2 | GPIO2 | 是，`LP_IO_NUM_2` |
| D3 | GPIO21 | 否 |
| 板载 LED | GPIO15 | 否 |

所以 LP 程序里点的是 D0（`LP_IO_NUM_0`），板载 LED 仍然由 HP 的 GPIO15 驱动。HP 读 LP 的计数器来决定什么时候翻灯——这就是两个核的交互。

## 3.4 HP SRAM 和 main stack

`CONFIG_ESP_MAIN_TASK_STACK_SIZE=32768` 落到 HP SRAM 上，不是 linker 预留一个 32 KiB 段，而是从 heap 里划出 main task 的栈：

```text
0x40800000  ┌────────────────────────────────────────┐
            │ 静态 IRAM/DRAM：约 49 KiB              │  .iram0.text/.iram0.data/.dram0.data/.dram0.bss
0x4080C3D0  ├────────────────────────────────────────┤  _heap_start
            │ 运行时 heap：约 460 KiB                │  main task 栈、其它 FreeRTOS 任务栈、TCB、malloc
0x4086E610  ├────────────────────────────────────────┤  linker sram_seg 末尾（441.5 KiB）
            │ ROM/bootloader 保留：约 70.5 KiB       │  bootloader loader、ROM stack；运行时部分回收进 heap
0x40880000  └────────────────────────────────────────┘  512 KiB 物理上限
```

- 物理 HP SRAM 是 512 KiB（`0x40800000`–`0x40880000`），但链接器 `sram_seg` 到 `0x4086E610` 结束（441.5 KiB，见 `components/esp_system/ld/esp32c6/ld.hp_mem_defs` 的 `SRAM_SEG_END`）；上面约 70.5 KiB 是 ROM/bootloader 保留区。app 启动后一部分会被回收进 heap。
- 本 app 静态段到 `_heap_start = 0x4080C3D0`，占 48.95 KiB（`.iram0.text` 38076 + `.iram0.data` 4 + `.dram0.data` 7802 + `.dram0.bss` 4232 + 对齐/noinit）。
- 实测构建（32 KiB main stack）的 `heap_init` 日志：

```text
I (81) heap_init: At 4080C3D0 len 00070240 (448 KiB): RAM
I (81) heap_init: At 4087C610 len 00002F54 (11 KiB): RAM
I (82) heap_init: At 5000100C len 00002FDC (11 KiB): RTCRAM
```

前两块是 HP SRAM 的 heap：`0x4080C3D0` 起 448 KiB，`0x4087C610` 起 11 KiB；第三块是 LP RAM 剩余给 HP 的 `lp_ram_seg`（约 11 KiB）。

按顶层预算看：

| 项 | 预算/实测 | 说明 |
| --- | --- | --- |
| HP SRAM 物理总量 | 512 KiB | `0x40800000`–`0x40880000` |
| 静态 IRAM/DRAM | 48.95 KiB | `.iram0.text` 38076 + `.iram0.data` 4 + `.dram0.data` 7802 + `.dram0.bss` 4232 + 对齐/noinit，到 `_heap_start` |
| 运行时 HP heap | 448 KiB + 11 KiB | `heap_init` 的两块 RAM；另有 11 KiB RTCRAM 来自 LP RAM |
| main task stack | 32 KiB（+512 B） | `CONFIG_ESP_MAIN_TASK_STACK_SIZE=32768`；从 heap 分配，`ESP_TASK_MAIN_STACK = 32768 + TASK_EXTRA_STACK_SIZE(512)` |
| 启动后剩余 heap | `heap_free=435936`（425.7 KiB） | `esp_get_free_heap_size()`（含 RTCRAM 池）；除 main stack 外的 FreeRTOS 任务栈、TCB 和 app `malloc` 都从这里出；Wi-Fi/BLE 等会额外占用 |

几个容易混的点：

- **main stack 不是“唯一的 stack”**。ESP-IDF 启动 FreeRTOS 时，`esp_startup_start_app()` 调用 `xTaskCreatePinnedToCore(main_task, "main", ESP_TASK_MAIN_STACK, ...)`，然后才 `vTaskStartScheduler()`；`app_main()` 是在名为 `main` 的 FreeRTOS task 里执行的。其它任务（idle、timer、event、用户任务）各有自己的栈，也都来自 heap。
- **`CONFIG_ESP_MAIN_TASK_STACK_SIZE` 不是 linker section**。它只是创建 main task 时传给 `xTaskCreate` 的栈大小；真正的 `32 KiB + 512 B` 在启动时从 heap 划走。Kconfig 默认 3584 只是 main task 的默认值，不是给 Wi-Fi/其它任务的预算。
- **FreeRTOS 任务没有“前 32K 给 main、后多少给 tasks”的固定分区**。`xTaskCreate` 时才从 heap 分配；所以本文把它写成顶层预算：先给 main task 32 KiB，再把剩余 heap 留给其它任务和 app；以后内存吃紧时按高水位往下收。
- **32 KiB 是预算，不是实测需求**。app 里打印 `uxTaskGetStackHighWaterMark(NULL) * sizeof(StackType_t)`，启动后 high-water 还剩 32512 字节；按 `32 KiB + 512 B` 的分配，约用了 768 字节。这给后续把 main stack 降到 8 KiB/16 KiB 留了依据，而不是一上来猜 4 KiB。
- 如果确实需要固定地址的静态栈，可以用 `xTaskCreateStatic` 或自定义 linker；本文保持 IDF 默认的 heap 分配，不引入额外静态分区。

# 4. LP 核：独立程序和共享内存

## 4.1 LP 程序

`main/ulp/main.c`：

```c
#include <stdint.h>

#include "ulp_lp_core_gpio.h"
#include "ulp_lp_core_utils.h"

volatile uint32_t loops;
volatile uint32_t level;

int main(void)
{
    ulp_lp_core_gpio_init(LP_IO_NUM_0);
    ulp_lp_core_gpio_output_enable(LP_IO_NUM_0);

    while (1) {
        level ^= 1u;
        ulp_lp_core_gpio_set_level(LP_IO_NUM_0, level);
        loops++;
        ulp_lp_core_delay_us(500000);
    }

    return 0;
}
```

- 这是 LP 核的 `main`，不是 HP 的 `main`。它由 ULP 工具链编译成 `ulp_led.elf`/`ulp_led.bin`，再嵌进 HP 镜像。
- `ulp_lp_core_gpio_init(LP_IO_NUM_0)` 把 LP GPIO0 切到 RTC 功能；`output_enable` 打开输出。
- `ulp_lp_core_gpio_set_level` 翻 D0；`ulp_lp_core_delay_us(500000)` 是 LP 核的忙等，0.5 秒。
- `loops++` 和 `level` 是普通的全局变量；它们落在 LP SRAM，HP 可以通过生成的 `ulp_loops`/`ulp_level` 直接读。
- LP `main` 不会返回；返回时 IDF 的启动代码会自动 `ulp_lp_core_halt()`。

## 4.2 LP RAM 和共享内存

LP RAM 16 KB 在 `0x50000000`–`0x50004000`。`sdkconfig.defaults` 的 `CONFIG_ULP_COPROC_RESERVE_MEM=4096` 从低地址切出 4 KB 给 LP 核：

```text
0x50004000  +---------------------------+
            | lp_reserved_seg (24 B)    |  RTC 保留
0x50003fe8  +---------------------------+
            | lp_ram_seg (12264 B)      |  HP 可用
0x50001000  +---------------------------+
            | ULP reserve (4096 B)      |  LP: code/data + ulp_loops/ulp_level
0x50000000  +---------------------------+
```

- `CONFIG_ULP_COPROC_RESERVE_MEM` 从 `0x50000000` 开始切出 N 字节给 LP 核；C6 的默认值是 **4096**，范围 `32`–`16352`。本构建 `RESERVE_RTC_MEM` 是 24 字节，剩余 `lp_ram_seg` 长度是 `0x4000 - N - 24`；N=4096 时是 `0x2fe8` = 12264 字节。N 越大，留给 HP 的 `lp_ram_seg` 越小。
- `ulp_led.bin` 是 4096 字节，因为 `ulp_embed_binary` 会补到 `CONFIG_ULP_COPROC_RESERVE_MEM`；真实 LP ELF 的 text+data+bss 是 1506 字节（最高段到 `0x50000610`），reserve 里还留有约 2.5 KB。LP ELF 超过 reserve 时再增大 `CONFIG_ULP_COPROC_RESERVE_MEM`，但 LP RAM 只有 16 KB。
- LP 程序里的 `loops`、`level` 是 LP SRAM 中的变量；`esp32ulp_mapgen.py` 在构建时把它们导出到 `ulp_led.h`，名字加 `ulp_` 前缀。
- HP 侧 `#include "ulp_led.h"` 后直接读 `ulp_loops`，不需要 mailbox、不需要 IPC。它是同一块 SRAM 的普通 load/store；LP 在写、HP 在读，所以变量在 LP 侧声明为 `volatile`。
- `ulp_lp_core_load_binary()` 把 `ulp_led.bin` 拷到 `0x50000000` 起的 reserve；所以 LP 代码、数据、`ulp_loops`、`ulp_level` 都在这个 reserve 里。

## 4.3 LP 的启动和唤醒

- `ulp_lp_core_load_binary()` 把 `ulp_led.bin` 从 HP 镜像拷到 LP SRAM。
- `ulp_lp_core_run()` 配置唤醒源并启动 LP。这里用 `ULP_LP_CORE_WAKEUP_SOURCE_HP_CPU`：由 HP 触发，不依赖 LP timer。
- LP 程序自己 `while (1)`，不会睡；HP 也一直跑。这个 demo 不是低功耗场景，只是证明两个核能同时工作并通过 SRAM 交互。
- 如果你要让 LP 在 HP 睡眠时跑，把唤醒源换成 LP timer/GPIO，并在 HP 侧配置 `esp_sleep_enable_ulp_wakeup()`；那是另一个场景，本文不展开。

# 5. 构建、烧录、串口

## 5.1 构建

这里是第 3、4 节完整 app 的构建；2.6 用空 `main.c` 验证过配置和构建链路。

```bash
cd ~/xiao-c6-idf
# IDF_DIR 见 1.0；新 shell 先 export
. "$IDF_DIR/export.sh"
idf.py set-target esp32c6   # 首次配置
idf.py build
```

`idf.py set-target esp32c6` 只在首次配置跑；它会生成 `sdkconfig`，把 target 固定为 `esp32c6`。之后直接 `idf.py build` 即可。

实测末尾：

```text
[1172/1175] Building C object CMakeFiles/xiao_c6_idf.elf.dir/project_elf_src_esp32c6.c.obj
[1173/1175] Linking CXX executable xiao_c6_idf.elf
[1174/1175] Generating binary image from built executable
Successfully created ESP32-C6 image.
Generated /home/tengfei/xiao-c6-idf/build/xiao_c6_idf.bin
[1175/1175] cd /home/tengfei/xiao-c6-idf/build && ... check_sizes.py ...
xiao_c6_idf.bin binary size 0x291b0 bytes. Smallest app partition is 0x100000 bytes. 0xd6e50 bytes (84%) free.

Project build complete.
```

几个数字：

- app `0x291b0` = 168368 字节，默认 app 分区 1MB，余量 84%。
- bootloader `0x56f0` 字节，32% 空闲。
- LP 二进制 `4096` 字节（填充到 reserve；实际 LP ELF 1506 字节）。
- `ulp_led.elf` 121108 字节是带调试信息的 LP ELF；真正加载的是 `ulp_led.bin`。

## 5.2 烧录

```bash
idf.py -p /dev/ttyACM0 flash
```

实测：

```text
Writing at 0x000056f0 100.0% 13.58kB/13.58kB
Wrote 22256 bytes (13906 compressed) at 0x00000000 in 0.2 seconds (1010.3 kbit/s).
Verifying written data...
Hash of data verified.

Writing 'partition_table/partition-table.bin' at 0x00008000...
Comparing flash contents against new data...
'partition_table/partition-table.bin' at 0x00008000 already in flash, skipping write.

Writing 'xiao_c6_idf.bin' at 0x00010000...
Flash will be erased from 0x00010000 to 0x00039fff...
Wrote 168368 bytes (86683 compressed) at 0x00010000 in 0.5 seconds (2497.0 kbit/s).
Verifying written data...
Hash of data verified.

Hard resetting via RTS pin...
Done
```

`idf.py flash` 写三段：bootloader `0x0`、partition table `0x8000`、app `0x10000`。`0x0` 不再是你自己的 `0xE9` 裸镜像，而是 IDF 的 bootloader；它再加载 `0x10000` 的 app。

## 5.3 串口

```bash
idf.py -p /dev/ttyACM0 monitor
```

或者不启动 monitor，直接读 CDC：

```bash
stty -F /dev/ttyACM0 115200 raw -echo
cat /dev/ttyACM0
```

实测输出：

```text
LP core started; watching ulp_loops and ulp_level
heap_free=435936 main_stack_hwm=32512 bytes
lp_loops=14 level=0
lp_loops=15 level=1
lp_loops=16 level=0
lp_loops=17 level=1
lp_loops=18 level=0
lp_loops=19 level=1
lp_loops=20 level=0
lp_loops=21 level=1
```

- `lp_loops` 每 0.5 秒加一；`level` 在 0/1 之间翻。
- 板载 LED 跟着 `lp_loops` 翻，约 1 Hz；D0（LP GPIO0）也在同一节奏翻转。D0 可以用示波器/万用表看；本文用共享变量和 LED 验证 LP 在跑。
- 退出 monitor 按 `Ctrl+]`。

如果 monitor 没有输出，先拔插一次 USB-C。`idf.py flash` 末尾的 “Hard resetting via RTS pin” 在 USB-SJ 上不一定能让 app 重新跑；拔插是最可靠的复位。

# 6. 调试 LP 核

## 6.1 能 debug，但不是 HP 那种默认配置

LP 核在 JTAG 上是独立的 RISC-V 调试目标；OpenOCD 用 `esp32c6-lpcore-builtin.cfg` 就能同时看到两个核：

```bash
openocd -f board/esp32c6-lpcore-builtin.cfg
```

实测日志：

```text
Info : [esp32c6.lp.cpu] Hardware thread awareness created
Info : [esp32c6.hp.cpu0] Examined RISC-V core
Info : [esp32c6.lp.cpu] Core 1 could not be made part of halt group 1.
Info : [esp32c6.lp.cpu] datacount=2 progbufsize=16
Info : [esp32c6.lp.cpu] Examination succeed
Info : [esp32c6.hp.cpu0] Target halted, PC=0x408041E8, debug_reason=00000000
```

GDB 侧要额外加载 LP 的符号：

```bash
riscv32-esp-elf-gdb build/xiao_c6_idf.elf
```

```gdb
(gdb) add-symbol-file build/esp-idf/main/ulp_led/ulp_led.elf
(gdb) target extended-remote :3333
(gdb) info threads
```

实测：

```text
  Id   Target Id                                                              Frame
* 1    Thread 1 "esp32c6.hp.cpu0" (Name: esp32c6.hp.cpu0, state: breakpoint)  0x40000000 in ?? ()
  2    Thread 2 "esp32c6.lp.cpu" (Name: esp32c6.lp.cpu, state: debug-request) reset_vector () at .../components/ulp/lp_core/lp_core/start.S:14
```

两个 thread 都在：`esp32c6.hp.cpu0` 和 `esp32c6.lp.cpu`。LP 的 `reset_vector` 来自 LP ELF 的启动代码；`add-symbol-file` 之后，LP 侧的 `main`、`ulp_loops` 等符号都能用。

## 6.2 正确的断点流程

LP 的启动比 HP 晚，而且 OpenOCD 连接时会把两个核都 halt。IDF 的 `debugging` 示例用的是：

```gdb
(gdb) monitor reset halt
(gdb) thb main
(gdb) continue
```

- `monitor reset halt` 让 HP 从复位开始，LP 也会重新走启动流程。
- `thb main` 是临时硬件断点；因为 HP app 的入口叫 `app_main`，`main` 会解析到 LP 程序的 `main`。
- `continue` 后 HP 先跑起来，LP 被加载并进入 `main`，断点命中；这时 `info threads` 里 LP 就在 `main`，而不是 `reset_vector`。

LP 侧如果想用 `-O0` 编译，方便单步：

```cmake
target_compile_options(${ULP_APP_NAME} PRIVATE -O0)
```

这行只在 LP 有独立子工程时有效，也就是 IDF `debugging` 示例的 `ulp_add_project()` 写法：`main/ulp/CMakeLists.txt` 里才有 `${ULP_APP_NAME}` 这个 target。本文用的是 `ulp_embed_binary()`，LP 源码在 IDF 的外部 ULP 工程里编译，父工程的 `main/CMakeLists.txt` 里没有这个 target，直接加会找不到 target；所以本文保持默认的 `-Os`。

如果改用 `ulp_add_project()`，代价是 `-O0` 会让 LP 二进制变大，注意 `CONFIG_ULP_COPROC_RESERVE_MEM`。LP 核的异常模型很有限，写 `0x0` 这类操作不一定会像 HP 那样 panic；IDF 示例用 UBSan 来兜底，同样加在 LP 子工程的 `CMakeLists.txt` 里：

```cmake
target_compile_options(${ULP_APP_NAME} PRIVATE -fsanitize=undefined -fno-sanitize=shift-base)
```

## 6.3 限制

- 调试 LP 时，HP 和 LP 都不能进 sleep；任何一方睡眠都不支持。
- LP 只有 2 个硬件断点；`thb`/`hbreak` 会同时占用两个核的断点资源。
- OpenOCD 的 FreeRTOS 支持在 LP 调试时关闭；GDB 里看到的是两个 thread，不是 FreeRTOS task 列表。
- `Core 1 could not be made part of halt group 1` 是正常的：LP 不在 HP 的 halt group 里，OpenOCD 单独管理它。
- 调试结束后 `detach`；如果 app 不继续跑，`monitor reset run` 或拔插 USB-C。

## 6.4 和 HP 调试的区别

HP 调试用 `board/esp32c6-builtin.cfg`，GDB 直接 `target extended-remote`，默认就是 HP。LP 调试必须：

1. 换 `esp32c6-lpcore-builtin.cfg`；
2. `add-symbol-file` 加载 LP 的 ELF；
3. 用 `thb main`/`continue` 等 LP 启动，而不是在 attach 时直接对 LP 下断点（attach 时 LP 可能还在 `reset_vector`）。

# Ending
idf 这种开发模式确实是笔者现在不偏爱的。一方面，我认可esp厂商做的一些工作，他们确实提供了一个不错的基础开发框架，工程的成熟度也相对较高。
但是对于我而言，我目前要么是希望获得裸机程序的绝对控制权；要么是像FreeRTOS或者其他RTOS而言给我一套干净的解决方案。
可能是我用的太浅，坦率的说我没有get到idf的点，用git submodule组织的仓库、虚拟环境加idf.py设置的target、python + menuconfig的配置开关、魔改的freeRTOS，让我在使用的时候注意力很容易就发散掉了。最终呈现出来的篇幅应该比写前言的时候构想的少不少，但是快乐第一吧。