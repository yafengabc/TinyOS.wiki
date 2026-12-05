# 构建与烧写

> **适用**：TinyOS v0.8.x（2026-12-05）
> **环境**：Windows PowerShell / Linux / macOS
> **最近核对**：2026-12-05（`accept33.py` 覆盖范围、优化等级三层、产物名）

> 只想体验或写用户程序？先看 [快速开始](Getting-Started) 和 [写程序](Writing-Programs)。这一页是编译整个镜像、烧写和 release。

## 构建

```sh
go run ./cmd/tos build -target rv32
go run ./cmd/tos build -target esp32c3-generic
go run ./cmd/tos build -config configs/esp32c3-wifi-ble.conf
go run ./cmd/tos build all
```

- `-target` 选板卡；`-config` 选特性/用户态裁剪/优化等级。
- `build all` 构建 18 个目标（含 QEMU/PC），其中 11 个是可烧录镜像。
- 发布镜像用 `-config configs/release.conf`（去掉启动追踪和诊断）。
- **优化等级有三层**：`TOS_OPT` 环境变量 > config 的 `[build] opt` > target 的 `opt` > 内置默认 `-O2`。
  当前 RP2350 八个镜像是 `-Os`（`user_opt = -O2`）、C3 是 `-Oz`、其余 `-O2`。`-Oz` 的 RV32 代码在
  QEMU TCG 上慢约 100 倍，所以 QEMU 目标保持 `-O2`；实际用了哪一层看 `build/build-config.txt`。

## 产物

| 文件 | 用途 |
|---|---|
| `build/kernel-<target>.elf` | 调试/反汇编 |
| `build/tinyos-<target>.uf2` | RP2040 / RP2350，拖到 BOOTSEL 盘 |
| `build/tinyos-<target>.bin` | C3 内核（烧到 `0x0`） |
| `build/tinyos-<target>-full.bin` | C3 内核 + 文件系统（一次烧到 `0x0`） |
| `build/tinyos-ramdisk-<target>.bin` | littlefs 镜像（单独烧到分区偏移） |
| `build/build-config.txt` | 本次构建的 target/features/参数 |

## QEMU

```sh
go run ./cmd/tos build -target rv32
go run ./cmd/tostest smoke -target rv32
go run ./cmd/tos run -target rv32
python scripts/soak.py --cycles 3 --targets rv32,rv32smp,arm
```

`tostest smoke` 会自动启动 QEMU、跑一组命令并检查输出；`tos run` 给你交互 shell。日志默认在 `build/qemu.log`。

## RP2040 / RP2350

```sh
go run ./cmd/tos build -target rpi-pico2
```

1. 按住 BOOTSEL，插 USB；
2. 把 `build/tinyos-rpi-pico2.uf2` 复制到出现的 `RP2350` 盘；
3. 板子自动重启，串口/USB CDC 出现 `tos> `。

Pico 用 `rpi-pico`，Pico 2 还有 `-smp`、`-rv32`、`-rv32-smp` 三个变体。ATK 的 UF2 同理。
`scripts/rp2350/accept33.py` 支持全部 8 张 RP2350 镜像（ATK 四张 + Pico 2 四张），
按 `--image` 决定期望值（`cpus` / `rv` / `df`）；Pico 2 的心跳脚本：

```sh
python scripts/rp2350/pico2_heartbeat.py --target rpi-pico2-smp
# 或烧写 + 心跳一步：
python scripts/rp2350/flash_heartbeat.py --uf2 build/tinyos-rpi-pico2-smp.uf2 -p COM19 --target rpi-pico2-smp
```

## ESP32-C3

C3 烧写目前推荐 **esptool**（成熟、跨平台）：

```sh
python -m pip install esptool pyserial
```

一条龙脚本（自动进下载模式、烧完复位、抓 banner）：

```sh
python scripts/esp-c3/flash.py --build -p COM4      # 构建默认配置 + 分体烧写
python scripts/esp-c3/flash.py --full -p COM4       # 合体镜像，一次写 0x0
python scripts/esp-c3/flash.py --keep-fs -p COM4    # 只更新内核
```

Linux 把 `COM4` 换成 `/dev/ttyACM0`，并确认用户在 `dialout` 组。

> 单文件 Go 烧写工具还没有；如果做，会单独发布，届时这一节并列两种方式。

关键区别：

- `--full` 会重写文件系统；分区偏移或文件系统布局改过之后，第一次必须用它。
- `--keep-fs` 只更新内核，保留板上的用户程序；只有确认 ramdisk 没变时才能用。
- `--build` 只会构建**默认** `esp32c3-generic`。要烧 WiFi/BLE 配置，先手动构建，再运行 `flash.py --full`（不加 `--build`）。

手工 esptool（等价于脚本的默认路径）：

```sh
esptool.py --chip esp32c3 write-flash 0x0     build/tinyos-esp32c3-generic.bin
esptool.py --chip esp32c3 write-flash 0x80000 build/tinyos-ramdisk-esp32c3-generic.bin
# 或一次写完
esptool.py --chip esp32c3 write-flash 0x0     build/tinyos-esp32c3-generic-full.bin
```

烧完确认：

```text
flashinfo
df
uptime
```

`flashinfo` 显示检测到的 flash、配置上限、分区偏移和块数；`df` 显示有效文件系统大小。C3 验收/soak：

```sh
python scripts/esp-c3/accept.py -p COM4
python scripts/esp-c3/soak.py -p COM4 --cycles 20
```

## 发布镜像

每次 release 带 11 个可烧录镜像和每个目标的 sidecar：

- `tinyos-<target>.uf2` / `tinyos-esp32c3-generic*.bin`
- `tinyos-<target>.flash.txt`：写到哪个地址/怎么烧
- `tinyos-<target>.build-config.txt`：这份镜像的构建配置

从 [Releases](https://github.com/yafengabc/TinyOS/releases) 下载；CI 矩阵和盲区见 [CI 文档](https://github.com/yafengabc/TinyOS/blob/main/docs/CI.md)。

## 常见错误

| 现象 | 原因/处理 |
|---|---|
| `kernel image ... overruns lfs_offset` | 内核长过了文件系统起点；换更大的分区或裁内核 |
| `segments end ... past the XIP blob offset` | C3 boot 段长过了 `0x4000`；提高 XIP 偏移 |
| `No more free space` | littlefs 镜像太小；排除用户程序或增大 `ramdisk_sectors` |
| `[ramdisk] image claims N blocks ... refusing` | 板上的文件系统大于当前配置；用 `--full` 重刷，或恢复匹配的配置 |
| 烧完没有 prompt | 串口/端口不对、BOOTSEL 没进、或 `--keep-fs` 用了不匹配的文件系统 |

更多见 [Issues](https://github.com/yafengabc/TinyOS/issues) 和 [测试文档](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md)。

---
事实来源：[`README.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/README.zh-CN.md) · [`docs/GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md) · [`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md) · [`internal/build/build.go`](https://github.com/yafengabc/TinyOS/blob/main/internal/build/build.go)
相关：[板卡总表](Boards) · [快速开始](Getting-Started) · [故障排查](Troubleshooting) · [发布与 CI](Releases-and-CI)
