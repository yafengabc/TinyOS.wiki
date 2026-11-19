# 写程序

> **适用**：TinyOS v0.4.x（2026-11-19）
> **环境**：任意目标；先用 rv32 或 C3 验证
> **最近验证**：2026-11-19，C3 / rv32

[中文](Writing-Programs)

TinyOS 的用户程序是 **PIE ELF32**，从 littlefs 加载到自己的窗口里执行。写一个程序只需要一个 `main` 和 `user/lib.h`，不需要 SDK。

## 最小程序

```c
#include "lib.h"

int main(int argc, char *argv[])
{
    puts("hello from user mode\n");
    return 0;
}
```

把它放到 `user/hello2.c`，构建目标，程序会进入文件系统：

```sh
go run ./cmd/tos build -target rv32
```

启动后运行：

```text
hello2
run hello2
/bin/hello2
```

构建会扫描 `user/` 下的程序，按配置决定是否包含；`[user] exclude = ...` 可以裁掉不需要的命令。

## 窗口、栈和堆

每个任务一个窗口，由内核按“镜像 + 栈 + 栈下护栏 + 声明的堆”分配。程序可以在文件作用域声明：

```c
#include "lib.h"

TOS_STACK(16 * 1024);   /* 这个程序至少要 16 KiB 栈 */
TOS_HEAP(24 * 1024);    /* malloc/sbrk 至少需要 24 KiB */

int main(void) { ... }
```

不声明时用板级默认（C3 4 KiB 栈、4 KiB 护栏，堆由 `TOS_HEAP_BYTES` 决定）。栈越深、堆越大，窗口越大；窗口按 4 KiB/16 KiB 粒度分配，碎片和“剩余空间不够放下一个窗口”是常见失败原因。

## 能用的接口

`user/lib.h` 提供：

- 文件/目录：`open`、`read`、`write`、`close`、`seek`、`readdir`、`remove`、`mkdir`
- 进程/任务：`exec`、`wait`、`sleep`、`getpid`、`nice`、`prio`
- 管道/信号/邮箱：`pipe`、`signal`、`msg_send`/`msg_recv`（按配置）
- 线程：`thread_create` 等（`threads` 配置打开时）
- 文件系统信息：`dfinfo`
- 设备：`/dev/...` 的 `open`/`read`/`write`/`ioctl`

具体原型和 ABI 见 [`user/lib.h`](https://github.com/yafengabc/TinyOS/blob/main/user/lib.h)；系统调用号和陷阱入口在 `abi/`、`arch/<arch>/usys.h`。

## 快速迭代：不重刷整片 flash

整片镜像包含文件系统，改一个程序不该重新烧 300 KiB。两种快路径：

### 1. `goc32` 单文件编译 + `tosput-cli` 上传

```sh
goc32 user/hello2.c -target atk-dnr2350am -o build/hello2.tos
tosput-cli COM14 build/hello2.tos /bin/hello2
```

然后在板子上运行 `hello2`。`goc32` 生成的就是 `tos build` 会放进 littlefs 的 **LZ4TOS** 容器（含窗口 hint、栈/堆需求和 LZ4 块），不需要 libLLVM/cgo。`tosput-cli` 走控制台行协议，带停止等待和 CRC32，细节见 [`docs/FILE-TRANSFER.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/FILE-TRANSFER.md)。

**为什么不在板子上编译 C？** 编译器不是“代码小就占得少”：一个最小 C 编译器仍要保留源码/预处理缓冲、token/AST/IR、符号表、字符串池和代码缓冲区，简单实现经常超过 1 MiB 工作集。C3 只有 400 KiB RAM，128K 板更不可能；`py` 这种字节码 VM 在 C3 上也要 128 KiB 窗口，128K RAM 板放不下。所以完整 C 编译放在 host（`goc32`），目标只接收 LZ4TOS。板上只放一个 C-like 脚本工具链：`csc`（约 128K 窗口，编译出 `.csb`）和 `cvm`（32K/64K 字节码 VM）。比 `py` 省的是 cvm 的运行时，不是 csc。

### 2. 只重刷内核（保留文件系统）

```sh
python scripts/esp-c3/flash.py --keep-fs -p COM4
```

适合改内核/驱动，不适合改用户程序；而且文件系统布局变了就不能用（要用 `--full`）。

## 调试

- `puts` / `printf` 输出到当前控制台；串口和 USB CDC 都能看到。
- `crash` 故意触发非法指令，验证“只杀当前任务”。
- `deep 3` 测栈/窗口；`prot stack` 测栈下保护。
- 起不来先看 `ps`、`free`、`df`，再看内核日志。

完整教程（文件 API、线程、邮箱、Python 扩展、ABI 表）见 [`docs/GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md)。

---
事实来源：[`user/lib.h`](https://github.com/yafengabc/TinyOS/blob/main/user/lib.h) · [`docs/GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md)
相关：[Shell 与脚本](Shell-and-Scripts) · [文件系统](Filesystem)
