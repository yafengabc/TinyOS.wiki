# 快速开始

> **适用**：TinyOS v0.4.x（2026-11-19）
> **环境**：Windows / Linux / macOS；先在 QEMU 里跑，不需要板子
> **最近验证**：2026-11-19，rv32 smoke

> 英文版待中文定稿后统一翻译。

## 准备

| 依赖 | 用途 | 检查 |
|---|---|---|
| Go 1.22+ | 构建、测试工具 | `go version` |
| clang + ld.lld | 编译内核和用户态 | `clang --version` |
| QEMU | rv32 / arm 目标 | `qemu-system-riscv32 --version` |
| Python 3 + pyserial | C3 烧写脚本 | `python --version` |
| Zig（可选） | 交叉工具链之一 | `zig version` |

Windows 推荐 MSYS2：安装 `mingw-w64-ucrt-x86_64-clang`、`lld`、`qemu`，把 `C:\msys64\ucrt64\bin` 加进 `PATH`。

## 克隆并构建

```sh
git clone https://github.com/yafengabc/TinyOS.git
cd TinyOS
go run ./cmd/tos build -target rv32
```

## 跑 QEMU

自动跑一组命令并检查输出：

```sh
go run ./cmd/tostest smoke -target rv32
```

手动进 shell：

```sh
go run ./cmd/tos run -target rv32
```

看到 `tos> ` 后可以试：

```text
ls
cat readme.txt
ps
free
df
echo hi > /f
cat /f | wc
deep 3
prot stack
py demo.py
```

`QEMU` 的串口日志默认写到 `build/qemu.log`；没有 prompt 时先看它。

## 上板

### RP2040 / RP2350

```sh
go run ./cmd/tos build -target rpi-pico2
```

按住 BOOTSEL、插 USB，把 `build/tinyos-rpi-pico2.uf2` 复制到出现的 `RP2350` 盘。Pico 2 有四个目标，详见 [板卡总表](Boards)。

### ESP32-C3

```sh
go run ./cmd/tos build -target esp32c3-generic
python scripts/esp-c3/flash.py --full --build -p COM4
```

Linux 把 `COM4` 换成 `/dev/ttyACM0`。`--full` 会同时写内核和文件系统；只想更新内核时用 `--keep-fs`。

> 用 WiFi/BLE 配置时，先手动 `go run ./cmd/tos build -config configs/...`，再运行 `python scripts/esp-c3/flash.py --full -p COM4`（不要加 `--build`，它只会构建默认配置）。

## 常见问题

- `clang: not found` / `ld.lld: not found`：工具链不在 `PATH`。
- QEMU 没有 prompt：确认 `-target` 和 `go run ./cmd/tostest smoke` 用的是同一个目标；看 `build/qemu.log`。
- C3 找不到串口：装 CH343 驱动，确认端口；Windows 是 `COMx`。
- RP 没有 U 盘：确认按住 BOOTSEL 再插线，或换一根数据线。

更多见 [Issues](https://github.com/yafengabc/TinyOS/issues)。

---
事实来源：[`README.md`](https://github.com/yafengabc/TinyOS/blob/main/README.md) · [`docs/GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md)
下一步：[板卡总表](Boards) · [构建与烧写](Build-and-Flash)
