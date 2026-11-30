# 体积与内存

> **适用**：TinyOS v0.6.x（2026-11-19）
> **最近验证**：2026-11-19，当前 `main`，C3 XIP 默认 `0x4000`
> **说明**：下表是**实测/按当前链接结果计算**，不是芯片手册的标称值；换配置、换优化等级会变。

[中文](Resource-Usage)

## 一眼看板子

### Flash 与文件系统

| 目标 | Flash | 内核镜像 | 内核结束（flash） | 文件系统偏移 | 文件系统分区 | 出厂镜像 |
|---|---:|---:|---:|---:|---:|---:|
| `esp32c3-generic`（无 WiFi，`-O2`） | 4 MiB | 96.8 KiB | `0x18350` | `0x80000` | 3.5 MiB / 896 块 | 300 KiB |
| `esp32c3-wifi`（`-O2`） | 4 MiB | 379.0 KiB | `0x5EBF8` | `0x80000` | 3.5 MiB / 896 块 | 300 KiB |
| `esp32c3-wifi-ble`（`-Oz`） | 4 MiB | 352.6 KiB | `0x58248` | `0x80000` | 3.5 MiB / 896 块 | 300 KiB |
| `rpi-pico` / `-smp`（RP2040） | 2 MiB | 106.7 KiB | `0x1AABC` | `0x80000` | 1.5 MiB / 384 块 | 300 KiB |
| `rpi-pico2` / `-smp`（RP2350 ARM） | 8 MiB | 143.1 KiB | `0x23C94` | `0x80000` | 7.5 MiB / 1920 块 | 352 KiB |
| `rpi-pico2-rv32` / `-smp`（Hazard3） | 8 MiB | 102.6 KiB | `0x19A8E` | `0x80000` | 7.5 MiB / 1920 块 | 352 KiB |
| `atk-dnr2350am` / `-smp`（RP2350 ARM） | 4 MiB | 149.3 KiB | `0x25558` | `0x80000` | 3.5 MiB / 896 块 | 300 KiB |
| `atk-dnr2350am-rv32` / `-smp` | 4 MiB | 108.4 KiB | `0x1B1A6` | `0x80000` | 3.5 MiB / 896 块 | 300 KiB |
| QEMU `rv32` / `arm` | — | 见 ELF | — | 内嵌 | 512 KiB / 128 块 | 512 KiB |

- “内核镜像”是烧到 flash 的实际占用：C3 是 `tinyos-esp32c3-generic.bin`；RP 是 boot2/向量 + 内核代码的 flash 尾地址，不是 ELF 文件大小。
- 文件系统分区 = `flash_bytes - lfs_offset`；出厂镜像会首挂载 `lfs_fs_grow` 到分区末尾。
- QEMU 的 `rv32` 文件系统是 `ramdisk`，不占 flash；`512 KiB / 128 块` 是 qemu-virt 的几何。

### RAM 与窗口

| 目标 / 配置 | 内核 RAM | 内核 RAM 结束 | 任务区 | 16 KiB 窗口 | 32 KiB 窗口 | 128 KiB 窗口 | 进程槽 |
|---|---:|---:|---:|---:|---:|---:|---:|
| C3 无 WiFi，80 KiB 堆 | 120.0 KiB | `0x4039DFC0` | 240 KiB | 15 | 7 | 1（余 112 KiB） | 8 |
| C3 WiFi，80 KiB 堆 | 185.8 KiB | `0x403AE760` | 176 KiB | 11 | 5 | 1（余 48 KiB） | 8 |
| C3 无 WiFi，16 KiB 堆（`esp32c3-16k`） | 61.5 KiB | `0x4038F600` | 304 KiB | 19 | 9 | 2（余 48 KiB） | 16 |
| C3 无 WiFi，8 KiB 堆 + 8 KiB 内核栈（`esp32c3-8k`） | 46.9 KiB | `0x4038BB90` | 320 KiB | 20 | 10 | 2（余 64 KiB） | 18 |
| Pico（RP2040） | 40.1 KiB | `0x2000A06C` | 216 KiB | 13 | 6 | 1（余 88 KiB） | 8 |
| Pico 2 ARM | 104.5 KiB | `0x2001A200` | 400 KiB | 25 | 12 | 3（余 16 KiB） | 16 |
| Pico 2 RV32 | 78.0 KiB | `0x200137E4` | 432 KiB | 27 | 13 | 3（余 48 KiB） | 16 |
| ATK ARM | 108.4 KiB | `0x2001B180` | 400 KiB | 25 | 12 | 3（余 16 KiB） | 16 |
| ATK RV32 | 81.8 KiB | `0x20014754` | 428 KiB | 26 | 13 | 3（余 44 KiB） | 16 |

说明：

- “内核 RAM”= 内核 `.data/.bss` + 内核堆 + 内核栈；已经包含在 RAM 结束地址里。
- “任务区”= 从内核结束按 16 KiB 对齐到 RAM 顶；窗口数按 16/32/128 KiB 的容量计算，**实际并发还受 `max_procs` 限制**。
- C3 无 WiFi + 8 KiB 堆 + 8 KiB 内核栈（`configs/esp32c3-8k.conf`）实测：18 槽、kernel 46.9 KiB、tasks 320 KiB、20 个 16 KiB 窗口；16 个后台任务 + shell + 1 个诊断命令、`py demo.py` 和 20 轮 soak 都通过。任务栈仍是默认 4 KiB（`msh` 自己声明 4 KiB）；不要再盲目砍任务栈。
- `max_procs` 包含 shell（pid 1）。18 槽可以放 16 个后台任务 + shell + 1 个诊断命令；19 槽是 20 窗口的上限。更少槽时外部命令会报 `exec: process table full`（干净失败，`ps` 内建仍可用）。
- C3 WiFi 版理论上还能放 1 个 128 KiB 窗口，但实测 `py` 可能因 128 KiB 对齐放不下（`needs 116 KiB, largest free 160 KiB`）；这是 RAM/对齐限制。
- 窗口大小是“镜像 + 栈 + 栈下 guard + 声明的堆”；C3 默认栈 4 KiB、guard 4 KiB，RP 默认栈 4 KiB、guard 4 KiB（Pico 文档写 8 KiB 栈，是板级默认）。
- 数字会随 `heap=`、`max_procs=`、驱动/feature、`-O2`/`-Oz` 变化；以 `build/build-config.txt` 和板上 `free`/`ps`/`df` 为准。

## 理论下限

### RAM

一个能跑 `msh` 的板子至少需要：

```text
内核 RAM（.data/.bss + heap + kstack） + 一个 16 KiB 窗口 + 16 KiB 对齐余量
```

按当前构建估算：

| 目标 | 内核 RAM | + 一个 16 KiB 窗口 | 理论下限 |
|---|---:|---:|---:|
| C3 无 WiFi（80 KiB 堆） | 120.0 KiB | 16 KiB | 约 136 KiB |
| C3 无 WiFi（16 KiB 堆） | 61.5 KiB | 16 KiB | 约 78 KiB |
| C3 无 WiFi（8 KiB 堆 + 8 KiB 内核栈） | 46.9 KiB | 16 KiB | 约 63 KiB |
| C3 WiFi | 185.8 KiB | 16 KiB | 约 202 KiB |
| Pico | 40.1 KiB | 16 KiB | 约 56 KiB |
| Pico 2 ARM | 104.5 KiB | 16 KiB | 约 121 KiB |
| Pico 2 RV32 | 78.0 KiB | 16 KiB | 约 94 KiB |
| ATK ARM | 108.4 KiB | 16 KiB | 约 124 KiB |
| ATK RV32 | 81.8 KiB | 16 KiB | 约 98 KiB |
| 4 槽参考（128K RAM 推演，msh+3） | 37.2 KiB | 16 KiB | 约 53 KiB（4 个窗口约 101 KiB） |
| 5 槽参考（128K RAM 推演，msh+4） | 37.9 KiB | 16 KiB | 约 54 KiB（5 个窗口约 118 KiB） |

128 KiB RAM 的板子（RP2040 本身是 264 KiB；这里只是拿 rp2040 构建数字做 128K 推演）单核可以跑，但只剩约 5 个 16 KiB 窗口；`py` 的 128 KiB 窗口放不下。SMP 不建议（多一个内核栈，窗口更少）。详见 [`docs/SMALL-BOARD-128K.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/SMALL-BOARD-128K.md)。

**假设目标是 128K RAM + 512K flash 的 SoC**（例如 nRF52833/micro:bit 一类；RP2040 是 264K，不需要降到 4/5 槽）：**5 槽 = msh + 4 个 16K 任务**，C3 8K/8K 内核约 37.9 KiB，加 5×16K=80 KiB，总计约 118 KiB，128K RAM 余约 10 KiB。4 槽则是 msh + 3（约 101 KiB）。512K flash 用 fs 偏移 `0x20000` + 300 KiB 出厂镜像 = 428 KiB，能放下（剩余 84 KiB 在分区尾部）；128K flash 本身不够，因为内核镜像已经约 95 KiB。`py` 的 128K 窗口放不下；`sh` 是 32K，会占两个 16K 窗口，任务数相应减少。这是对应 SoC 的板级 port 推演，C3 二进制不能直接跑在 128K RAM 的 nRF 板上。

### Flash

```text
boot/boot2 + 内核镜像 + 出厂文件系统镜像
```

按当前发布的镜像大小：

| 场景 | 计算 | 结果 |
|---|---|---:|
| C3 无 WiFi，512 KiB 整片 | `0x4000 + 96.8 + 300` | 约 413 KiB（理论可，但要把 fs 移到 0x20000，当前布局是 0x80000） |
| C3 WiFi，1 MiB 整片 | `0x4000 + 379.0 + 300` | 约 692 KiB（可，无 BLE） |
| C3 WiFi + BLE，1 MiB | 692 + 约 160 KiB 余量 | 约 852 KiB（1 MiB 很紧，4 MiB 现实） |
| Pico 512 KiB 整片 | `0x20000 + 106.7 + 300` | 约 407 KiB（理论可，需要把 fs 从 0x80000 前移） |
| Pico 2 1 MiB 整片 | `0x20000 + 143.1 + 352` | 约 495 KiB（理论可，需要前移 fs） |
| ATK 1 MiB 整片 | `0x20000 + 149.3 + 300` | 约 449 KiB（理论可，需要前移 fs） |

这些“整片 512 KiB / 1 MiB”的算法是布局推演，不是当前发布的配置；真正改小 flash 时，`lfs_offset`、`PLAT_LFS_BLOCKS`、全片镜像打包和 UF2 packer 必须一起改，并用硬件验证。

## 怎么自己量

```sh
go run ./cmd/tos build -target esp32c3-generic
go run ./cmd/tos build -target rpi-pico2
```

- 烧写镜像大小：看构建日志的 `build/tinyos-...bin` 或 `Get-ChildItem build/tinyos-*` / `ls -l`。
- 内核 RAM 结束：构建日志的 `kernel RAM ends at ...`。
- 文件系统：板上 `df`；C3 还有 `flashinfo` / `cat /proc/flash`。
- 任务/窗口：`ps`、`free`；窗口容量按任务区/16 KiB 估算。
- 构建参数：`build/build-config.txt`。

---
事实来源：[`board/esp32c3-generic/README.md`](https://github.com/yafengabc/TinyOS/blob/main/board/esp32c3-generic/README.md) · [`docs/SMALL-BOARD-128K.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/SMALL-BOARD-128K.md) · [`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md)
相关：[板卡总表](Boards) · [文件系统](Filesystem) · [架构](Architecture)
