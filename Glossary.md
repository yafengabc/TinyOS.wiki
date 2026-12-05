# 术语表

> **适用**：TinyOS v0.8.x（2026-12-05）
> 统一用词以本表为准；写文档时不要用"不要写成"那一列的词。

| 术语 | 含义 |
|---|---|
| **T0–T4** | 回归层级：静态/单元、全目标构建、QEMU smoke/soak、实机、压测 |
| **数据窗 / 任务窗口** | 一个进程的 `[win_base, win_base + win_size)`：镜像在底 + `sbrk` 往上长。`ps` 的 `wink` 列 |
| **栈区** | 用户区顶部的按需伸缩栈池（`PLAT_STACK_AREA`，初始 16 KiB，16 KiB 步进，位图上限 128 KiB） |
| **栈窗** | 一个线程的栈块（4/8/16 KiB，2 的幂，按大小对齐）。`ps` 的 `stk` / `sz` 列 |
| **grain** | 数据窗分配粒度（`PLAT_APP_GRAIN`）：C3 / RP2040 / RP2350 是 4 KiB，QEMU / x86 是 64 KiB |
| **空洞 / gap** | 栈区与数据窗之间的 4 KiB 未映射区，整个系统只保留这一个 |
| **HEAP_GUARD** | 旧路径（无栈区的端口）窗口里堆与栈之间的空洞；C3/RP2040/RP2350 已由栈区空洞取代 |
| **内核栈 `kstack`** | 每核一条的内核态栈；单一栈，溢出是全系统级故障，哨兵 `"STAK"` 在 tick 里查 |
| **堆竞技场** | `heap.c` 的静态 `.bss` arena（first-fit + 空闲合并，8 B 块头），运行期不增长 |
| **TCB 静态化** | `threads[]` / `procs[]` 是 `.bss` 定长数组，运行期零堆分配 |
| **TOS_STACK / TOS_HEAP** | 程序在文件作用域声明的栈/堆下限，写进 ELF note / LZ4TOS 信封 |
| **LZ4TOS** | TinyOS 用户程序的容器：28 B 头（magic/flags/orig/comp/span/stack_ask/heap_ask）+ LZ4 块 |
| **流式加载** | `exec` 读信封 → `win_alloc()` → 流式解压直写 `win_base` → 逐段摆正；全程不碰内核堆 |
| **PIE / ELF32** | 位置无关的 32 位 ELF；内核把它重定位到数据窗 |
| **littlefs / LFS** | TinyOS 使用的掉电安全文件系统，完整可写 |
| **grow** | 首次挂载时把出厂小镜像扩展到真实分区 |
| **block** | littlefs 的 4 KiB 分配单位 |
| **bounce** | 未对齐块 I/O 的 4 KiB 回退缓冲；`/proc/lfs` 的 `bounce` 计数说明它是否被走到 |
| **XIP** | 代码在 flash 原地执行（C3 的 `0x42000000` 窗口，代码从 flash `0x4000` 起） |
| **MMU / PMP / MPU** | 地址转换/保护单元；TinyOS 不用 MMU 做虚拟内存，只用 PMP/MPU 做窗口保护 |
| **PMSAv8** | Cortex-M33 的 MPU 架构 |
| **PMP TOR / NAPOT** | RISC-V 物理内存保护的两种匹配方式；NAPOT 的基址必须按区域尺寸对齐 |
| **TOS_DISPLAY / TOS_PANEL** | 两个不同的编译期信号：前者"这块板有没有屏"（`/dev/fb0` 代码是否存在），后者"console 是否镜像到屏上" |
| **UF2** | RP2040/RP2350 的 USB 拖放烧写格式 |
| **boot2** | RP2040 的 256 字节第二阶段启动块 |
| **sidecar** | release 里每个镜像旁边的 `.flash.txt` / `.build-config.txt` |
| **build-config.txt** | 本次构建的 heap / max_procs / kstack / opt / features **及每个值的来源层** |
| **devfs / procfs** | `/dev/...` 设备节点 / `/proc/...` 运行时快照 |
| **sh / msh** | `sh` 是现行 shell（`kernel/main.c` 启动 `/bin/sh`）；`msh` **已冻结**（2026-11-28），默认镜像不打包，只作为"最小 shell"记录 |
| **csc / rvm / rcc** | 板上脚本三件套：C → RIR2 / 解释 RIR2 / RIR2 → 原生码 |
| **RIR2** | 寄存器 IR（不是字节码栈机），文件头 28 B，靠 `RIR2` magic 识别 |
| **toscc / goc32** | `toscc` 是命令名；树与 Go 模块仍叫 `goc32/`（0.5.x 另带 `goc32` 别名） |
| **tosput / xfer** | 主机侧文件发送工具 / 板上双向传文件程序（`put`/`get`） |
| **tosstudio** | 桌面 C 编辑器：串口打开板上的 `.c`，`F5/F6/F7` 调 `csc`/`rvm`/`rcc` |
| **RP2350 gate** | Pico 2 的 ARM + RV32 SMP 硬件验收门槛 |
| **NOT RUN** | 没有执行，不是通过；验收记录里必须显式写 |

---
相关：[架构](Architecture) · [设计取舍](Design-Tradeoffs) · [FAQ](FAQ) · [文档地图](Docs-Map)
