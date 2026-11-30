# TinyOS

> 一个用 C 和汇编写的、可以完整读一遍的 32 位抢占式操作系统。一个内核、一套用户态，跑在 Cortex-M0+/M33、Hazard3、RV32、i386 上。

> 英文版待中文定稿后统一翻译。

TinyOS 不是 Linux 克隆。它把调度器、无 MMU 的用户态隔离、littlefs、shell、驱动和 Go 写的构建/测试工具放进一个仓库里，目标是小到能从头读到尾。

- **用户态隔离**：x86 ring 3、RISC-V U-mode、ARM Thread/PSP；每个任务一个窗口，崩溃只影响自己。
- **一套代码，多个目标**：18 个构建目标，其中 11 个是可烧录镜像（Pico、Pico 2 的 ARM/RV32、ATK、ESP32-C3）。
- **没有厂商 SDK**：`clang` + `ld.lld` 即可；boot2、ROM 表、TinyUSB 兼容层都在树里。新板子是一个目录，不是一套 SDK。
- **文件系统能保留下来**：flash、ATA、内嵌 RAM 上的 littlefs；C3 支持一个文件烧完内核 + 文件系统。
- **板上脚本编译**：C 语法的 C Script 用 `csc` 编译成 RIR2，`rvm` 直接解释，`rcc` 生成原生码——三件套可以住在板子上，改一行脚本不用宿主编译器、也不用重烧镜像。

## 先看看

不需要板子、Go 或 QEMU：下载 release 的 C3 合体镜像，用 RV32EMU 直接启动：

```sh
rv32emu -flashimg tinyos-esp32c3-generic-full.bin
```

`rv32emu` 用预编译版；没有就按 [快速开始](Getting-Started) 构建一次。

进 `tos>` 后可以试：

```text
ls
cat readme.txt
ps
free
df
echo hi > /f
cat /f | wc
deep 3
prot stack
```

## 桌面开发：tosstudio

在 Windows 上用 [tosstudio](Tosstudio) 连板子：打开 littlefs 里的 `.c`，`F5` 调板上的 `csc`，`F6` 用 `rvm` 解释，`F7` 用 `rcc` 生成原生码并运行；`Save`/`Get` 走 `xfer put/get`。下载见 [tosstudio Releases](https://github.com/yafengabc/tosstudio/releases)。

## 想改代码 / 编译镜像

需要 Go + clang/lld；QEMU 只用于开发和回归，不是使用前提。见 [快速开始](Getting-Started) 和 [构建与烧写](Build-and-Flash)。

## 选择板子

| 目标 | 板子 | CPU | RAM | Flash | 状态 |
|---|---|---|---|---:|---|
| `rpi-pico`, `rpi-pico-smp` | Raspberry Pi Pico | 2× Cortex-M0+ | 264 KiB | 2 MiB | 实机 |
| `rpi-pico2*` | Raspberry Pi Pico 2 | Cortex-M33 / Hazard3 | 520 KiB | 8 MiB | 实机，**RP2350 硬件门槛** |
| `atk-dnr2350am*` | ATK-DNRP2350AM | Cortex-M33 / Hazard3 | 520 KiB | 4 MiB | 参考板 |
| `esp32c3-generic` | ESP32-C3 devkit | RV32IMC | 400 KiB | 4 MiB | 实机，WiFi |
| `rv32*`, `arm`, `x86` | QEMU / PC | RV32 / M3 / i386 | — | — | CI / 本地 |

完整目标名、烧写方式和限制见 [板卡总表](Boards)。

## 我想……

- **只想看看** → [快速开始](Getting-Started)
- **构建 / 烧写到板子** → [构建与烧写](Build-and-Flash)
- **写用户程序或脚本** → [写程序](Writing-Programs)、[Shell 与脚本](Shell-and-Scripts)、[C Script](C-Script)
- **在桌面上编辑板上的 C** → [tosstudio](Tosstudio)
- **了解内核和内存保护** → [架构](Architecture)、[体积与内存](Resource-Usage)、[`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md)
- **移植一块新板子** → [移植新板](Porting-a-Board)、[`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md)
- **跑回归 / 看验收** → [测试与验收](Testing-and-Acceptance)、[`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md)
- **参与贡献** → [`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md)、[Issues](https://github.com/yafengabc/TinyOS/issues)

## 项目状态

[![Build flashable images](https://github.com/yafengabc/TinyOS/actions/workflows/images.yml/badge.svg)](https://github.com/yafengabc/TinyOS/actions/workflows/images.yml)
[![Latest release](https://img.shields.io/github/v/release/yafengabc/TinyOS)](https://github.com/yafengabc/TinyOS/releases)

- 每次 push 构建 11 个可烧录镜像，并跑 QEMU smoke + soak。
- Pico 2（ARM 与 RV32）是当前 RP2350 硬件门槛；C3 由实现侧测试；RP2040 不再是关闭 issue 的硬性条件。
- 每个镜像都带构建配置（release 里的 `tinyos-<target>.build-config.txt` 或本地 `build/build-config.txt`）。

---
事实来源：[`README.md`](https://github.com/yafengabc/TinyOS/blob/main/README.md) · [`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md)
相关：[快速开始](Getting-Started) · [板卡总表](Boards) · [构建与烧写](Build-and-Flash)
