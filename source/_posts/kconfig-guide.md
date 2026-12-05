---
title: 理解Kconfig：假如我要在代码里放2w个配置开关
date: 2026-12-02 20:00:00
tags:
  - Kconfig
  - toybox
  - 构建系统
  - 配置管理
---

# 前言
Kconfig是一套被很多开源项目复用的配置描述方法，Linux的[Kconfig Language](https://docs.kernel.org/kbuild/kconfig-language.html)文档可以当作Kconfig语言层的事实参考，但它不是跨项目的命令/文件规范。
那我们如果想深入了解一下Kconfig，要从哪里开始呢？
笔者认为，对于Kconfig的宏观理解要比具体细节更重要。本文将试图从Kconfig的宏观流程，尝试建立一个基础通用的Kconfig理解框架。
# 谁在使用 Kconfig
Kconfig起源于Linux kernel，当前有很多底层项目都在用：
| 项目 | 配置入口 | 实现/特点 |
|---|---|---|
| Linux | `Kconfig` | `scripts/kconfig` 的 C 前端；Kbuild 消费 `auto.conf`/`autoconf.h` |
| U-Boot | `Kconfig` | 语言来自 Linux；保留旧配置兼容层，额外生成 `include/autoconf.mk` |
| BusyBox | `Config.in` | 用 Kconfig 选择 applet |
| Buildroot | `Config.in` | 系统级配置，可进入各组件的独立配置空间 |
| Zephyr | `Kconfig` | 使用 Python 的 Kconfiglib，并带项目扩展；CMake/Ninja |
| toybox | `Config.in` | `make defconfig` 用自研生成器；`make menuconfig` 用旧快照 |

其中Linux 的 C 工具是一套，Kconfiglib 是独立的 Python 实现（Zephyr、ESP-IDF、ACRN 使用），U-Boot/BusyBox/Buildroot 通常带 Linux 风格的衍生版本，toybox 则把自研生成器和旧快照放在同一个项目里。
## 社区共识
尽管不同社区有不同的实现，但有一些约定是跨项目的共识：
1. **有大致相同的声明式符号模型**：`config`、类型、prompt、`depends on`、`default`、`choice`、`help`。
2. **有大致相同的用户输入求解流程**：用户写`y`不等于最终是`y`。
3. **生成的`.config`有相似的描述语法**：通常用`CONFIG_`前缀，`n`写成 `# CONFIG_X is not set`。
4. **导出层是必需的**：`.config`要转成Make变量、C 头文件或文件列表，构建/编译才能消费。
5. **Kconfig 不负责编译和链接**：它只决定哪些代码或能力进入构建。
## 不同方言
Kconfig在不同项目的工具链和边界能力上是有差异的，也算是一些方言：
| 维度 | 常见差异 |
|---|---|
| 语法 | 文件叫 `Kconfig` 还是 `Config.in`；`select`/`imply`/`range`/预处理函数的支持程度不同 |
| 命令 | `olddefconfig`、`silentoldconfig`、`savedefconfig` 等目标名不同 |
| 输出 | `auto.conf`、`autoconf.h`、`config.h`、`build.sh` 等命名不同 |
| 构建 | Make/Kbuild、CMake/Ninja、自定义 shell 脚本 |

# Kconfig 的三个阶段
Kconfig不是Linux的专利，也不绑定某个构建系统。把它大致拆成三个阶段会帮助我们理解：
| 阶段 | 回答的问题 | 输入 | 输出 | 典型工具 |
|---|---|---|---|---|
| ① 配置定义 | 系统有哪些开关？它们是什么关系？ | `Kconfig` / `Config.in` | 配置符号树 | 手写，或由脚本生成 |
| ② 配置选择 | 用户怎么配置？怎样得到合法结果？ | defconfig、旧 `.config`、菜单选择 | `.config` | `conf`、`mconf`、Kconfiglib |
| ③ 配置消费 | 这些选择怎样影响构建？ | `.config` | 宏、Make 变量、文件列表、构建产物 | `make`、项目脚本、编译器 |

最重要的一点：**`.config` 是配置系统和构建系统之间的接口，是中间产物，不是最终的编译结果。**

```text
① 配置定义
[输入 A] 配置描述：Kconfig / Config.in
         符号、类型、依赖、默认值、help
              |
② 配置选择
[输入 B] 配置输入：defconfig / 旧 .config / 配置片段 / menuconfig 选择
              |
              |  两者一起交给前端
              v
[工具] 配置前端：解析 + 约束求解
       Linux:  scripts/kconfig/conf、mconf、nconf
       Zephyr: Kconfiglib
       toybox: scripts/kconfig.c（defconfig）
               kconfig/ 里的旧 mconf（menuconfig）
       常用命令: make defconfig、make menuconfig
                 make oldconfig、make olddefconfig
              |
              v
[中间产物] .config
           纯文本快照：CONFIG_FOO=y
                       # CONFIG_BAR is not set
              |
③ 配置消费
              |  [工具/命令] 导出/同步
              |  Linux: 正常 make 自动同步，或 make prepare
              |  U-Boot: make silentoldconfig 等
              |  toybox: scripts/make.sh（由 make toybox 调用）
              v
[导出产物] auto.conf             （Make 变量）
           autoconf.h / config.h （C 宏）
           build.sh / 文件列表    （构建脚本）
              |
              |  [消费者] 构建系统 + 编译器 + 链接器
              |  make/Kbuild、cmake --build、ninja、自定义 shell
              v
[输出] 目标文件 / 库 / 可执行文件 / 镜像
```
## ① 配置定义
`Kconfig` 和 `Config.in` 描述“系统认识哪些符号”。一个最小片段：
```text
config USB_STORAGE
    bool "USB Mass Storage support"
    depends on USB
    depends on SCSI
    help
      USB storage driver.
```
这里没有实现任何功能，只是告诉 Kconfig：
- 有一个`USB_STORAGE`符号；
- 类型是`bool`；
- 菜单里显示`USB Mass Storage support`；
- 只有`USB`和`SCSI`都满足时才能开启。

`source` 可以把其他文件读进来，所以配置树通常分散在多个目录。toybox 的 `Config.in` 甚至是由脚本从 C 源文件里生成的。

## ② 配置选择
选择阶段把“描述”和“用户输入”一起交给前端，处理默认值、依赖和互斥关系，最后写出 `.config`。
`.config` 不是用户勾选的原始记录，而是求解后的结果：
```text
CONFIG_USB=y
CONFIG_SCSI=y
CONFIG_USB_STORAGE=y
# CONFIG_USB_STORAGE_DEBUG is not set
```
`make menuconfig`会保留仍然有效的选择，补上新增符号的默认值，再重新计算；`make defconfig`则是用项目提供的种子和默认值生成一份配置。
### depends on、select 和 imply
这三个关键字可以先记成一句话：**depends on 管自己能不能开，select 强行带动别人，imply 只是建议。**
| 关键字 | 作用 |
|---|---|
| `depends on` | 依赖不满足，自己就不能开 |
| `select` | 自己开了，就强行把目标打开 |
| `imply` | 自己开了，建议目标打开，但不强制 |

**depends on：依赖不满足，自己就不能开。** `USB_STORAGE` 依赖 `USB` 和 `SCSI`，所以：
| USB | SCSI | USB_STORAGE 是否可选 |
|---|---|---|
| n | n | 不可开启 |
| y | n | 不可开启 |
| n | y | 不可开启 |
| y | y | 可以开启 |

它不会因为你打开了`USB_STORAGE`就自动打开`USB`或`SCSI`。依赖不满足时，选项可能被隐藏，也可能无法被设为`y`。
**select：我开了，就强行把别人也打开。** 例如：
```text
config USB_STORAGE
    bool "USB Mass Storage support"
    select SCSI
```
当`USB_STORAGE=y`时，`SCSI`会被强制设为`y`。注意，**`select`不会检查目标符号自己的`depends on`**：如果`SCSI`还依赖某个没有满足的平台条件，`select`仍可能把它抬起来，造成不合法的组合。因此Linux文档建议：能用 `depends on`表达的关系，不要随手用`select`。

**imply：我开了，建议别人也开，但不强制。** 目标仍然可以因为依赖不满足或用户选择而保持`n`。
三态符号还有一个常见约束：如果`A`依赖`B`，而`B`只能取到`m`，那么`A`也不能取`y`。
`default`是另一件事：它只在没有有效用户选择时提供值，不会强行打开别的符号。

## ③ 配置消费
`.config`本身通常不直接被编译器读取。项目会先把它翻译成构建输入：
| 导出物 | 谁读 | 用途 |
|---|---|---|
| `auto.conf` | Make/Kbuild | 把 `CONFIG_*` 变成 Make 变量 |
| `autoconf.h` / `config.h` | C 预处理器 | 生成 `#define` 宏 |
| 文件列表 / `build.sh` | 构建脚本 | 决定哪些源文件参与编译 |

Linux 的典型路径是：
```text
include/config/auto.conf        # Make 变量
include/generated/autoconf.h    # C 宏
```
toybox 用`generated/config.h`和`generated/build.sh`；Zephyr 用 `autoconf.h`。名字不同，角色相同。
消费阶段通常有两层：
- **构建系统层面**：决定编译哪些 `.c`、链接哪些对象。
- **C 代码层面**：通过 `#ifdef CONFIG_*`、`#define` 或项目自己的宏控制代码片段。

Kconfig 到这里就结束了。它不编译代码，也不链接镜像。

# 为什么会长成这样
Linux早期用过CML（Configuration Menu Language），在2.5开发周期（约 2.5.45）逐步换成了Kconfig。它不是先有一套通用配置理论、再拿来套 Linux，而是从内核大量硬件、架构和功能组合的配置实践中长出来的。
两个直接影响：
- **bool** 对应大量“编进去 / 不编”的功能开关。
- **tristate** 对应内核模块：`n` 不编译、`m` 编译成模块、`y` 编进内核。不是所有功能都适合模块化，所以内核里仍然大量使用 `bool`。
- `int`、`hex`、`string` 则用于数值、地址、名称等参数，而不是单纯的功能开关。

用 JSON 当然也能描述这些符号和依赖：
```json
{
  "USB_STORAGE": {
    "type": "bool",
    "depends_on": ["USB", "SCSI"]
  }
}
```
但这不是格式之争。给JSON加上解析器、依赖求解器、默认值计算、菜单前端和导出脚本，它一样可以完成“定义 → 选择 → 消费”的流程，最后也可以产出 JSON 形式的中间配置，再生成Make变量或C宏。**Kconfig并不是唯一能实现这套流程的技术；它只是社区当年选中的那套DSL和工具链。** 区别主要在表达方式：Kconfig 的语法在大型项目里更紧凑，菜单、依赖和默认值写起来更自然，而且已经有成熟的前端和生态；JSON可读性好，但描述依赖更啰嗦，解析、求解、菜单和迁移都要自己补。社区选择Kconfig，不等于JSON做不到同样的事；`.config` 这个中间层也可以换成JSON文件。

# toybox：三个阶段的具体样子
toybox 是一个小型、真实的主线项目，适合观察完整链路。本文固定到提交 `6a0c0ef5eeb2c43e4feef9781398c1718b8bddcb`：
```bash
git clone https://github.com/landley/toybox.git
cd toybox
git checkout 6a0c0ef5eeb2c43e4feef9781398c1718b8bddcb
make defconfig
make -j"$(nproc)" toybox
```
## 定义：Config.in 不全是手写的
toybox 顶层 `Config.in` 只有一句关键内容：
```text
source generated/Config.in
```
`generated/Config.in`由`scripts/genconfig.sh`从`toys/*/*.c`的头部注释里抽取。例如`cat`的定义直接写在C文件里：
```c
USE_CAT(NEWTOY(cat, "uvte", TOYFLAG_BIN))

config CAT
  bool "cat"
  default y
```
这说明 **Kconfig 的输入文件本身也可以是生成的**。阅读项目时，不要只找 `Kconfig` 这个名字。
## 选择：两套前端和 .config
`make defconfig`走的是`scripts/kconfig.c`，一个轻量生成器；源码里还标着`// TODO: parentheses, select`。而`make menuconfig`走的是 `kconfig/`目录里的`mconf`，其README写明它是Linux 2.6.12 kconfig的快照。
同一份`Config.in`，两套前端，语法子集还不完全一样。这也是“Kconfig 是一族实现，不是单一程序”的直接证据。
生成的 `.config` 里有：
```text
CONFIG_CAT=y
# CONFIG_GETENFORCE is not set
```
## 消费：scripts/make.sh 到 config.h
构建时 `scripts/make.sh` 根据 `.config` 生成 `generated/config.h`：
```c
#define CFG_CAT 1
#define USE_CAT(...) __VA_ARGS__
#define SKIP_CAT(...)
```
`toys.h`包含这个头文件，`cat.c`顶部的`USE_CAT(...)`决定`cat`是否注册进命令表。关闭`CONFIG_CAT`后，`./toybox cat`会变成`Unknown command cat`。
`make.sh`还会根据`.config`里的符号筛选要编译的源文件，并生成 `generated/build.sh`。不同版本的toybox组织方式不完全一样；有的版本用 `cfg2files`，本文这个提交是在`make.sh`里用`TOYFILES`完成筛选。
## 选择阶段的一个实验
`GETENFORCE`依赖`TOYBOX_SELINUX`。默认配置里两者都没开：
```text
# CONFIG_GETENFORCE is not set
# CONFIG_TOYBOX_SELINUX is not set
```
手工把`GETENFORCE`改成`y`，再重新求解：
```bash
sed -i 's/^# CONFIG_GETENFORCE is not set/CONFIG_GETENFORCE=y/' .config
make silentoldconfig
grep GETENFORCE .config
```
结果又变回：
```text
# CONFIG_GETENFORCE is not set
```
原因就是`depends on TOYBOX_SELINUX`没有满足。用户输入不是无条件生效的，必须经过求解器。
# 把 Kconfig 用到自己的项目里
toybox是别人写好的项目。要验证自己是否真的理解，最好的方式是做一个最小项目，让Kconfig生成`.config`，再让C代码消费它。
这里使用Kconfiglib。它是独立的Python实现，不用把Linux的`scripts/kconfig`搬出来；它的`menuconfig`、`alldefconfig`和`genconfig`正好对应配置前端和导出层。
## 项目结构
```text
mini-kconfig/
├── Kconfig
├── Makefile
└── main.c
```
## Kconfig
```text
mainmenu "Mini Kconfig Demo"

config APP_HELLO
    bool "Enable hello"
    default y
    help
      Print a greeting.

config APP_NAME
    string "Name to greet"
    depends on APP_HELLO
    default "world"

config APP_REPEAT
    int "Repeat count"
    depends on APP_HELLO
    range 1 5
    default 1

config APP_VERBOSE
    bool "Verbose output"
    depends on APP_HELLO
    default n
    help
      Print the current iteration.
```
这里留了四个开关：是否启用问候、问候谁、重复几次、是否输出详细进度。`APP_NAME`、`APP_REPEAT`、`APP_VERBOSE`都依赖`APP_HELLO`，关掉主开关后它们会一起消失。
## main.c
```c
#include <stdio.h>
#include "autoconf.h"

int main(void)
{
#ifdef CONFIG_APP_HELLO
    for (int i = 0; i < CONFIG_APP_REPEAT; i++) {
        printf("Hello, %s!\n", CONFIG_APP_NAME);
#ifdef CONFIG_APP_VERBOSE
        printf("  iteration %d/%d\n", i + 1, CONFIG_APP_REPEAT);
#endif
    }
#else
    puts("hello is disabled");
#endif
    return 0;
}
```
## Makefile
```makefile
KCONFIG ?= Kconfig
KCONFIG_CONFIG ?= .config
CC ?= cc
CFLAGS ?= -Wall -Wextra -O2

all: app

$(KCONFIG_CONFIG):
	olddefconfig $(KCONFIG)

autoconf.h: $(KCONFIG_CONFIG) $(KCONFIG)
	genconfig --header-path $@ $(KCONFIG)

app: main.c autoconf.h
	$(CC) $(CFLAGS) -I. -o $@ main.c

menuconfig:
	menuconfig $(KCONFIG)

defconfig:
	alldefconfig $(KCONFIG)

clean:
	rm -f app autoconf.h $(KCONFIG_CONFIG) $(KCONFIG_CONFIG).old

.PHONY: all menuconfig defconfig clean
```
## 跑起来
先安装 Kconfiglib，再生成默认配置、编译并运行：
```bash
python3 -m venv .venv
. .venv/bin/activate
pip install kconfiglib

make defconfig
make
./app
```
`make defconfig`调用`alldefconfig Kconfig`，生成`.config`；`make`调用`genconfig`生成`autoconf.h`，然后编译。默认输出：
```text
Hello, world!
```
生成的 `.config` 是：
```text
CONFIG_APP_HELLO=y
CONFIG_APP_NAME="world"
CONFIG_APP_REPEAT=1
# CONFIG_APP_VERBOSE is not set
```
`autoconf.h` 是：
```c
#define CONFIG_APP_HELLO 1
#define CONFIG_APP_NAME "world"
#define CONFIG_APP_REPEAT 1
```
## 改几个开关
直接改`.config`，把`APP_REPEAT`改成3，并把`APP_VERBOSE`打开：
```bash
sed -i 's/^CONFIG_APP_REPEAT=1/CONFIG_APP_REPEAT=3/' .config
sed -i 's/^# CONFIG_APP_VERBOSE is not set/CONFIG_APP_VERBOSE=y/' .config
olddefconfig Kconfig
make
./app
```
`olddefconfig`会重新求解依赖，补上新符号的默认值；`make`再让 `genconfig`生成新的`autoconf.h`。输出会变成：
```text
Hello, world!
  iteration 1/3
Hello, world!
  iteration 2/3
Hello, world!
  iteration 3/3
```
如果关掉`APP_HELLO`，同样直接改`.config` 并重新求解：
```bash
sed -i 's/^CONFIG_APP_HELLO=y/# CONFIG_APP_HELLO is not set/' .config
olddefconfig Kconfig
make
./app
```
输出会变成：
```text
hello is disabled
```
这个项目只有三个源文件，但已经完整走过了“Kconfig 描述 → 配置输入 → 求解 → `.config` → 导出 `autoconf.h` → C 编译器消费”的链路。Kconfiglib 只是前端和导出工具，真正的构建仍然由Makefile和`cc`完成。
# Kconfig in Linux Kernel
Linux是Kconfig最典型的规模化用法。它的组织方式可以分成三层看：顶层 Kconfig、子目录Kconfig、配置种子。
## 顶层Kconfig只负责source
Linux顶层`Kconfig`很短，主要工作是`source`各个子系统的入口：
```text
mainmenu "Linux/$(ARCH) $(KERNELVERSION) Kernel Configuration"

source "init/Kconfig"
source "mm/Kconfig"
source "net/Kconfig"
source "drivers/Kconfig"
source "fs/Kconfig"
source "security/Kconfig"
source "crypto/Kconfig"
source "lib/Kconfig"
```
`source`是解析时展开的，不是编译时条件。顶层把子系统拼进来，子系统继续 `source`下一层，最终形成一棵完整的配置树。
架构相关的那一支藏在`init/Kconfig`里：
```text
init/Kconfig
  -> source "arch/Kconfig"
       -> source "arch/$(SRCARCH)/Kconfig"    # 例如 arch/arm/Kconfig
```
所以`arch/arm/Kconfig`并不是顶层直接`source`的，而是经过`init/Kconfig` → `arch/Kconfig`两级转进来的。

## 子目录：Kconfig和Makefile是两张表
每个子目录通常会同时维护`Kconfig`和`Makefile`，但两者没有自动生成关系。`Kconfig`定义符号，`Makefile`用同一个`CONFIG_`变量决定编不编、怎么编。
以8250串口为例，`drivers/tty/serial/8250/Kconfig`定义：
```text
config SERIAL_8250_OMAP
    tristate "Support for OMAP internal UART (8250 based driver)"
    depends on SERIAL_8250
    depends on ARCH_OMAP2PLUS || ARCH_K3 || COMPILE_TEST
    help
      If you have a machine based on an Texas Instruments OMAP CPU you
      can enable its onboard serial ports by enabling this option.
```
同目录的`Makefile`消费这个符号：
```makefile
obj-$(CONFIG_SERIAL_8250_OMAP) += 8250_omap.o
```
`CONFIG_SERIAL_8250_OMAP`的取值直接决定结果：
- `y`：展开成`obj-y += 8250_omap.o`，内置进内核。
- `m`：展开成`obj-m += 8250_omap.o`，编译成模块。
- `n`：`obj-`为空，目标文件不参与构建。

父目录再通过`obj-y`往下走，例如`drivers/tty/serial/Makefile`里的：
```makefile
obj-y += 8250/
```
这里没有代码生成器把`Kconfig`翻译成`Makefile`。**同目录约定、`CONFIG_`前缀和 Kbuild 的`obj-$(CONFIG_...)`语法，就是 Kconfig 与 Makefile之间的接口。**
顶层 `Makefile` 最终会包含：
```makefile
include $(objtree)/include/config/auto.conf
```
于是`auto.conf`里的`CONFIG_*`变量进入Make，子目录的`obj-$(CONFIG_...)`才开始生效。
## 配置种子不一定是板级defconfig
Linux不会把每个板子的完整`.config`都提交到仓库，而是在`arch/<arch>/configs/`下放精简的`*_defconfig`。例如：
```text
arch/arm/configs/omap2plus_defconfig
```
使用方式是：
```bash
make ARCH=arm omap2plus_defconfig
```
它会从这份种子生成完整的`.config`，缺省项由Kconfig的默认值和依赖关系补齐。之后可以：
```bash
make ARCH=arm menuconfig      # 交互修改
make ARCH=arm olddefconfig    # 新符号走默认值，不逐项询问
make ARCH=arm savedefconfig   # 把当前配置导出成精简 defconfig
```
`make savedefconfig`生成的是顶层`defconfig`文件，不是`.config`；确认内容后，再把它复制回`arch/arm/configs/`作为配置种子。这样仓库里维护的是“人看得懂的最小选择”，而不是几百上千行的完整快照。
需要补充的是：**defconfig不一定是board defconfig。** 它可以是架构级、SoC/平台级、厂商产品级或特定用途的配置；粒度取决于项目怎么维护。`KCONFIG_ALLCONFIG`可以指定配置片段，`olddefconfig`、`listnewconfig`、`diffconfig`则用于升级和检查新增、改名的符号。
# 结尾
Kconfig可以脱离Linux使用：一个几十行的C项目也能接上同一套流程，Linux只是把它组织到了更大的规模。核心始终是“定义 → 选择 →`.config`→ 消费”这三步，工具和文件名可以换，分工不变。
