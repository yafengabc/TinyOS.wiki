# 故障排查

> **适用**：TinyOS v0.6.x（2026-11-19）
> **最近验证**：2026-11-19

[中文](Troubleshooting)

先确认三件事：**构建的是哪个 target/config**、**烧的是哪个镜像**、**控制台是哪个端口**。大部分“没有 prompt”都是这三者之一对不上。

## 构建

| 现象 | 处理 |
|---|---|
| `clang: not found` / `ld.lld: not found` | 工具链不在 `PATH`；Windows 用 MSYS2 的 `ucrt64\bin` |
| `unknown target` | `-target` 名字不对；`go run ./cmd/tos build all` 看可用目标 |
| `config ... not found` | `-config` 相对仓库根目录；先 `ls configs/` |
| `kernel image ... overruns lfs_offset` | 内核长过了文件系统起点；裁内核或调整分区 |
| `segments end ... past the XIP blob offset` | C3 boot 段长过了 `xip_flash_base`（默认 `0x4000`）；提高偏移 |
| `No more free space` | littlefs 镜像放不下用户程序；`[user] exclude` 或增大 `ramdisk_sectors` |
| `-Oz` 构建在 QEMU 里很慢 | `-Oz` 面向真实硬件；QEMU smoke 用默认 `-O2` |

## QEMU

| 现象 | 处理 |
|---|---|
| 没有 prompt | 看 `build/qemu.log`；确认 build 和 smoke 是同一个 target |
| `SMOKE TEST OK` 但有命令超时 | 加大 `-commandwait-ms`；`-Oz` 构建会明显变慢 |
| 端口占用 | 上一次 QEMU 没退；结束进程或换端口 |

## RP2040 / RP2350

| 现象 | 处理 |
|---|---|
| 没有 `RPI-RP2` / `RP2350` 盘 | 按住 BOOTSEL 再插线；换数据线；确认是 UF2 不是 ELF |
| 拖进去没反应 | UF2 family 不对；用对应 target 的 `.uf2` |
| Pico 2 冷启动偶发失败 | 见 `board/rpi-pico2/README.md` 和 `docs/PICO2-VS-ATK-BOOT.md`；确认 XOSC/BOOTSEL 条件 |
| 烧完没有串口 | Pico 2 的 USB CDC 和 UART0 是两路；选对端口 |

## ESP32-C3

| 现象 | 处理 |
|---|---|
| 找不到 `COMx` | 装 CH343 驱动；换线；确认不是只充电线 |
| 烧完没有 prompt | 用 `--full` 重刷；`--keep-fs` 可能保留了不匹配的文件系统 |
| `[ramdisk] image claims N blocks ... refusing` | 板上的超级块大于当前配置；`--full` 重刷，或换匹配的配置 |
| `--build` 烧的不是想要的 WiFi/BLE 配置 | `--build` 只构建默认配置；先手动 `tos build -config ...`，再 `flash.py --full`（不加 `--build`） |
| `df` 的 Total 比分区小 | 正常：出厂镜像会 grow；Total 是有效分区，不是镜像大小 |
| `flashinfo` 的 detected 和 configured 不同 | 检测值/配置上限不同；有效分区取较小者 |
| WiFi 版 `py` 起不来 | 任务区只有 176 KiB，128 KiB 窗口对齐不上；这是 RAM 限制 |

## 文件系统 / 运行时

| 现象 | 处理 |
|---|---|
| `df` 可用空间很小 | 出厂镜像 + 用户程序占满了；裁程序或增大镜像/分区 |
| 写到一半失败 | 检查 flash 擦除/写路径；`dd` 回归；C3 看 `cat /proc/lfs` |
| `exec: ... needs ... window` | 窗口碎片或总空间不够；减少并发任务、裁程序、调 `TOS_STACK/TOS_HEAP` |
| `crash` 后系统还在 | 正常：只杀当前任务；`ps` 看剩余任务 |
| 只读构建写失败 | `configs/rv32-fsro.conf` / `TOS_LFS_RO` 是故意的 |

## 配置优先级

`-target` 优先于 config 里的 `[build] target`；`-config` 优先于根目录 `tos.conf`（`TOS_CONFIG` 也可）。构建完看 `build/build-config.txt`，不要凭记忆判断用了哪份配置。

更多： [Issues](https://github.com/yafengabc/TinyOS/issues) · [`docs/OPEN-ITEMS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/OPEN-ITEMS.md) · [`docs/FILE-TRANSFER.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/FILE-TRANSFER.md)

---
事实来源：[`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md) · [`docs/OPEN-ITEMS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/OPEN-ITEMS.md)
相关：[构建与烧写](Build-and-Flash) · [文件系统](Filesystem)
