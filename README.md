# STM32F407 GCC Build Framework

ARM GCC 构建框架，一套 Makefile 复用所有 STM32F407 标准外设库工程。支持 Keil MDK 工程零修改迁移。

> **示例项目**：[STM32F407_GCC_EXAMPLE](https://github.com/ChenYouYuan0413/STM32F407_GCC_EXAMPLE) — 基于本框架的完整示例工程，包含 LED 闪烁、多类型变量测试、LinkScope 高速监控配置。

## 目录结构

```
stm32f407-gcc-framework/
├── CORE/                       # CMSIS 头文件 + GCC 启动文件
│   ├── core_cm4.h
│   ├── core_cmFunc.h
│   ├── core_cmInstr.h
│   ├── core_cmSimd.h
│   └── startup_stm32f407xx_gcc.s
├── FWLIB/                      # STM32F4 标准外设库 V1.8.0
│   ├── inc/                    # 头文件
│   └── src/                    # 源文件（自动排除不适配 F407 的）
├── Makefile.common             # ⭐ 核心构建逻辑
├── STM32F407VGTX_FLASH.ld      # 链接脚本（1024KB Flash, 128KB SRAM）
├── STM32F407.svd               # CMSIS-SVD 外设描述（Cortex-Debug 用）
├── openocd.cfg                 # OpenOCD DAPLink 配置
├── syscalls.c                  # freestanding 运行时桩（_sbrk 等）
└── .vscode/                    # VSCode 模板（tasks.json, settings.json）
```

## 环境

### macOS

| 工具 | 安装 |
|------|------|
| arm-none-eabi-gcc | `brew install arm-none-eabi-gcc` |
| arm-none-eabi-gdb | 随 GCC |
| OpenOCD | `brew install openocd` |
| make | macOS 自带 |

### Windows

| 工具 | 安装 |
|------|------|
| arm-none-eabi-gcc | [ARM GNU Toolchain](https://developer.arm.com/downloads/-/gnu-rm) 下载安装包 |
| GNU Make | 安装 [MSYS2](https://www.msys2.org/) 或 [MinGW-w64](https://www.mingw-w64.org/)，`pacman -S make` |
| OpenOCD | 从 [xpack-openocd](https://github.com/xpack-dev-tools/openocd-xpack/releases) 下载 Windows 包 |

**环境变量**（安装后需将以下路径加入系统 PATH）：

```
C:\Program Files (x86)\Arm GNU Toolchain\arm-none-eabi\bin
C:\msys64\usr\bin
```

验证安装：

```cmd
arm-none-eabi-gcc --version
make --version
openocd --version
```

**路径注意事项**：
- Makefile 中所有路径使用正斜杠 `/`（Qt/MinGW 兼容，Make for Windows 也接受）
- `FRAMEWORK_DIR` 自动推导，如果框架在另一盘符下需手动指定绝对路径
- 子项目 Makefile 引用框架使用相对路径：`include ../stm32f407-gcc-framework/Makefile.common`

**VSCode 集成**：
- Windows 下 Cortex-Debug 扩展的 `gdbPath` 需指定完整路径：
  ```json
  "gdbPath": "C:/Program Files (x86)/Arm GNU Toolchain/arm-none-eabi/bin/arm-none-eabi-gdb.exe"
  ```
- OpenOCD 路径同理：
  ```json
  "cortex-debug.openocdPath": "C:/openocd/bin/openocd.exe"
  ```

**make 替代**：如果未装 MSYS2，可用 Windows 版 `make.exe`（从 [gnuwin32](https://gnuwin32.sourceforge.net/packages/make.htm) 下载），但推荐 MSYS2 环境兼容性更好。

### Linux

| 工具 | 安装 |
|------|------|
| arm-none-eabi-gcc | `sudo apt install gcc-arm-none-eabi` 或从 ARM 官网下载 |
| OpenOCD | `sudo apt install openocd` |
| make | 系统自带 |

Linux 下框架路径推导和 macOS 一致，无需额外配置。

## 快速开始：接入新工程

> 完整示例参考 [STM32F407_GCC_EXAMPLE](https://github.com/ChenYouYuan0413/STM32F407_GCC_EXAMPLE)

一个 Keil 标准外设库工程的典型结构：

```
MyProject/
├── USER/Template/src/    # 应用代码（main.c, stm32f4xx_it.c, ...）
├── Makefile              # 3 行
├── openocd_dap.cfg       # 可选，本地 OpenOCD 配置
└── .vscode/              # 可选，launch.json
```

### Makefile 写法

```makefile
PROJECT = MyProject
USER    = ./USER/Template/src
include ../stm32f407-gcc-framework/Makefile.common
```

如果晶振不是 8MHz：

```makefile
HSE_VALUE = 25000000
include ../stm32f407-gcc-framework/Makefile.common
```

## 构建

```bash
# 调试版（-O0 -g3，默认，不优化以便观察所有变量）
make BUILD=debug all

# 发布版（-Os -g0）
make BUILD=release all

# 清理
make clean

# 烧录（通过 OpenOCD + DAPLink）
make flash

# 仅启动 OpenOCD 调试服务器
make debug-server

# 查看当前构建参数
make info
```

输出在 `build/debug/` 或 `build/release/` 下。

## 框架自动做的事情

### 源码发现

- **USER 代码**：自动扫描 `$(USER)/*.c`
- **FWLIB 库**：自动包含所有 STM32F4 标准外设库源码
- **启动文件**：`CORE/startup_stm32f407xx_gcc.s`
- **运行时桩**：`syscalls.c`

### 排除不适配 F407 的源文件

以下 FWLIB 文件仅适用于其他 STM32F4 变体（F42x/F429/F446 等），在 F407 上无法编译，框架自动排除：

`stm32f4xx_fmc.c`, `stm32f4xx_dma2d.c`, `stm32f4xx_ltdc.c`, `stm32f4xx_sai.c`, `stm32f4xx_dsi.c`, `stm32f4xx_spdifrx.c`, `stm32f4xx_qspi.c`, `stm32f4xx_lptim.c`, `stm32f4xx_cec.c`, `stm32f4xx_dfsdm.c`, `stm32f4xx_fmpi2c.c`, `stm32f4xx_flash_ramfunc.c`

### 编译选项

```makefile
MCU  = -mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard
DEFS = -DSTM32F40_41xxx -DUSE_STDPERIPH_DRIVER -DHSE_VALUE=$(HSE_VALUE)U
```

链接器使用 `-nostdlib` + `-lgcc`（freestanding，不依赖 newlib），`--gc-sections` 自动剔除未调用代码。

### Include 路径

```
framework/CORE
framework/FWLIB/inc
$(USER)
```

## 自定义

### 修改 HSE 晶振

在子项目 Makefile 中设置：

```makefile
HSE_VALUE = 25000000   # 25MHz
include ../stm32f407-gcc-framework/Makefile.common
```

### 修改芯片型号

编辑 `Makefile.common` 中的 `DEFS`，将 `STM32F40_41xxx` 改为对应型号（`STM32F427_437xx` 等），同时调整 `FWLIB_EXCLUDE` 排除列表。

### 添加自定义 Include / 源文件

在子项目 Makefile 中，`include` 之前添加：

```makefile
INC_EXTRA = -I./my_lib/inc
C_SRC_EXTRA = ./my_lib/src/foo.c
include ../stm32f407-gcc-framework/Makefile.common
```

（Note: 当前 Makefile.common 不直接支持 `INC_EXTRA`/`C_SRC_EXTRA`，需修改框架。临时方案是直接在 `USER/` 目录下组织代码。）

### 修改 Flash/RAM 大小

编辑 `STM32F407VGTX_FLASH.ld`：

```
FLASH (rx) : ORIGIN = 0x08000000, LENGTH = 1024K   # STM32F407VG = 1024K
RAM   (rw) : ORIGIN = 0x20000000, LENGTH = 128K    # STM32F407VG = 128K
```

如果芯片是 STM32F407VE（512KB Flash），改为 `LENGTH = 512K`。

## 链接脚本符号

| 符号 | 说明 |
|------|------|
| `_estack` | 栈顶（0x20020000，128K SRAM 末尾） |
| `_sidata` | Flash 中 `.data` 初始值起始 |
| `_sdata` / `_edata` | RAM 中 `.data` 区起止 |
| `_sbss` / `_ebss` | RAM 中 `.bss` 区起止 |

启动代码在 `Reset_Handler` 中完成 `.data` 复制和 `.bss` 清零后跳转 `main()`。

## 与 Keil MDK 工程的区别

| 项目 | Keil MDK | 本框架 |
|------|---------|--------|
| 启动文件 | `startup_stm32f40xx.s`（ARM 语法） | `startup_stm32f407xx_gcc.s`（GNU AS 语法） |
| 链接脚本 | `.sct` 散列文件 | `STM32F407VGTX_FLASH.ld` |
| C 库 | Microlib | 无（freestanding + libgcc） |
| 浮点 ABI | SoftFP | Hard（`-mfloat-abi=hard`） |
| 优化 | `-O2` / `-O0` | `-O0`（debug）/ `-Os`（release） |
| 源码管理 | 手动添加文件 | 自动 `$(wildcard)` 扫描 |

## 启动流程

```
Reset → Reset_Handler
  → 设栈指针 SP = _estack
  → 复制 .data（Flash → SRAM）
  → 清零 .bss
  → SystemInit()（时钟配置 PLL 168MHz）
  → main()
```

## 常见问题

### 编译提示 stdint.h 找不到

略过。—— `-ffreestanding` 模式下编译器自带 freestanding 头文件，实际编译不会失败。

### 链接失败，提示 undefined reference to `_sbrk` 等

`syscalls.c` 已提供最小实现。如果仍有缺失符号，检查 Makefile.common 中 `C_SRC` 是否包含了 `$(FRAMEWORK_DIR)/syscalls.c`。

### 变量被优化掉

Debug 构建使用 `-O0`，不会优化。如果 `--gc-sections` 删除了未使用变量，在代码中引用即可（如加一行 `var++`）。
