# FAQ

[中文](FAQ)

## TinyOS 是 Linux 吗？

不是。它是一个独立的小型抢占式内核，提供自己的调度器、系统调用、文件系统、shell 和用户态；没有 POSIX 兼容层，也不试图运行 Linux 程序。

## 为什么没有 MMU 也能隔离？

每个任务一个窗口（镜像 + 堆 + 栈 + 栈下 guard），由 PMSAv8（M33）、PMP TOR（C3）、PMP NAPOT（Hazard3）或软件 canary（M0+）保护。越界访问只杀当前任务。代价是窗口必须连续，碎片和窗口大小是主要限制。

## 为什么用 littlefs？

掉电安全、块设备小、代码可读，适合 NOR flash 和 RAM disk。TinyOS 的块缓存、grow、只读模式都围绕它实现；镜像由和内核相同的 littlefs 生成，避免手写格式。

## 为什么不用厂商 SDK？

目标是“新板是一个目录，不是一套 SDK”。boot2、ROM 表、TinyUSB 兼容层都 vendored；构建只需要 clang + ld.lld。代价是要自己维护板级启动和驱动，但整棵树可读、可移植。

## 为什么有 18 个构建目标、11 个可烧录镜像？

18 个 target 包含 QEMU/PC（rv32、rv32smp、rv32nc、arm、x86）和各板的单核/SMP 变体；11 个是可烧录镜像（C3、Pico、Pico 2 四个、ATK 四个）。QEMU/PC 用于回归，不进 release。

## C3 为什么是 `0x4000` 和 `0x80000`？

C3 的 flash 通过 64 KiB MMU 页映射到 `0x42000000`；ROM 加载的 boot 段只占约 `0x1A00`，所以 XIP 代码从 `0x4000` 开始，留约 9.5 KiB 余量。文件系统固定在 `0x80000`，给内核/WiFi/BLE 留 512 KiB。两者都是 board.conf 的板级事实，不是通用常量。

## 为什么 Pico 2 是硬件门槛？

按当前验收政策，RP2350 的关闭条件是 Pico 2 的 ARM 和 RV32 SMP 镜像；ATK 是参考板，RP2040 不再是硬性门槛。C3 由实现侧测试。细节见 `AGENTS.md`。

## BLE 呢？

还没实现。`configs/esp32c3-wifi-ble.conf` 只是把 WiFi 内核压到约 361 KiB，并把 XIP 提前到 `0x4000`，给 BLE blob 留约 160 KiB；RAM 侧的窗口/堆还需要再规划。

## 能跑在 ESP32-P4 / nRF52 / micro:bit 上吗？

目前没有这些端口。移植路径是新增 `board/<name>/`，实现 `platform.c`、`layout.c`、启动/镜像和驱动；小 flash 板要先算 boot 区、内核、文件系统的账，RAM 通常比 flash 更紧。见 [移植新板](Porting-a-Board)。

## 能在板子上直接编译 C 吗？

不适合。C 编译器的**代码体积**可能不大，但**工作集**很大：源码/预处理缓冲、token/AST/IR、符号表、字符串池和代码缓冲区经常一起超过 1 MiB；简单实现也很容易到 1M+。C3 只有 400 KiB RAM，128K 板更不可能。TinyOS 的做法是把 `goc32` 放在 host 上编译成 LZ4TOS，目标只加载执行；`py` 是字节码 VM，C3 上也要 128 KiB 窗口，128K RAM 板仍然放不下。想在 128K 板上做“编译”只能考虑很小的字节码/子集语言，不是完整 C。

## 有比 py 更省资源的脚本语言吗？

有，但省不省取决于执行模型，不是 C 语法。按当前窗口大小粗算：

| 方案 | 目标窗口 | 128K RAM | 说明 |
|---|---:|---|---|
| `py`（Python 子集） | 128 KiB | 不行 | parser/VM/动态对象 |
| `sh`（已有） | ~32 KiB | `msh` + `sh` + 2 个小任务 | 变量/if/while/管道，简单脚本够用 |
| host 编译的 C-like 字节码 VM | ~16 KiB | `msh` + VM + 3 个小任务 | 最小；目标上没有 parser/编译器 |
| 板上 csc(128K) → `.csb` + cvm(32–64K) | cvm 32–64 KiB | `msh` + cvm + 2 个 16K 任务（csc 不在 128K 上跑） | 编译在板上，运行小；csc 需 C3/Pico |

**板上 `csc` 的可行形态**：csc 可以放宽到 **128K 窗口**（C3/Pico 的任务区够），用普通的 AST/符号表/代码生成，输出 `.csb` 文件；cvm 只做字节码 VM，**32K** 跑小脚本、**64K** 跑大数组/大字节码。128K RAM 的板子只跑 cvm：`msh + cvm + 2 个 16K 任务` 约 118K；csc 128K 不在 128K 板上跑。完整 C（宏、指针、struct、优化）仍然留在 host 的 `goc32`。

要点：

- 字节码、静态变量槽、固定栈/数组、无 GC、无动态对象，是省内存的关键；一个用 AST + 动态类型的“类 C 解释器”也可能和 `py` 一样重。
- host 编译（类似 `goc32`）可以把 lexer/parser/codegen 全部拿掉，目标只留 VM；脚本以字节码文件放进 littlefs，用 `tosput` 上传。
- 如果只需要简单脚本，`sh` 已经是 32K 级方案；需要数组/函数/表达式再考虑自定义 VM。
- 目前没有实现；这是一个设计方向，不是现有功能。

---

## 这是 POSIX 吗？能跑 Linux 程序吗？

不是，也不能。用户程序用 TinyOS 的 `lib.h`/系统调用 ABI 编译；ELF32 PIE 是 TinyOS 容器格式的输入，不是 Linux 用户态。

## 许可证是什么？

仓库根目录目前没有 `LICENSE` 文件（只有 `user/coremark/LICENSE.md` 这类第三方文件）。使用或再分发前请先开 issue 和作者确认，不要默认它是某个开源许可证。

## 怎么参与？

先读 [`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md) 和 [`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md)，从文档、 QEMU smoke、板卡页或 good first issue 开始；提交时带上 T0–T3 的证据。

---
相关：[快速开始](Getting-Started) · [测试与验收](Testing-and-Acceptance) · [移植新板](Porting-a-Board)
