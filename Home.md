# TinyOS

> 一个用 C 和汇编写的、可以完整读一遍的 32 位抢占式操作系统。一个内核、一套用户态，跑在 Cortex-M0+/M33、Hazard3、RV32、i386 上。

> 英文版待中文定稿后统一翻译。

TinyOS 不是 Linux 克隆。它把调度器、无 MMU 的用户态隔离、littlefs、shell、驱动和 Go 写的构建/测试工具放进一个仓库里，目标是小到能从头读到尾。

- **用户态隔离**：x86 ring 3、RISC-V U-mode、ARM Thread/PSP；每个任务一个窗口，崩溃只影响自己。
- **一套代码，多个目标**：18 个构建目标，其中 11 个是可烧录镜像（Pico、Pico 2 的 ARM/RV32、ATK、ESP32-C3）。
- **没有厂商 SDK**：`clang` + `ld.lld` 即可；boot2、ROM 表、TinyUSB 兼容层都在树里。新板子是一个目录，不是一套 SDK。
- **文件系统能活下来**：flash、ATA、内嵌 RAM 上的 littlefs；C3 支持一个文件烧完内核 + 文件系统。

## 最小路径

先跑 QEMU，不需要板子：

```sh
go run ./cmd/tos build -target rv32
go run ./cmd/tostest smoke -target rv32
```

想自己敲命令：

```sh
go run ./cmd/tos run -target rv32
```

起来的是 `msh`，可以试：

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
py demo.py
```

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

- **构建 / 烧写到板子** → [构建与烧写](Build-and-Flash)
- **写一个用户程序或脚本** → [`docs/GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md)、[`docs/SHELL-GUIDE.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/SHELL-GUIDE.md)
- **了解内核和内存保护** → [`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md)
- **移植一块新板子** → [`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md)、[`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md)
- **跑回归 / 看验收** → [`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md)、[`docs/acceptance/`](https://github.com/yafengabc/TinyOS/tree/main/docs/acceptance)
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
