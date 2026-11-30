# 架构

> **适用**：TinyOS v0.6.x（2026-11-19）
> **最近验证**：2026-11-19

[中文](Architecture)

TinyOS 的分层很薄，目标是小到能从头读到尾。可以按“启动 → 内核 → 用户态”三段看。

```text
用户态   msh / sh / 用户程序（PIE ELF32）
────────────────────────────────────────────
系统调用  file / process / pipe / signal / mailbox / thread
内核服务  devfs、procfs、VFS + littlefs、块缓存、任务窗口
调度器    抢占、3 个优先级、sleep/nice/prio、SMP
内存      无 MMU，窗口 + PMP/MPU/软件护栏
架构      rv32 / arm / x86 的 start.S、trap、上下文切换
板级      board/*/platform.c、layout.c、驱动、flash/控制台
启动      ROM/boot2/stage1 → 内核 → init(msh)
```

## 启动

- **x86**：MBR/stage1 从磁盘加载内核，进保护模式，建立段/栈，再进 ring 3 跑用户程序。
- **RV32**：`arch/rv32/start.S` 在 M 模式建立栈、trap、PMP，然后下到 U 模式；QEMU virt 从 `0x80000000` 启动。
- **ARM**：复位向量/启动桩设置 MSP、VTOR、MPU/SAU，任务用 PSP；RP2040/RP2350 先跑 256 字节 boot2。
- **ESP32-C3**：ROM 加载 boot stub，内核把 64 KiB flash 页映射到 `0x42000000`，代码 XIP；文件系统通过 ROM 读 + SPI1 擦除访问。

## 调度

- 1 kHz tick；抢占式；每任务一个 `proc_t`，带优先级、CPU 时间、窗口、文件句柄。
- 三个优先级，`nice` 调整，`sleep` 不占 CPU；SMP 目标每核一个 run queue，IPI 唤醒，flash 操作有 park 握手。
- `ps` 的 `cpu%`/`cpums`/`wink` 来自运行时统计，不是估算。

## 内存

没有 MMU。每个任务拿到一个**窗口**：

```text
[ 镜像 ][ 堆 ][ 栈 ][ 栈下 guard ]
```

- 窗口按 4 KiB / 16 KiB 粒度分配；程序可用 `TOS_HEAP()` / `TOS_STACK()` 声明下限。
- 保护由硬件或软件实现：PMSAv8（M33）、PMP TOR（C3）、PMP NAPOT（Hazard3）、软件栈 canary（M0+）。
- 内核堆是固定 arena；`free` 看的是内核堆/窗口，不是物理页。
- 越界访问的目标是“只杀当前任务”，不是 panic 整个系统。

## 内核服务

- **syscall**：`kernel/syscall.c` 是统一入口；用户侧在 `user/syscall.c`、`arch/<arch>/usys.h`。
- **VFS/littlefs**：`kernel/ramdisk.c` 把块设备、缓存、littlefs、文件句柄和路径解析放在一起；`/proc`、`/dev` 是 devfs。
- **进程间**：pipe、signal、mailbox（按配置）、线程（按配置）。
- **驱动**：`kernel/platform.h` 是板级接口；`board/*/board_devs.c` 提供设备表，devfs 把 `/dev/gpio4` 这类节点映射到驱动。

## 用户态

- 程序是 PIE ELF32，从 littlefs 加载；同一个二进制可跑在 QEMU 和真实板子上。
- `msh` 是初始 shell（pid 1）；`sh` 负责脚本；`py` 是 Python 解释器；其余是 `/bin` 下的工具。
- 程序通过 `user/lib.h` 调系统调用，不直接碰内核。

## 继续读

- [`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md)：启动链、内存保护、文件系统、驱动、各板细节。
- [`docs/ARCHITECTURE-NEXT.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/ARCHITECTURE-NEXT.md)：后续架构演进。
- 源码顺序：`arch/<arch>/start.S` → `kernel/main.c` → `kernel/process.c` → `kernel/ramdisk.c` → `board/<board>/platform.c`。

---
事实来源：[`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md)
相关：[移植新板](Porting-a-Board) · [测试与验收](Testing-and-Acceptance)
