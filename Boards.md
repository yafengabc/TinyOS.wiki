# 板卡总表

> **适用**：TinyOS v0.8.x（2026-12-05）
> **最近核对**：2026-12-05，C3 默认配置、RP2040 T3 政策、任务区数字

TinyOS 用同一套内核和用户态支持多个目标。完整目标名以 `internal/build` 的 `Targets` 为准；下面是常用的板卡分组。内核大小、分区、RAM/窗口和理论下限见 [体积与内存](Resource-Usage)。

| 目标 | 板卡 | CPU | RAM | Flash | 状态 |
|---|---|---|---|---:|---|
| `rpi-pico`, `rpi-pico-smp` | Raspberry Pi Pico | 2× Cortex-M0+ | 264 KiB | 2 MiB | 实机 |
| `rpi-pico2`, `rpi-pico2-smp`, `rpi-pico2-rv32`, `rpi-pico2-rv32-smp` | Raspberry Pi Pico 2 | Cortex-M33 / Hazard3 | 520 KiB | 8 MiB | 实机，**RP2350 硬件门槛** |
| `atk-dnr2350am`, `-smp`, `-rv32`, `-rv32-smp` | ATK-DNRP2350AM | Cortex-M33 / Hazard3 | 520 KiB | 4 MiB | 参考板 |
| `esp32c3-generic` | ESP32-C3 devkit | RV32IMC | 400 KiB | 4 MiB | 实机（WiFi 需 blob + `configs/esp32c3-wifi.conf`） |
| `rv32`, `rv32smp`, `rv32nc` | QEMU virt | RV32IMC / RV32IM | 256 KiB heap | — | CI smoke + soak |
| `arm` | QEMU mps2-an385 | Cortex-M3 | — | — | CI smoke |
| `x86` | PC / QEMU | i386 | — | 磁盘镜像 | 本地 |

## 怎么选

- **没有板子**：先跑 `rv32`；它和真实目标共用内核，只是设备层是 QEMU。
- **要 WiFi / USB**：ESP32-C3。
- **RP2040**：Pico；**RP2350**：Pico 2（ARM 或 Hazard3，单核/SMP 四个目标）。
- **参考硬件/面板**：ATK-DNRP2350AM。
- **看 SMP**：`rpi-pico-smp`、`rpi-pico2-smp`、`rpi-pico2-rv32-smp`、`atk-*-smp`、`rv32smp`。

## QEMU / PC

```sh
go run ./cmd/tos build -target rv32
go run ./cmd/tostest smoke -target rv32
python scripts/soak.py --cycles 3 --targets rv32,rv32smp,arm
```

- 没有 flash 分区，文件系统内嵌在镜像里。
- `rv32nc` 是同一块板子的 RV32IM（无压缩指令）对照。
- `x86` 目前只在本地跑，发布镜像不含它；见 [OPEN-ITEMS](https://github.com/yafengabc/TinyOS/blob/main/docs/OPEN-ITEMS.md)。

## Raspberry Pi Pico（RP2040）

- 2 MiB flash，264 KiB RAM；UF2 烧写，boot2 占 flash 前 256 B。
- 文件系统从 `0x80000` 开始，分区 1.5 MiB（384 块）；出厂镜像 300 KiB，首次挂载 grow 到分区末尾。
- 目标：`rpi-pico`、`rpi-pico-smp`。

```sh
go run ./cmd/tos build -target rpi-pico
# 按住 BOOTSEL 插 USB，复制 build/tinyos-rpi-pico.uf2 到 RPI-RP2 盘
```

RP2040 不是关闭 issue 的硬性门槛，但**已回到 T3 矩阵**（2026-11-23）：改 `arch/arm`、board、驱动、
内核、控制台或共享头必须跑 `scripts/rp2040/accept.py`，且**走板载 USB CDC**（`2e8a:000a`）——
UART0 路径不覆盖 USB 路径。详细说明见 [贡献指南](Contributing) 与
[TESTING](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md)。

## Raspberry Pi Pico 2（RP2350）

- 8 MiB flash，520 KiB RAM；四个目标：`rpi-pico2`、`rpi-pico2-smp`、`rpi-pico2-rv32`、`rpi-pico2-rv32-smp`。
- 文件系统从 `0x80000` 开始，分区 7.5 MiB（1920 块）；出厂镜像 352 KiB，首次挂载 grow。
- **RP2350 的硬件门槛**：ARM 与 RV32 的 SMP 镜像都要过。
- 冷启动、XOSC、BOOTSEL 的注意事项见 [Pico 2 文档](https://github.com/yafengabc/TinyOS/blob/main/board/rpi-pico2/README.md)。

```sh
go run ./cmd/tos build -target rpi-pico2
# 按住 BOOTSEL 插 USB，复制 build/tinyos-rpi-pico2.uf2 到 RP2350 盘
```

## ATK-DNRP2350AM

- 4 MiB flash，520 KiB RAM；四个目标（ARM/RV32 × 单核/SMP）。
- 文件系统从 `0x80000` 开始，3.5 MiB（896 块）；带 ST7789 面板和 PIO 外设。
- 参考板，不是当前 RP2350 的验收门槛；细节见 [ATK 文档](https://github.com/yafengabc/TinyOS/blob/main/docs/BOARD-ATK-DNRP2350AM.md)。

```sh
go run ./cmd/tos build -target atk-dnr2350am
```

## ESP32-C3

- 4 MiB flash，400 KiB RAM；单目标 `esp32c3-generic`。
- XIP 代码从 flash `0x4000` 开始（默认，2026-11-19 起），映射在同一 64 KiB MMU 页；文件系统从 `0x80000` 开始，3.5 MiB（896 块）。
- 支持 UART0 和 USB-Serial/JTAG 双控制台、WiFi（需要 `drivers/wifi/esp32c3/lib` 的 blob）。
- 容量检测：`flashinfo` / `cat /proc/flash` 显示检测到的 flash、配置上限、分区偏移和块数；`df` 显示有效文件系统大小。
- BLE 尚未实现；`configs/esp32c3-wifi-ble.conf` 是给它预留空间的 `-Oz` 版本。
- **默认镜像（v0.8.x）**：`heap = 15k`、`max_procs = 8`、`kstack = 8k`、`opt = -Oz`、`pin_devs = 28`；
  任务区 **320 KiB**（数据窗可用 300 KiB = 75 个 4 KiB grain）。15 KiB 这个数是按 `__app_base`
  的 16 KiB 对齐边界定的，不是按峰值（峰值实测 7.8 KiB）——详见 [体积与内存](Resource-Usage) §1.4。
- 可选配置（都不是默认）：`configs/esp32c3-16k.conf`（16 KiB 堆 + 16 槽，任务区 304 KiB）、
  `configs/esp32c3-8k.conf`（8 KiB 堆 + 8 KiB 内核栈 + 18 槽）、`configs/esp32c3.conf`（只裁 WiFi 命令）。
  **不要用这些值跑 WiFi**：blob 的 malloc 走 `wifi_shim.c` → `kmalloc()`，WiFi 配置固定 `heap = 80k`、
  `kstack = 16k`。

```sh
go run ./cmd/tos build -target esp32c3-generic
python scripts/esp-c3/flash.py --full --build -p COM4
```

> WiFi/BLE 配置要先手动 build，再 `flash.py --full`（不要加 `--build`）。`--full` 会重写文件系统；只更新内核用 `--keep-fs`。

## 构建配置

每个镜像的目标、特性和构建参数都写在：

- 本地：`build/build-config.txt`
- release：`tinyos-<target>.build-config.txt`

两者对不上时，以实际镜像的 sidecar 为准。发布镜像与烧写说明见 [构建与烧写](Build-and-Flash)。

---
事实来源：[`README.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/README.zh-CN.md) · [`targets/*.conf`](https://github.com/yafengabc/TinyOS/tree/main/targets) · [`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md) · [`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md)
相关：[快速开始](Getting-Started) · [构建与烧写](Build-and-Flash) · [体积与内存](Resource-Usage) · [设计取舍](Design-Tradeoffs)
