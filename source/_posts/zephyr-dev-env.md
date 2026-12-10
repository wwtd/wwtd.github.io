---
title: Zephyr 开发环境搭建：XIAO ESP32C6 上游板级配置
date: 2026-12-10 12:00:00
tags:
  - Zephyr
  - ESP32-C6
  - XIAO
  - 开发环境
---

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

目录：

```text
apps/led_shell/
├── CMakeLists.txt
├── prj.conf
└── src/main.c
```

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
