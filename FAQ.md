# FAQ

> **适用**：TinyOS v0.8.x（2026-12-05）
> 面向选型与上手的高频问题。每条答案都指向可验证的来源（源码位置 / 实测 / 验收卡）。
> 仓库版：[`docs/FAQ.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/FAQ.md)。找不到答案先看
> [文档地图](Docs-Map) 的受众索引。

## 选型

### TinyOS 和 FreeRTOS / Zephyr / NuttX 怎么选？

TinyOS 不是 RTOS 的替代品，定位不同：

- **FreeRTOS**：只做调度 + 少量同步原语，最小，但你得自己拼文件系统、shell、加载器、驱动。
  TinyOS 把这些**做完了**，代价是最小 RAM 基线更高。
- **Zephyr**：功能全、驱动多、认证齐全，最小配置也比 TinyOS 大得多。TinyOS 面向"一个内核 +
  一套用户态工具"能塞进 264 KiB 的场景。
- **NuttX**：目标集与 TinyOS 高度重合（RP2040 / RP2350 / ESP32-C3），POSIX 兼容度远高于 TinyOS，
  体积也远大于 TinyOS。逐项对照见
  [`docs/NUTTX-COMPARE.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/NUTTX-COMPARE.md)。

**选 TinyOS 的判据**：你需要用户态隔离 + 文件系统 + shell + 板上编译，且 RAM/Flash 是硬约束，
并且能接受"不是 POSIX"。

### TinyOS 是 Linux 吗？能跑 Linux 程序吗？

不是，也不能。它是一个独立的小型抢占式内核，提供自己的调度器、系统调用、文件系统、shell 和
用户态；没有 POSIX 兼容层。用户程序用 TinyOS 的 `lib.h` / 系统调用 ABI 编译；ELF32 PIE 是
TinyOS 容器格式的输入，不是 Linux 用户态。

### 最小能跑在多大的芯片上？

已实测的最小目标是 **RP2040（264 KiB SRAM）**：内核 SRAM 51,464 B，任务区 192 KiB。
128 KiB RAM / 512 KiB flash 的可行性评估见
[`docs/SMALL-BOARD-128K.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/SMALL-BOARD-128K.md)
——结论是**单核能跑、SMP 不建议**，真正卡人的是 flash 布局而不是 RAM。

### 有没有硬实时保证？

**没有硬实时**。三级优先级（0 最高）+ 1 ms 时间片 + 1000 Hz tick，调度是
`PRIO_LEVELS × MAX_THREADS` 线性扫描。tick 本身占机器约 1.6%。

两个已知的实时性让步：

- **flash 擦除期间中断屏蔽 ~20 ms**。115200 baud 下这会丢约 100 字节的串口粘贴输入
  （不丢文件数据，文件协议是 stop-and-wait）。
- 优先级反转没有优先级继承机制。`TOS_KTHREADS` 的 mutex 是普通互斥锁。

需要硬实时请用专用 RTOS，或者把关键路径放在 tick 里跑。

### 安全边界有多强？

**防"程序写坏自己"，不防"程序攻击内核"**。

| 端口 | 机制 | 能防什么 |
|---|---|---|
| ESP32-C3 | PMP TOR | 窗口外访问 fault；代码段不可写 |
| RP2350 Hazard3 | PMP NAPOT | 同上 |
| RP2350 M33 | PMSAv8 MPU | 同上 |
| **RP2040 M0+** | **软件栈哨兵** | **只有栈溢出** |
| **x86** | **特权级，无分页** | **只有特权级** |

M0+ 和 x86 上恶意程序能读写内核内存——这是刻意的取舍。详见 [设计取舍](Design-Tradeoffs) §3。

### 为什么有 18 个构建目标、11 个可烧录镜像？

18 个 target（`targets/*.conf` 18 个文件）包含 QEMU/PC（`rv32`、`rv32smp`、`rv32nc`、`arm`、`x86`）
和各板的单核/SMP 变体；11 个是可烧录镜像（C3 1 个、Pico 2 个、Pico 2 四个、ATK 四个）。
QEMU/PC 用于回归，不进 release。`go run ./cmd/tos build all` 输出 `all 18 targets built`。

### 为什么 Pico 2 是硬件门槛？

按当前验收政策，RP2350 的关闭条件是 Pico 2 的 ARM 和 RV32 SMP 镜像；ATK 是参考板，
RP2040 不是硬性门槛但**已回到 T3 矩阵**（改 `arch/arm`、board、驱动、内核、控制台或共享头必须跑
`scripts/rp2040/accept.py`，且走板载 USB CDC）。C3 由实现侧测试。细节见 [贡献指南](Contributing)。

### 能跑在 ESP32-P4 / nRF52 / micro:bit 上吗？

目前没有这些端口。移植路径是新增 `board/<name>/`，实现 `platform.c`、`layout.c`、启动/镜像和驱动；
小 flash 板要先算 boot 区、内核、文件系统的账，RAM 通常比 flash 更紧。见 [移植新板](Porting-a-Board)。

## 资源

### 为什么 C3 的堆是 15 KiB 这种奇怪的数？

**不是按峰值定的，是按 `__app_base` 的 16 KiB 对齐边界定的。** 峰值实测 7.8 KiB
（3 条并发 pipe + 全 fd 表 + exec argv）。`heap = 16k` 时 `__kernel_end` 落在边界上方 688 B，
省下的 12 KiB 全部掉进对齐空隙，任务区一点不变。降到 15k 跨过边界，任务区 304 → **320 KiB**。

**不要按"峰值 2.2×"把它改回 16k。** 根治办法是把 `kernel.ld` 的 `ALIGN(__kernel_end, 0x4000)`
改成 4 KiB（`PLAT_APP_GRAIN` 就是 4 KiB，C3 走 TOR PMP 没有对齐要求），尚未做。

### 任务区 320 KiB 都能放数据窗吗？

**不能。** 栈区在用户区顶部：C3 / RP2040 / RP2350 的 `PLAT_STACK_AREA` 初始 16 KiB，按 16 KiB
步进增长、空闲缩回，位图上限 128 KiB；栈区与数据窗之间还有一个 4 KiB 空洞。数据窗上界 =
栈区当前下沿 − 4 KiB，所以 C3 的数据窗可用是 **300 KiB（75 个 4 KiB grain）**，不是 320 KiB / 80 个。
栈区不会缩到初始值以下，因此这个上界是固定的。详见 [体积与内存](Resource-Usage) §1.3。

### 内核栈 8 KiB 够吗？会不会溢出？

实测高水位：C3 **1.7 KiB**、QEMU arm 2.1、QEMU rv32 1.9（均含 1 KiB paint 余量）。
**内核栈是单一栈**（每核一条），溢出是全系统级故障——所以哨兵 `"STAK"` 在 tick 里查，踩到就 panic。

> [!WARNING]
> RP2350 的 8 KiB 镜像（`7baa51a`）**`accept33` 仍是 `NOT RUN`**，读数来自 16 KiB 镜像。
> 改 `kstack` 前**必须**先在目标板上读 `/proc/stack`。

### 能裁掉多少？

已实测可裁 **4,396 B RAM + ~4.3 KiB flash**（显示路径、console 镜像、ktask 池、remote mock、
pin 表、CPU 表、stage 缓冲）。裁剪是**编译期**的：没开的模块不占一个字节。清单与条件见
[体积与内存](Resource-Usage) §1.7。

`proc_lite = on` 能再省约 1.9 KiB，但会删掉 `/proc/mem`（`free` 不可用），对发布镜像不划算，未采用。

### `bounce[4096]` 看起来可以删？

**不能。** `dd 400K` + `csc` 后 `/proc/lfs` 的 `bounce` 是 0，但 `xfer` 64 KiB PUT/GET 之后是 **1**——
未对齐回退路径不是死的。计数器留着，下次先查清那条 I/O 来自哪里。

### FS 读缓存加大能不能提速？

**实测不能。** `FS_CACHE_SIZE` 512 → 4096：fsbench **175 vs 177 ms**（无收益），代价 +10.5 KiB
静态 RAM，任务区 slack 归零。**已否决并回退。** C3 上 FS 读 ≈104 µs/512 B 扇区，瓶颈是 SPI 传输不是缓存。

### 为什么用 littlefs？

掉电安全、块设备小、代码可读，适合 NOR flash 和 RAM disk。TinyOS 的块缓存、grow、只读模式都围绕它
实现；镜像由和内核相同的 littlefs 生成，避免手写格式。自研极简 FS 被否决的理由是掉电正确性验证
成本高于省下的 17.6 KiB。

### 为什么不用厂商 SDK？

目标是"新板是一个目录，不是一套 SDK"。boot2、ROM 表、TinyUSB 兼容层都 vendored；构建只需要
clang + ld.lld。代价是要自己维护板级启动和驱动，但整棵树可读、可移植。

### C3 为什么是 `0x4000` 和 `0x80000`？

C3 的 flash 通过 64 KiB MMU 页映射到 `0x42000000`；ROM 加载的 boot 段只占约 `0x1A00`，所以 XIP 代码
从 `0x4000` 开始，留约 9.5 KiB 余量。文件系统固定在 `0x80000`，给内核/WiFi/BLE 留 512 KiB。
两者都是 board.conf 的板级事实，不是通用常量。

## 使用

### 怎么把文件放到板子上（不想重刷整片 flash）？

```sh
toscc user/foo.c -target rp2350 -o build/foo.tos   # C → LZ4TOS
tosput COM14 build/foo.tos /bin/foo                # base64 + CRC32 over console
tos> foo
```

`tosput` 与板上 `xfer put` 说同一种行协议（raw 模式 + stop-and-wait + CRC32），**零内核改动**。
双向都有（`xfer get`）。协议细节见
[`docs/FILE-TRANSFER.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/FILE-TRANSFER.md)。

### 为什么 stop-and-wait 是必须的？

UART 没有流控。flash 擦除期间中断屏蔽 ~20 ms，115200 baud 下会丢字节。stop-and-wait
（`rx` 写完才 ACK）保证不丢数据。改成滑动窗口会丢。

### `msh` 和 `py` 还在吗？

- `msh` 源码**已冻结**（`user/msh/msh.c` 顶部写明，2026-11-28）：`sh` 是现行 shell，
  `kernel/main.c` 启动 `/bin/sh`，默认镜像不打包 `msh`。
- `py` **不在默认镜像里**。`build/user/bin` 有 83 个程序，默认镜像的 `/bin` 装 42 个。

### 板上能编译 C 吗？

能。`csc`（→ RIR2）→ `rvm`（解释）或 `rcc`（原生 RV32 / Thumb-2）。三段式见
[`docs/TOOLCHAIN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TOOLCHAIN.md)。rir 镜像默认带这三个。

宿主机侧还有 `toscc`（`goc32/` 树，Go 模块名仍是 `goc32`）：单文件 C → LZ4TOS，自带汇编器与链接器，
无 clang / libLLVM / cgo。**clang 产出的代码更小，所以发布镜像仍用 clang**；`toscc` 是十秒迭代循环。

### 报错 `NAK 0 r1` 是什么？

主机新协议 × 板子旧 `rx`。`--keep-fs` 只写内核，板上 `bin/*` 保持旧版。**改了 `user/` 任何东西必须
整片烧**（`flash.py --full`）。

### BLE 呢？

还没实现。`configs/esp32c3-wifi-ble.conf` 只是把 WiFi 内核用 `-Oz` 压小，并把 XIP 提前到 `0x4000`，
给 BLE blob 留约 160 KiB；RAM 侧的窗口/堆还需要再规划。

## 开发

### 改了内核代码，只跑 QEMU 够吗？

**不够。** 离线全绿不作数，必须真机 A/B 整片烧。但**不要用"代码地址搬了"预判结果**——console 输出锁
那次三种镜像全 FAIL，而 `process.c` 改动 +728 B 却全 PASS。地址搬动不是充分条件，热路径时序才是。

### `priotest` 偶发 FAIL 是回归吗？

**不是。** `priotest` 1 hog 判据本身约 20% 偶发 FAIL（同镜像 A/B 各 20 次：16 / 17 PASS）。
**判断回归必须连跑 ≥3 次、样本 ≥10。**

### 为什么必须用 `-count=1`？

避免 Go 测试缓存的假绿。见 [`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md)。

### `-target` 默认是什么？

**x86。** `go run ./cmd/tos build` 不带 `-target` 只产 `tinyos.img`，不重建 `build/esp32c3.bin`。
测 C3 必须 `-target esp32c3-generic`（或 `flash.py --build`）。烧陈旧镜像会静默假失败
（无 `[clk]` 行、TIMG 分频跑飞）。

### SMP 镜像怎么确认真的跑在两个核上？

启动横幅会打 `smp: 2 CPU(s)`。**烧错单核镜像只会看到 `smp: 1 CPU(s)`，看起来像"双核没起来"。**
`*-smp` 是独立目标，不是单核镜像的开关。

### `build/user/bin` 是共享目录吗？

**是。** 最后一次构建是哪个目标就是哪个架构的程序（`py` 在 C3/RV32 是 31,014 B、x86 是 29,968 B）。
要特定口径先显式重建。另外 `build/user/bin/*` 已裁掉段头表，**不能** `readelf` / `objdump -d`
（内核 ELF 不受影响）。

### 内核用什么优化等级？

三层：`TOS_OPT` 环境变量 > config 的 `[build] opt` > target 的 `opt` > 内置默认 `-O2`。
当前：RP2350 八个镜像 `-Os`（`user_opt = -O2`）、C3 `-Oz`、其余 `-O2`。`-Oz` 的 RV32 代码在
QEMU TCG 上慢约 100 倍，所以 QEMU 目标保持 `-O2`。

### 许可证是什么？

**Apache License 2.0**。仓库根目录有 [`LICENSE`](https://github.com/yafengabc/TinyOS/blob/main/LICENSE)、
[`NOTICE`](https://github.com/yafengabc/TinyOS/blob/main/NOTICE)、
[`THIRD_PARTY_NOTICES.md`](https://github.com/yafengabc/TinyOS/blob/main/THIRD_PARTY_NOTICES.md)
与 `LICENSES/`（Apache-2.0 / BSD-3-Clause / MIT）。

### 怎么参与？

先读 [贡献指南](Contributing)、[`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md)
和 [`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md)，从文档、QEMU smoke、
板卡页或 good first issue 开始；提交时带上 T0–T3 的证据。

## 术语对照

| 统一用词 | 含义 | 不要写成 |
|---|---|---|
| **数据窗**（任务窗口） | 一个进程的 `[win_base, win_base + win_size)`，装镜像 + 堆 | 地址空间、内存区、arena |
| **栈区** | 用户区顶部的按需伸缩栈池（`PLAT_STACK_AREA`），每线程一个栈窗 | 栈池、stack arena |
| **栈窗** | 一个线程的栈块（4/8/16 KiB，2 的幂），`ps` 的 `stk`/`sz` 列 | 栈大小 |
| **grain** | 数据窗分配粒度（`PLAT_APP_GRAIN`，C3/RP 4 KiB，QEMU/x86 64 KiB） | 页大小、块大小 |
| **内核栈** `kstack` | 每核一条的内核态栈 | 系统栈 |
| **堆竞技场** | `heap.c` 的静态 `.bss` arena | 堆池 |

---
事实来源：[`docs/FAQ.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/FAQ.md) ·
[`docs/DESIGN-TRADEOFFS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/DESIGN-TRADEOFFS.md) ·
[`docs/RESOURCE-BUDGET.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-BUDGET.md) ·
[`LICENSE`](https://github.com/yafengabc/TinyOS/blob/main/LICENSE)
相关：[设计取舍](Design-Tradeoffs) · [体积与内存](Resource-Usage) · [快速开始](Getting-Started) ·
[测试与验收](Testing-and-Acceptance) · [移植新板](Porting-a-Board)
