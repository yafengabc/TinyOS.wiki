# 文件系统

> **适用**：TinyOS v0.8.x（2026-12-05）
> **环境**：所有目标；C3 / Pico 2 已实机验证
> **最近核对**：2026-12-05（分区布局自 v0.6 起未变；内核镜像大小见 [体积与内存](Resource-Usage)）

[中文](Filesystem)

TinyOS 用 **littlefs 2.x**。块大小 4 KiB，文件和目录都是普通 littlefs 对象；shell 的 `ls`、`cat`、`echo >`、`rm`、`edit`，以及 C 程序的 `open/read/write` 都走同一层。

## 分区与出厂镜像

| 板子 | 分区起点 | 分区大小 | 块数 | 随镜像发布 |
|---|---:|---:|---:|---:|
| ESP32-C3 | `0x80000` | 3.5 MiB | 896 | 300 KiB |
| Pico (RP2040) | `0x80000` | 1.5 MiB | 384 | 300 KiB |
| Pico 2 (RP2350) | `0x80000` | 7.5 MiB | 1920 | 352 KiB |
| ATK-DNRP2350AM | `0x80000` | 3.5 MiB | 896 | 300 KiB |
| QEMU virt | 内嵌 | 512 KiB | 128 | 512 KiB（不 grow） |

分区起点和 flash 总容量是 board.conf 的板级事实（`lfs_offset`、`flash_bytes`）；内核不写死 512 KiB。C3 的 XIP 代码从 `0x4000` 开始，文件系统仍在 `0x80000`，两者不重叠。

## 首启 grow

出厂的 littlefs 镜像只包含当前镜像需要的文件，远小于分区。首次挂载时：

1. `cfg.block_count = 0`：littlefs 从镜像的超级块读取大小；
2. 内核检查超级块块数是否大于有效分区（`plat_lfs_blocks()`）。大于则打印
   `[ramdisk] image claims N blocks, device has M; refusing` 并拒绝挂载，不写一个字节；
3. 小于或等于则 `lfs_fs_grow()` 把超级块扩到有效分区大小；已经相等时是 no-op。

有效分区 = `min(检测到的 flash, board.conf 的 flash_bytes) - lfs_offset`，按 4 KiB 取整。C3 从 ROM 的 JEDEC 记录读实际容量，所以 8 MiB 的配置放在 4 MiB 器件上只会得到 4 MiB 的分区，不会越过芯片末尾。

> 改过分区起点或文件系统布局后，第一次必须用 `--full` 重刷；只刷内核的 `--keep-fs` 会和旧超级块对不上。

## 查看

```text
df
cat /proc/flash
flashinfo
```

- `df`：有效文件系统总大小、已用、可用、百分比。
- `/proc/flash`：检测到的容量、配置上限、分区偏移、有效块数。
- `flashinfo`：把 `/proc/flash` 打印出来的用户程序。

C3 实机示例（4 MiB 器件、512 KiB 偏移）：

```text
detected     4194304 bytes
configured   4194304 bytes
lfs_offset    524288 bytes
lfs_blocks       896

littlefs             3670016    307200   3362816        8%
```

## 读写和测试

```text
echo hello > /f
cat /f
rm /f
dd of=/big.bin bs=4096 count=80
dd if=/big.bin
```

`dd` 写的是可校验图案；`dd if=` 会逐字节读回比对。扩容后的尾块、擦除路径和块缓存都靠它回归。`edit` 是全屏编辑器（`^S` 保存，`^X` 退出）。

在桌面上改板上的文件用 [tosstudio](Tosstudio)：`Save`/`Get` 走 `xfer put/get`，`F5/F6/F7` 调板上的 `csc`/`rvm`/`rcc`；也可以直接用 `tosput` 上传 `.tos`。

C 侧接口：

```c
int fd = open("/f", O_RDWR | O_CREAT);
write(fd, "hello", 5);
close(fd);
```

完整 API 在 [`user/lib.h`](https://github.com/yafengabc/TinyOS/blob/main/user/lib.h)。

## 构建镜像

`tos build` 会把 `files/` 和目标用户程序打包成 littlefs 镜像：

- `ramdisk_sectors`：出厂镜像的 512 字节扇区数（例如 C3/Pico 600 = 300 KiB，Pico 2 704 = 352 KiB）；
- `[user] exclude`：裁掉不需要的命令，给文件系统留空间；
- `mklfs` 用和内核相同的 littlefs 生成镜像，并校验读回。

镜像大小不是分区大小；`df` 的 Total 是分区，不是 `ramdisk_sectors * 512`。

## 只读与恢复

- `TOS_LFS_RO` / `configs/rv32-fsro.conf`：挂载只读，写/删失败；用于验证只读构建。
- 文件系统损坏或超级块不匹配：用 `flash.py --full` 重刷（会重写文件系统），或 QEMU 下删掉 `build/tinyos-ramdisk-*` 重新构建。
- `No more free space`：出厂镜像放不下当前用户程序；排除程序或增大 `ramdisk_sectors`（同时确认分区够大）。

设计细节（块设备三层、grow 的空闲判定、擦除路径）见 [`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md) 的 SPI flash 一节和 [`docs/GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md) 的文件系统章节。

---
事实来源：[`kernel/ramdisk.c`](https://github.com/yafengabc/TinyOS/blob/main/kernel/ramdisk.c) · [`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md) · [`docs/GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md)
相关：[构建与烧写](Build-and-Flash) · [故障排查](Troubleshooting) · [体积与内存](Resource-Usage) · [设计取舍](Design-Tradeoffs)
