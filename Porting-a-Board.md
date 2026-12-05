# 移植新板

> **适用**：TinyOS v0.8.x（2026-12-05）
> **最近核对**：2026-12-05（补 `stack_area` / `PLAT_STACK_AREA` / `PLAT_WIN_ALIGN_BUDDY`）；流程自 v0.6 起未变

[中文](Porting-a-Board)

TinyOS 的移植目标是“**一块板子是一个目录**”，不是一套 SDK。新板通常需要：

1. `board/<name>/board.conf`
2. `board/<name>/layout.c`
3. `board/<name>/platform.c`
4. 链接脚本/启动桩（必要时）
5. 驱动和 `board_devs.c`
6. `internal/build` 的 target 项 + `targets/*.conf`
7. T0–T3 验证和验收记录

## 1. board.conf

板级事实都放这里，C 代码不要写死：

```ini
[board]
schema = 1
chip = <soc>
variant = <name>
# base = <other-board>       # 复用另一个板子的源码，只覆盖差异
peripherals = gpio, uart, usb, flash
fs_backing = flash          # flash | embedded | disk
ramdisk_sectors = 600       # 出厂 littlefs 镜像大小（512 B 扇区）
flash_bytes = 4m            # 总容量/配置上限
lfs_offset = 512k           # 文件系统起点
# xip_flash_base = 0x4000   # C3：代码在 flash 的偏移
# xip_map_base = 0           # C3：映射到 0x42000000 的 64 KiB 页
drivers = drivers/gpio/<soc>, drivers/serial/<soc>
features = pwm, spi, i2c

[window]
grain = 4k
stack = 4k
guard = 4k
# stack_area：用户区顶部的栈区初始大小（C3 / RP2040 / RP2350 都是 16k）。
# 设 0 表示旧路径（栈在窗口内 + HEAP_GUARD），QEMU virt/mps2 与 x86 用的就是这条。
stack_area = 16k

[user]
exclude = wifiscan,wificonn,ping,net,dhcp
```

关键规则：

- `flash_bytes` 是**上限**。如果 SoC 能在运行时检测实际容量，实现 `plat_flash_detected_bytes()`；有效文件系统按 `min(detected, configured)` 计算，永远不要越过检测到的末尾。
- `lfs_offset` 必须 4 KiB 对齐，并且给内核镜像留够空间；构建会检查内核是否越界。
- XIP 板子：`xip_map_base` 是 MMU 页基址（必须 64 KiB 对齐），`xip_flash_base` 是代码在 flash 的偏移，可以落在页内（C3 默认 `0x4000`）。两者不要混用。
- `[user] exclude` 是裁剪用户命令的第一手段；小 flash 板子必须用。

## 2. layout.c

`layout.c` 是链接期/运行期真正用的常量，必须和 `board.conf` 一致：

- `PLAT_KERNEL_BASE`、`PLAT_RAM_BASE/TOP`
- `PLAT_APP_BASE/MAX/GRAIN`
- `PLAT_STACK_BYTES`、`PLAT_HEAP_GUARD`
- `PLAT_STACK_AREA`（栈区初始大小；0 = 旧路径）、`PLAT_WIN_ALIGN_BUDDY`
  （NAPOT / ARMv7-M MPU 这类要求自然对齐的端口保留 buddy；TOR / PMSAv8 / 平坦端口设 0）
- `PLAT_LFS_LBA`、`PLAT_LFS_BLOCKS`（通常从 `TOS_LFS_OFFSET`/`TOS_LFS_BLOCKS` 推导）
- `PLAT_MAX_CPUS`

`board_config_check()` 会在启动时比较生成的 `board_config.h` 和这些常量；构建期的 `checkLayout` 也会检查，别只改一边。`layout_check()` 还会校验栈区：`PLAT_STACK_AREA` 必须是 16 KiB 步进的整数倍、`PLAT_APP_MAX` 必须落在 16 KiB 边界上、栈区 + 4 KiB 空洞 + 最小数据窗必须放得进用户区。

## 3. platform.c

实现 `kernel/platform.h` 的板级部分，按需：

- 控制台：`plat_console_init/putc/getchar/flush`，UART/USB CDC
- 定时器：`plat_timer_init`，1 kHz tick
- 块设备：`plat_block_read/write/erase/size/count`（flash/ATA/ramdisk）
- 中断/异常：trap 入口、MPU/PMP、上下文切换
- 早期初始化：时钟、看门狗、电源、flash 映射
- `reboot`、`plat_board_early`、`plat_board_init`

顺序很关键：`plat_board_init()` 在 `ramdisk_init()` 之前；C3 的 flash 容量检测必须在 ROM 改写芯片记录之前完成。

## 4. 链接脚本和启动

- `kernel.ld`：全 RAM 布局；`kernel-xip.ld`：代码在 flash 窗口、数据在 RAM。
- RP2040/RP2350 需要 256 字节 boot2 + UF2 packer；C3 需要 ESP image packer 和 XIP 映射；x86 需要 stage1/MBR。
- 新增镜像格式时，优先在 `internal/build` 里加 packer，不要在板级代码里手写偏移。

## 5. 驱动与设备表

- 驱动放 `drivers/<class>/<soc>/`，在 `board.conf` 的 `drivers` 里列出。
- `board_devs.c` 提供设备表（GPIO/ADC/PWM/SPI/I2C/面板/USB…），devfs 负责 `/dev/...` 节点。
- 只实现板上真实存在的外设；`peripherals` 和 `features` 是构建裁剪的依据。

## 6. target 与配置

- 在 `internal/build` 的 `Targets` 里加一项（名字、board、arch、march、cpus、heap、kstack）。
- 需要 release 镜像时加 `targets/<name>.conf`；本地用 `-target <name>`。
- `go run ./cmd/tos build all` 会遍历所有目标；构建失败会让整批失败。

## 7. flash 布局检查

- 内核结束 ≤ `lfs_offset`；C3 还要检查 boot 段结束 ≤ `xip_flash_base`。
- 出厂 fs 镜像 ≤ `flash_bytes - lfs_offset`。
- 小 flash 板（512 KiB / 1 MiB）先算三笔账：boot 区、内核、文件系统；再用 `[user] exclude` + `-Oz` 压镜像。RAM 往往比 flash 更紧。
- 不是所有 SoC 都有 XIP 页：nRF 直接寻址，RP 有 boot2，C3 有 64 KiB MMU 页。不要把 C3 的 `0x4000` 当成通用规则。

## 8. 验证

至少：

```sh
go run ./cmd/tos build all
go run ./cmd/tostest smoke -target rv32
go run ./cmd/tostest smoke -target arm
```

新板要有 T3：串口/控制台、`ls /bin`、用户程序、文件系统写读、fault 隔离、`df`。硬件证据按 [`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md) 记到 `docs/acceptance/`。

参考：

- [`docs/SMALL-BOARD-128K.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/SMALL-BOARD-128K.md)：小 flash/RAM 的布局取舍。
- [`docs/STACK-AREA-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/STACK-AREA-DESIGN.md)：栈区模型、保护视图、`PLAT_WIN_ALIGN_BUDDY` 的选择。
- [`docs/RESOURCE-BUDGET.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-BUDGET.md)：新板子定 heap / kstack / max_procs 的顺序。
- [`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md)：测试门槛和硬件政策。
- [`board/`](https://github.com/yafengabc/TinyOS/tree/main/board)：现有板子的最小实现。

---
事实来源：[`docs/PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md) · [`docs/STACK-AREA-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/STACK-AREA-DESIGN.md) · [`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md) · `kernel/process.c`
相关：[架构](Architecture) · [测试与验收](Testing-and-Acceptance) · [体积与内存](Resource-Usage) · [设计取舍](Design-Tradeoffs)
