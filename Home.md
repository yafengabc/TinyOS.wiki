# TinyOS

> 一个用 C 和汇编写的、可以完整读一遍的 32 位抢占式操作系统。一个内核、一套用户态，
> 跑在 Cortex-M0+/M33、Hazard3、RV32、i386 上。**设计优先级是资源 > 性能 > 功能。**

> 仓库的 `README.md` 与 `README.zh-CN.md` 目前内容一致（都是中文），英文版尚未提供。

TinyOS 不是 Linux 克隆。它把调度器、无 MMU 的用户态隔离、littlefs、shell、驱动和
Go 写的构建/测试工具放进一个仓库里，目标是小到能从头读到尾。

## 核心优势（每一条都配着代价）

| 能力 | 技术结果 | 代价 |
|---|---|---|
| **TCB 静态化** | `threads[]`/`procs[]` 是 `.bss` 定长数组，窗口在静态位图上按 4 KiB 切块——运行期零堆分配，无 TCB 碎片 | 容量是编译期上界，用满时 `exec` 明确失败 |
| **单一内核栈** | 每核一条，任务状态就是 `thread_t.saved`。省掉每任务内核栈（8 任务 × 4 KiB = 32 KiB，RP2040 的 12%） | 溢出是**全系统级**故障，不是单任务；所以哨兵 `"STAK"` 在 tick 里查 |
| **流式加载直写窗口** | `exec` 读 28 B 信封 → 流式解压**直写 `win_base`**，全程不碰内核堆。C3 堆 56 → 15 KiB，任务区 240 → **320 KiB** | 镜像格式唯一（ELF32 PIE + LZ4TOS），无兼容分支 |
| **编译期彻底裁剪** | 未启用的模块**连同静态缓冲一起**消失：`TOS_DISPLAY` 省 608 B RAM + 1,220 B flash、`panel` 省 960 B + 1,544 B、ktask 池省 1,024 B | 裁剪是编译期的，临时打开要重新构建 |
| **内核 `-Os`/`-Oz` 按目标实测选** | M33 上 `-O2` 让 pipe 快 54% 但 text +39%；**RV32 上 `-O2` 零收益且 pipe 反而慢 15.8%** → 不采用 | M33 放弃 54% pipe 吞吐换 30% flash |
| **轻量 SMP** | `*-smp` 是独立目标：每核 run queue、IPI 唤醒、flash-park 握手。`smpbench` 实测 RP2040 2.04×、M33 1.96×、Hazard3 2.00× | 跨核共享资源必须显式加锁；单核镜像不为 SMP 付一个字节 |
| **无厂商 SDK** | 18 个目标全部由同一个 `clang` + `ld.lld` 构建；boot2、ROM 表、TinyUSB 兼容层都 vendored | 要自己维护板级启动与驱动 |
| **板上脚本编译** | `csc` → RIR2 → `rvm` 解释 / `rcc` 原生，三件套可以住在板子上，改一行不用宿主编译器也不用重烧 | `csc` 要约 88 KiB 数据窗 + 16 KiB 栈，一次只能跑一个 |

### 隔离：没有 MMU 也有真实边界

| 端口 | 机制 | 粒度 |
|---|---|---|
| ESP32-C3（RV32IMC） | **PMP TOR**，5 条 + 1 条 trap 向量 | 4 KiB |
| RP2350 Hazard3 | **PMP NAPOT**（基址须按区域尺寸对齐） | 4 KiB |
| RP2350 Cortex-M33 | **PMSAv8 MPU** | 4 KiB |
| RP2040 Cortex-M0+ | 软件栈哨兵（无 MPU） | 4 KiB |
| x86 | 特权级，无分页 | 64 KiB |

> [!WARNING]
> **M0+ 与 x86 没有真正的内存隔离**——M0+ 只有栈哨兵，x86 只有特权级，恶意程序能读写
> 内核内存。TinyOS 的隔离防的是"程序写坏自己"，**不是"程序攻击内核"**。这是刻意的取舍，
> 不要当安全边界依赖。

## 实测资源占用

单位：字节。`.text`/`.rodata` 在 XIP flash，**不占 SRAM**。数据来源见
[体积与内存](Resource-Usage)（2026-12-05 实测）。

| 目标 | CPU | 核 | `.text` | `.bss` | SRAM 合计 | 任务区 | 数据窗可用 | 4 KiB grain |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| `esp32c3-generic` | RV32IMC | 1 | 59,704 | 47,344 | **48,816** | **320 KiB** | 300 KiB | 75 |
| `rpi-pico` | Cortex-M0+ | 1 | 128,272 | 49,408 | **51,464** | **192 KiB** | 172 KiB | 43 |
| `rpi-pico2-smp` | Cortex-M33 | 2 | 97,196 | 116,752 | **118,500** | **384 KiB** | 364 KiB | 91 |
| `atk-dnr2350am-rv32-smp` | Hazard3 | 2 | 106,424 | 93,664 | **98,544** | **400 KiB** | 380 KiB | 95 |

任务区 = `[__app_base, PLAT_APP_MAX)`。**数据窗可用** = 任务区 − 栈区（16 KiB 初始）
− 4 KiB 空洞：栈从用户区顶部的**栈区**按线程分配，不再放进窗口，所以窗口只装镜像 + 堆。
详见 [架构](Architecture) 与 [设计取舍](Design-Tradeoffs)。

C3 板侧 `free`：`kernel 48816 / tasks 327680 / heap 15360 (peak 784) / unused 2144`；
`/proc/stack` **1.7 KiB of 8 KiB**。

## 支持硬件

| 目标 | CPU | 板子 | RAM | Flash | 状态 |
|---|---|---|---|---|---|
| `rpi-pico`, `rpi-pico-smp` | 2× Cortex-M0+ | Raspberry Pi Pico | 264 KiB | 2 MiB | 真机 |
| `rpi-pico2`, `rpi-pico2-smp` | 2× Cortex-M33 | Raspberry Pi Pico 2 | 520 KiB | 8 MiB | 真机，**RP2350 门槛** |
| `rpi-pico2-rv32`, `-rv32-smp` | 2× Hazard3 | Pico 2，另一套 ISA | 520 KiB | 8 MiB | 真机，**RP2350 门槛** |
| `atk-dnr2350am`, `-smp` | 2× Cortex-M33 | ATK-DNRP2350AM | 520 KiB | 4 MiB | 参考板 |
| `atk-dnr2350am-rv32`, `-rv32-smp` | 2× Hazard3 | ATK，另一套 ISA | 520 KiB | 4 MiB | 参考板 |
| `esp32c3-generic` | RV32IMC | ESP32-C3 devkit | 400 KiB | 4 MiB | 真机 |
| `rv32`, `rv32smp`, `rv32nc` | RV32IMC(+A) | QEMU virt | 256 KiB heap | — | CI smoke + soak |
| `arm` | Cortex-M3 | QEMU mps2-an385 | — | — | CI smoke |
| `x86` | i386 | PC / QEMU | — | 磁盘镜像 | 仅本地 |

完整目标名、烧写方式和限制见 [板卡总表](Boards)。

## 我想……

| 我想 | 从这里开始 |
|---|---|
| **只想看看**（不要板子、不要 Go） | [快速开始](Getting-Started) |
| **构建 / 烧写到板子** | [构建与烧写](Build-and-Flash) |
| **写用户程序或脚本** | [写程序](Writing-Programs) · [Shell 与脚本](Shell-and-Scripts) · [C Script](C-Script) |
| **在桌面上编辑板上的 C** | [tosstudio](Tosstudio) |
| **了解内核和内存保护** | [架构](Architecture) · [设计取舍](Design-Tradeoffs) · [体积与内存](Resource-Usage) |
| **移植一块新板子** | [移植新板](Porting-a-Board) · [`docs/PLATFORM-CONTRACT.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-CONTRACT.md) |
| **跑回归 / 看验收** | [测试与验收](Testing-and-Acceptance) · [贡献指南](Contributing) |
| **参与贡献** | [贡献指南](Contributing) · [`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md) · [Issues](https://github.com/yafengabc/TinyOS/issues) |
| **做选型（要不要用 TinyOS）** | [设计取舍](Design-Tradeoffs) · [FAQ](FAQ) · [`docs/NUTTX-COMPARE.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/NUTTX-COMPARE.md) |
| **找某一份仓库文档** | [文档地图](Docs-Map) |

## 已知限制

> [!WARNING]
> **x86 不分页**：只有特权级隔离，没有每任务内存保护。
>
> **RP2040（M0+）无 MPU**：只有软件栈哨兵，防栈溢出，不防任意写。
>
> **flash 擦除期间中断屏蔽 ~20 ms**：115200 baud 下约丢 100 字节**串口粘贴输入**。
> 文件协议是 stop-and-wait（`rx` 先写后 ACK），所以**不丢文件数据**。不要用"让出式擦除"
> 去修——那会打破 `fs_lock` 的"持锁期间不阻塞"不变式。
>
> **C3 上 `deep 6` 必死**：默认栈 4 KiB、窗口只留一步增长。断言用的是 `deep 3`。
>
> **RP2350 的 8 KiB 内核栈镜像 `accept33` 仍是 `NOT RUN`**：读数来自 16 KiB 镜像，
> 按 `AGENTS.md` 不算闭环。改 `kstack` 前必须先在目标板读 `/proc/stack`。
>
> **没有 MMU**："保护"指每任务一个数据窗 + 独立栈窗，不是虚拟内存。不能 `mmap`、不能 fork COW。
>
> **没有硬实时**：三级优先级 + 1 ms 时间片，优先级反转无继承机制。

完整清单：[设计取舍](Design-Tradeoffs) 的"性能让步"与"先不做"两节、
[`docs/OPEN-ITEMS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/OPEN-ITEMS.md)。

## 项目状态

[![Build flashable images](https://github.com/yafengabc/TinyOS/actions/workflows/images.yml/badge.svg)](https://github.com/yafengabc/TinyOS/actions/workflows/images.yml)
[![Latest release](https://img.shields.io/github/v/release/yafengabc/TinyOS)](https://github.com/yafengabc/TinyOS/releases)

- 每次 push 构建 11 个可烧录镜像，并跑 QEMU smoke + soak（`rv32` UP 只在本地跑）。
- Pico 2（ARM 与 RV32 SMP）是当前 RP2350 硬件门槛；C3 由实现侧测试；RP2040 已回到 T3 矩阵。
- 每个镜像都带构建配置（release 里的 `tinyos-<target>.build-config.txt` 或本地
  `build/build-config.txt`），写明 heap / max_procs / kstack / opt / features 及每个值的来源层。
- 硬件结果逐次记录在 [`docs/acceptance/`](https://github.com/yafengabc/TinyOS/tree/main/docs/acceptance)（357 张卡）。

## 许可证

TinyOS 采用 **Apache License 2.0**，见 [`LICENSE`](https://github.com/yafengabc/TinyOS/blob/main/LICENSE)、
[`NOTICE`](https://github.com/yafengabc/TinyOS/blob/main/NOTICE)、
[`THIRD_PARTY_NOTICES.md`](https://github.com/yafengabc/TinyOS/blob/main/THIRD_PARTY_NOTICES.md)
与 `LICENSES/`。

## 这个 wiki 怎么读

- 每页顶部的「适用 / 最近验证」是**该页自己的时点**，不是全站版本号。数字以
  [体积与内存](Resource-Usage) 与仓库 `docs/` 为准；**文档与源码冲突时以源码为准**。
- 仓库 `docs/` 是事实来源，wiki 是导航与摘要。要改数字请改 `docs/` 再同步这里，
  不要只改 wiki。
- 术语统一见 [术语表](Glossary)。

---
事实来源：[`README.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/README.zh-CN.md) ·
[`docs/DESIGN-TRADEOFFS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/DESIGN-TRADEOFFS.md) ·
[`docs/RESOURCE-BUDGET.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-BUDGET.md) ·
[`docs/README.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/README.md)
相关：[文档地图](Docs-Map) · [快速开始](Getting-Started) · [板卡总表](Boards)
