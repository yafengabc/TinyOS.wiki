# 架构

> **适用**：TinyOS v0.8.x（2026-12-05）
> **最近核对**：2026-12-05，源码 `kernel/` · `arch/` · `board/` · `targets/`

TinyOS 的分层很薄，目标是小到能从头读到尾。可以按"启动 → 内核 → 用户态"三段看。

```text
用户态   sh / 用户程序（PIE ELF32 + LZ4TOS）/ csc·rvm·rcc
────────────────────────────────────────────
系统调用  file / process / pipe / signal / mailbox / thread
内核服务  devfs、procfs、VFS + littlefs、块缓存、数据窗 + 栈区
调度器    抢占、3 个优先级、sleep/nice/prio、SMP（每核 run queue）
内存      无 MMU；数据窗 + 栈区 + PMP/MPU/软件护栏；静态 TCB；单一内核栈
架构      rv32 / arm / x86 的 start.S、trap、上下文切换
板级      board/*/platform.c、layout.c、驱动、flash/控制台
启动      ROM/boot2/stage1 → 内核 → init(sh)
```

## 启动

- **x86**：MBR/stage1 从磁盘加载内核，进保护模式，建立段/栈，再进 ring 3 跑用户程序。
- **RV32**：`arch/rv32/start.S` 在 M 模式建立栈、trap、PMP，然后下到 U 模式；QEMU virt 从
  `0x80000000` 启动。**RV32 只有 M-mode**，无 S-mode；ecall 从 U 陷 M，`mepc` 在 dispatch 前 +4。
- **ARM**：复位向量/启动桩设置 MSP、VTOR、MPU/SAU，任务用 PSP；RP2040/RP2350 先跑 256 字节 boot2。
- **ESP32-C3**：ROM 加载 boot stub，内核把 64 KiB flash 页映射到 `0x42000000`，代码 XIP；
  文件系统通过 ROM 读 + SPI1 擦除访问。C3 的 SRAM 有**双别名**（指令 `0x40380000` / 数据
  `0x3FC80000`），取指只认 `0x4038` 段。
- 内核最后 `process_start_shell("/bin/sh")`——**`sh` 是现行 shell，`msh` 已冻结**且默认镜像不打包。

## 调度

- 1 kHz tick、1 ms 时间片；抢占式；每任务一个 `proc_t` / `thread_t`。
- **TCB 静态化**：`threads[]` / `procs[]` 是 `.bss` 定长数组，运行期零堆分配，无 TCB 碎片；
  容量是编译期上界（`max_procs`），用满时 `exec` 明确失败。
- **单一内核栈**（每核一条）：任务状态就是 `thread_t.saved` + 一个 state 字段，省掉每任务内核栈。
  代价是内核栈溢出是**全系统级**故障，所以哨兵 `"STAK"` 在 tick 里查。
- 三个优先级（0 最高），子继承父；shell 生在 NORMAL(1)，0 级留实时任务。只有 shell 能把自己
  以下的任务往上放，普通程序只能降。
- 调度器是 `PRIO_LEVELS × MAX_THREADS` 线性扫描，**没有就绪位图**（实测收益 0.03%，已决定不改）。
- `current` 空闲时不代表"在 CPU 上"：`sched_switch()` 找不到可跑任务就走 `sched_idle()` 且**不清
  `current`**——任何"目标是 current ⇒ 不能撕它的帧"的判断都要再加 `state == ST_RUNNING`。
- `ps` 的 `cpu%`/`cpums`/`wink`/`stk`/`sz` 来自运行时统计，不是估算。

## 内存

没有 MMU。**进程拿一个数据窗，线程拿一个栈窗**：

```text
用户区顶部
┌───────────────┐
│ stack N       │  4/8/16 KiB，2 的幂，按大小对齐，向下分配
│ ...           │
│ stack 0 (main)│
├───────────────┤
│ 4 KiB gap     │  整个系统只保留这一个空洞
├───────────────┤
│ data windows  │  镜像在底 + sbrk 往上长（每个进程一个）
└───────────────┘
```

- **数据窗** = `max(span, raw_size) + heap_ask`，按 `PLAT_APP_GRAIN` 取整；栈不在窗里。
- **栈区**（`PLAT_STACK_AREA`）：C3 / RP2040 / RP2350 两个 baseline 都是初始 16 KiB，按 16 KiB
  步进增长、空闲缩回，位图上限 32 块 = 128 KiB；数据窗上界 = 栈区下沿 − 4 KiB 空洞。
  `exec` **先申请栈、再申请数据窗**，否则大窗口会顶住栈区增长。
- **旧路径**（`PLAT_STACK_AREA == 0`：QEMU virt / mps2、x86）：窗口 = 镜像 + 栈 + `heap_ask` +
  `HEAP_GUARD`，栈在窗顶。
- 保护由硬件或软件实现：PMSAv8（M33）、PMP TOR（C3）、PMP NAPOT（Hazard3，基址须按区域尺寸对齐）、
  软件栈哨兵（M0+）。x86 只有特权级、无分页。
- 内核堆是固定 `.bss` arena（first-fit + 空闲合并，8 B 块头），**运行期不增长**；`free` 看的是
  内核堆/任务区，不是物理页。
- 越界访问的目标是"只杀当前任务"，不是 panic 整个系统。
- **M0+ 与 x86 没有真正的内存隔离**——这是刻意的取舍，不要当安全边界依赖。

## 加载（exec）

单遍流式：读 **28 B LZ4TOS 信封** → 算窗口 → `win_alloc()`（**解压前**）→ 流式解压**直写
`win_base`** → 逐段 `memmove` 摆正 → 窗口视图重定位 → 逐项复核 hint。

- 信封 = `magic(6) + flags u16(bit0=hint) + orig_size + comp_size + span + stack_ask + heap_ask`；
  三个量由 `mklfs.c` 按与 `elf.c` 同源的规则算，**不含板级常量**，所以同一镜像跨板可分发。
- `exec()` **全程不碰内核堆**——这是 C3 堆能从 56 KiB 降到 15 KiB 的原因。
- 格式唯一（ELF32 ET_DYN + `.rel/.rela` + LZ4TOS），无兼容分支；`argv` 上限 256 B，超长明确失败。

## 编译期裁剪

功能由 target/conf 的 `features` 与板级 `peripherals` 推导成 `-D` 宏，未启用的代码路径**连同
静态缓冲一起**消失（不是运行时开关，`--gc-sections` 救不了引用链完整的浪费）。

- `TOS_DISPLAY`（板级 `peripherals` 是否含 `lcd`）决定 `/dev/fb0` 这套代码是否存在；
  `TOS_PANEL` 决定 console 是否镜像到已有屏幕。两者是不同信号。
- 已实测可裁 4,396 B RAM + ~4.3 KiB flash，清单见 [体积与内存](Resource-Usage) §1.7。
- 每张镜像带 `build-config.txt`，写明 heap / max_procs / kstack / opt / features **及每个值的来源层**。

## SMP

SMP 是**独立目标**（`*-smp`，`cpus = 2`），不改变单核镜像的代码路径：每核一条内核栈、每核
run queue、IPI 唤醒、flash-park 握手（避免两核同时访问 XIP flash 死锁）、每核 SCB/MPU 状态。
`cpus[]` 按 `TOS_MAX_CPUS` 定长，单核板只分配 1 项。跨核共享资源必须显式加锁，锁序单一方向：
`glock → {proc_lock, fs_lock}`、`fs_lock → heap_lock`。

## 内核服务

- **syscall**：`kernel/syscall.c` 是统一入口；用户侧在 `user/syscall.c`、`arch/<arch>/usys.h`
  （内联汇编只在这里）。core 只走 `syscall_t{nr,a0,a1,a2}`。
- **VFS/littlefs**：`kernel/ramdisk.c` 把块设备、缓存、littlefs、文件句柄和路径解析放在一起；
  `/proc`、`/dev` 是 devfs。littlefs 保持完整可写（17.6 KiB 是必要成本）。
- **进程间**：pipe、signal、mailbox（按配置）、线程（按配置）。
- **驱动**：`kernel/platform.h` 是板级接口；`board/*/board_devs.c` 提供设备表，devfs 把
  `/dev/gpio4` 这类节点映射到驱动。
- **控制台**：输出所有权 + 256 B 回显队列（满则丢回显、绝不丢输入）；RX 缓冲就是 raw 环本身。

## 可观测

```sh
tos> free               # kernel / tasks / heap(used,peak) / unused
tos> cat /proc/stack    # 每核内核栈高水位 —— 定 kstack 的唯一依据
tos> cat /proc/lfs      # littlefs 统计 + bounce 计数
tos> ps                 # wink 数据窗 / stk+sz 栈窗 / cpu 时间列 / %CPU
```

`mbench` / `fsbench` / `piperace`（板端自计时，含 selfcheck）+ `scripts/esp-c3/bench.py`（宿主 5 次取中位）。

## 用户态

- 程序是 PIE ELF32，从 littlefs 加载；同一个二进制可跑在 QEMU 和真实板子上。
- `sh` 是初始 shell（pid 1）；`csc` / `rvm` / `rcc` 是板上脚本三件套；其余是 `/bin` 下的工具。
- 程序通过 `user/lib.h` 调系统调用，不直接碰内核。

## 继续读

- [设计取舍](Design-Tradeoffs)：为什么这么设计、代价多大。
- [体积与内存](Resource-Usage)：实测数字与定尺寸方法。
- [`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md)：启动链、内存保护、文件系统、驱动、各板细节。
- [`docs/STACK-AREA-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/STACK-AREA-DESIGN.md)：栈区模型与保护视图。
- [`docs/PROC-THREAD-MODEL.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PROC-THREAD-MODEL.md)：进程拥有资源、线程是唯一调度单位。
- [`docs/CONCURRENCY.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/CONCURRENCY.md)：全局锁总表与锁序。
- [`docs/ARCHITECTURE-NEXT.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/ARCHITECTURE-NEXT.md)：后续架构演进。
- 源码顺序：`arch/<arch>/start.S` → `kernel/main.c` → `kernel/process.c` → `kernel/ramdisk.c` →
  `board/<board>/platform.c`。

---
事实来源：`kernel/process.c` · `kernel/main.c` ·
[`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md) ·
[`docs/STACK-AREA-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/STACK-AREA-DESIGN.md)
相关：[设计取舍](Design-Tradeoffs) · [体积与内存](Resource-Usage) · [移植新板](Porting-a-Board) ·
[测试与验收](Testing-and-Acceptance)
