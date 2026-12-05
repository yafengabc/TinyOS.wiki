# 设计取舍

> **适用**：TinyOS v0.8.x（2026-12-05）
> **最近核对**：2026-12-05，源码 `kernel/process.c` / `kernel/heap.c` / `targets/*.conf`

> 这页回答一个问题：**TinyOS 为了省资源，在哪些地方让了步，代价多大。**
> 每条代价都写明触发条件。只想知道"能不能跑"看 [FAQ](FAQ)。
> 完整版在仓库 [`docs/DESIGN-TRADEOFFS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/DESIGN-TRADEOFFS.md)。

## 第一原则

**资源占用优先于功能，性能优先于优雅。** 取舍顺序：

1. 静态 RAM / Flash / 栈峰值
2. 执行性能与延迟
3. 功能完整性与代码美感

推论是**宁可少一个功能，也不接受一个常驻的缓冲区**。被这条原则否决过的方案：
自研极简文件系统（掉电正确性验证成本高于省下的 17.6 KiB）、
FS 读缓存 512→4096 B（实测 175 vs 177 ms 无收益，代价 +10.5 KiB 静态 RAM）、
RV32 内核 `-O2`（实测零收益）。

---

## 一、TCB 静态化：消除堆碎片，代价是编译期定容量

`threads[]` / `procs[]` 是 `.bss` 里的定长数组，窗口分配器在静态位图上按
`PLAT_APP_GRAIN`（4 KiB）切块，退出归还位图——**运行期零堆分配，因此没有 TCB 碎片**。

- **收益**：内核堆只剩 littlefs 工作集与 per-open-file 缓存。C3 堆峰值实测 7.8 KiB
  （含 8 B 块头记账），arena 定到 15 KiB。
- **代价**：容量是编译期上界。`max_procs` 用满时 `exec` 明确失败
  （`process or thread table full`），不静默降级；改容量要重新编译。
- 每进程 fd 表 `MAX_FDS = 12`、全局 littlefs 句柄 `MAX_OPEN = 12`。后者是**全局**的：
  第二个进程在第一个进程开了 10 个文件后 `open()` 会失败（打印一行，不是静默 -1）。

## 二、单一内核栈 + 任务状态即 TCB：省掉每任务内核栈

全系统只有**一条**内核栈（每核一条）。任务被抢占时用户态寄存器帧存在
`thread_t.saved` 里，任务状态就是"这个帧 + 一个 state 字段"。

- **收益**：每任务省一条内核栈。8 任务 × 4 KiB = 32 KiB，在 264 KiB 的 RP2040 上是 12% 的 RAM。
  内核栈因此可以给得比"每任务一条"宽裕：C3 实测高水位 **1.7 KiB of 8 KiB**（`/proc/stack`）。
- **代价**：**内核栈溢出是全系统级故障**，不是单任务故障。哨兵 `"STAK"` 在 tick 里查，
  踩到就 panic。内核路径的栈深度必须可测——这就是 `/proc/stack` 高水位扫描器存在的原因。

> [!WARNING]
> 内核栈定尺寸靠测量，不靠估算。`kstack` 16 → 8 KiB 的依据是 C3 / QEMU arm / QEMU rv32
> 三处读数（1.7 / 2.1 / 1.9 KiB，均含 1 KiB paint 余量）。**RP2350 的 8 KiB 镜像
> `accept33` 仍是 `NOT RUN`**，读数来自 16 KiB 镜像——按 `AGENTS.md` 这不算闭环。

## 三、数据窗 + 栈区：不做虚拟内存

每个进程一个**数据窗**（镜像在底、`sbrk` 往上长），每个线程一个**栈窗**，
栈窗从用户区顶部的**栈区**分配；两者之间留一个 4 KiB 空洞。
用硬件保护单元强制边界，不做地址转换。

| 端口 | 保护机制 | 数据窗粒度 | 栈区 |
|---|---|---|---|
| ESP32-C3（RV32IMC） | PMP TOR，5 条 + 1 条 trap 向量 | 4 KiB | 16 KiB 初始 |
| RP2350 Hazard3 | PMP NAPOT（基址须按区域尺寸对齐） | 4 KiB | 16 KiB 初始 |
| RP2350 Cortex-M33 | PMSAv8 MPU | 4 KiB | 16 KiB 初始 |
| RP2040 Cortex-M0+ | **软件栈哨兵**（无 MPU） | 4 KiB | 16 KiB 初始 |
| QEMU virt / mps2、x86 | PMP / 特权级 | 64 KiB | **无栈区**（旧路径） |

- **收益**：没有页表、没有 TLB、没有内核态地址转换开销。4 KiB 粒度意味着一个小工具的
  数据窗只有几 KiB，栈按线程从栈区取，栈区空闲时缩回 16 KiB。
- **代价**：
  - **不是虚拟内存**：不能 `mmap`、不能超额提交、不能 fork 共享写时复制页。
  - 数据窗是**连续**区间，不能稀疏映射。
  - M0+ 与 x86 **没有真正的内存隔离**——M0+ 只有栈哨兵，x86 只有特权级。
  - 栈区与数据窗**共用**用户区：栈区要按 16 KiB 步进增长时，必须在数据窗上界之上留出
    空间（`stack_area_grow_locked()` 会检查并拒绝），所以"任务区 320 KiB"不等于
    "320 KiB 都能放数据窗"。

> [!NOTE]
> **栈区模型（2026-11-28 原型 2）已改变窗口的组成**：`PLAT_STACK_AREA != 0` 的板子
> （C3 / RP2040 / RP2350 两个 baseline）上，`exec` 申请的窗口 = `max(span, raw_size)`
> + `heap_ask`，**不含栈、也不含每窗口 guard**；栈先从栈区申请，再申请数据窗。
> `PLAT_STACK_AREA == 0` 的端口（QEMU virt / mps2、x86）仍是旧路径：
> 窗口 = 镜像 + 栈 + `heap_ask` + `HEAP_GUARD`。
> 仓库 [`docs/DESIGN-TRADEOFFS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/DESIGN-TRADEOFFS.md) §3
> 与 [`docs/RESOURCE-BUDGET.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-BUDGET.md) §2
> 已在 2026-12-05 按本页模型改写（数据窗 / 栈窗 / 栈区 / 数据窗 grain 数），与
> `kernel/process.c`（`win_alloc()` / `stack_area_*` / `exec()`）一致。
> `layout_check()` 里的 `min_win = round_up(stk + guard + page, grain)` 仍在，但它是
> 启动期的保守下界检查，不是这些板子的实际窗口成本。

## 四、编译期可裁剪：不用的模块彻底不进镜像

功能由 target/conf 的 `features` 与板级 `peripherals` 推导成 `-D` 宏，未启用的代码路径
与**它的静态缓冲一起**消失。不是运行时开关。

| 裁剪项 | 触发条件 | 省 RAM | 省 Flash |
|---|---|---|---|
| 显示路径（`fb_line[512]` + cursor + `lcd_idx` + `fb_ops`） | 板级 `peripherals` 无 `lcd` → 不定义 `TOS_DISPLAY` | 608 B | 1,220 B |
| console 文本镜像（`cells[20][48]`） | `panel` 推导为 off | 960 B | 1,544 B |
| ktask 栈池 | 无 kthread 客户端（WiFi / USB pump / ktasktest） | 1,024 B | ~800 B |
| `remote_ep` loopback mock | `features.remote_mock` 未开 | 288 B | 752 B |
| pin 表 48 → 28 项 | `pin_devs` 目标键 | 640 B | — |
| CPU 表 8 槽 → 实际核数 | `TOS_MAX_CPUS` | 364 B | — |
| flash stage 合并 | 读写共用一块 | 512 B | — |
| **合计** | | **4,396 B** | **~4.3 KiB** |

**关键点**：`--gc-sections` 救不了这类浪费——引用链完整（`fb_ops` ← `hwdev_init` ← `kmain`），
必须靠编译期宏。

- **代价**：裁剪是编译期的，临时打开要重新构建；宏组合必须测。
  `TOS_DISPLAY` 与 `TOS_PANEL` 是**两个不同的信号**：panel 决定"console 是否镜像到屏上"，
  `TOS_DISPLAY` 决定"这块板有没有屏"。有屏但 `panel = off` 的板子仍然保留 `/dev/fb0`。

## 五、流式加载直写窗口：exec 不碰内核堆

读 28 B LZ4TOS 信封 → 分窗口 → **流式解压直写 `win_base`** → 逐段 `memmove` 摆正 →
窗口视图重定位。`exec()` 全程不分配堆。

28 B 信封 = `magic(6) + flags u16(bit0=hint) + orig_size + comp_size + span +
stack_ask + heap_ask`。三个量由 `mklfs.c` 按与 `elf.c` 同源的规则算，**不含板级常量**，
所以同一镜像跨板可分发；`exec` 用本板常量现场算窗口并**在解压前** `win_alloc()`，
解压后逐项复核。

- **收益**：C3 堆 56 → 16 → 15 KiB，任务区 240 → **320 KiB**。
- **代价**：镜像格式**唯一**（ELF32 ET_DYN + `.rel/.rela` + LZ4TOS），无兼容分支。
  `build/user/bin/*` 已裁掉段头表，**不能**用 `readelf` / `objdump -d` 看（内核 ELF 不受影响）。
  `stack_ask` / `heap_ask` 撒谎时 `exec` 在 `win_alloc()` 阶段就失败，不是解压到一半才崩。
  一次性 `argv` 上限 256 B，超长明确失败、**不截断**。

## 六、1 ms 时间片 + 1000 Hz tick：为省代码接受固定开销

`QUANTUM = 1`、`PRIO_LEVELS = 3`、tick 1000 Hz。调度器是 `PRIO_LEVELS × MAX_THREADS`
的线性扫描（默认 3×16 = 48 次探测），**没有**就绪位图。

- **实测代价**：1000 Hz tick ≈ 机器的 1.6%，1 ms 时间片再 1.6%
  （100 Hz/1 tick 30101 ms、1000 Hz/5 ticks 30586 ms、1000 Hz/1 tick 31059 ms）。
- **为什么不用位图**：实测"跳过切到自己的空转只回收 0.03%"——代价是取 tick 路径的代码，
  不是里面的记账。改成位图要 12 B RAM + 所有状态迁移点维护位图。**这是测过之后决定不改的地方。**

## 七、内核 `-Os` / `-Oz`，不是 `-O2`：按目标实测选

按**镜像**指定优化等级，不全局一刀切：RP2350 八个镜像 `opt = -Os` + `user_opt = -O2`，
C3 `opt = -Oz`，其余目标用内置默认 `-O2`；`TOS_OPT` 环境变量与 config 的 `[build] opt` 优先。

| 目标 | 内核 `-O2` 相对 `-Os` | 结论 |
|---|---|---|
| M33 SMP | pipe **−54%**、piperace −28%、fs −15%，代价 **text +39%** | 有收益，但要 39% flash |
| RV32 SMP | memcpy/CoreMark **完全不变**；pipe **+15.8%**、fs **+9.2% 反而变慢** | **零收益，不采用** |

> [!NOTE]
> `-Oz` 的 RV32 代码在 QEMU TCG 上慢约 100 倍（宿主 JIT 对压缩指令不友好），
> 只影响 QEMU 调试，不影响真机。所以 QEMU 目标保持 `-O2`。

## 八、SMP：轻量实现，代价是共享资源必须显式加锁

SMP 是独立目标（`*-smp`，`cpus = 2`），不改变单核镜像的代码路径。每核一条内核栈、
每核 run queue、IPI 唤醒、flash-park 握手（避免两核同时访问 XIP flash 死锁）、
每核 SCB/MPU 状态。

- **收益**：`smpbench` 实测 RP2040 **2.04×**、RP2350 M33 **1.96×**、Hazard3 **2.00×**。
  单核镜像不为 SMP 付代价——`cpus[]` 按 `TOS_MAX_CPUS` 定长。
- **代价**：跨核共享资源必须显式加锁。锁序单一方向：`glock → {proc_lock, fs_lock}`、
  `fs_lock → heap_lock`，无反向路径（见 [`docs/CONCURRENCY.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/CONCURRENCY.md)）。
  `TOS_KTHREADS` + SMP 下同一进程的两个线程写同一个 fd 必须持 `group_lock`。
  烧错镜像只会看到 `smp: 1 CPU(s)`，看起来像"双核没起来"。

## 九、已知的性能让步（诚实清单）

这些是**为了省资源而接受**的性能损失，不是待修的 bug：

| 让步 | 触发条件 | 影响 |
|---|---|---|
| flash 擦除期间中断屏蔽 | `dd` / `rx` 大量写 flash 同时从串口粘贴命令 | 擦除 ~20 ms；115200 baud 下 20 ms = 230 字节线时间，C3 UART FIFO 128 B → **约丢 100 字节粘贴输入**。文件协议是 stop-and-wait，所以**不丢文件数据** |
| 内核 `-Os`/`-Oz` | 全部真机镜像 | M33 上 pipe 比 `-O2` 慢约 54% |
| 无就绪位图 | 每次 tick + 每次切换 | 3×`MAX_THREADS` 次线性探测；实测占机器 1.6% |
| littlefs 扇区放大 | 全部 flash 目标 | 实测 1.64×；`FS_CACHE_SIZE` 512→4096 实测无收益，已否决 |
| C3 FS 读延迟 | 每次 512 B 扇区读 | ≈104 µs/扇区，SPI 传输绑定 |
| 每进程 fd 12 / 全局句柄 12 | 多进程同时开 >12 个文件 | `open()` 失败并打印一行 |

> [!WARNING]
> flash 擦除丢输入这条**不要用"让出式擦除"去修**：`fs_lock` 的不变式是"持锁期间不阻塞"，
> 把擦除拆成发起+轮询会打破它。现有 stop-and-wait 文件协议已经规避了最坏情况。

## 十、明确"先不做"的能力

不是遗漏，是有理由的推迟（[`docs/OPEN-ITEMS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/OPEN-ITEMS.md) §7）：

- **自研极简 FS**：掉电正确性验证成本高于省下的 17.6 KiB。
- **虚拟内存 / `mmap`**：与"无 MMU、4 KiB 窗口"的设计前提冲突。
- **动态 TCB 增长**：会把堆碎片引入调度路径。
- **`sched_pick` 就绪位图**：实测收益 0.03%，代价是所有状态迁移点。
- **FS 读缓存放大**：实测无收益，代价 +10.5 KiB。
- **`proc_lite = on`**：能再省约 `.text` 1,276 B + `.rodata` 600 B，但会删掉 `/proc/mem`
  （`free` 直接不可用）、`/proc/lfs`、`/proc/stack`、`/proc/cpuinfo`，对发布镜像不划算。

## 怎么验证这些说法

```sh
# 静态占用（链接产物）
TOS_KEEP_SYMS=1 TOS_LD_EXTRA="-Map=build/c3.map" \
  go run ./cmd/tos build -target esp32c3-generic

# 运行时：高水位与窗口
tos> free                # kernel / tasks / heap / unused
tos> cat /proc/stack    # 内核栈高水位（每核）
tos> cat /proc/lfs      # 含 bounce 计数（未对齐回退是否被走到）
tos> ps                 # wink = 数据窗，stk/sz = 栈窗，cpu 列

# 吞吐（板端自计时，5 次取中位）
python scripts/esp-c3/bench.py -p COM4
```

真机验收结果逐次记录在 [`docs/acceptance/`](https://github.com/yafengabc/TinyOS/tree/main/docs/acceptance)（357 张卡）。

---
事实来源：[`docs/DESIGN-TRADEOFFS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/DESIGN-TRADEOFFS.md) ·
[`docs/STACK-AREA-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/STACK-AREA-DESIGN.md) ·
[`docs/RESOURCE-BUDGET.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-BUDGET.md) ·
`kernel/process.c`
相关：[架构](Architecture) · [体积与内存](Resource-Usage) · [FAQ](FAQ) · [贡献指南](Contributing)
