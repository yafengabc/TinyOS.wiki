# 快速开始

> **适用**：TinyOS v0.4.x（2026-11-19）
> **最近验证**：2026-11-19，RV32EMU（Go）直接启动 C3 合体镜像

> 英文版待中文定稿后统一翻译。

先选你想做的事：

| 你想做什么 | 需要 |
|---|---|
| **只想看看** | 一个 release 镜像 + `rv32emu`（CI 工具包）；不需要板子、Go、QEMU |
| **写用户程序** | `goc32` + `tosput`；不需要 clang、QEMU |
| **编译/定制整个镜像** | Go + clang + ld.lld；QEMU 只用于回归 |
| **烧 ESP32-C3** | Python + esptool（当前方案） |

## 1. 只想看看：RV32EMU（Go） + C3 镜像

不需要板子，也不需要 QEMU。下载 release 里的 C3 合体镜像：

```text
https://github.com/yafengabc/TinyOS/releases/latest/download/tinyos-esp32c3-generic-full.bin
```

再拿一个 `rv32emu`：

- 从 CI/Release 的 `tinyos-tools-windows-amd64.zip` 或
  `tinyos-tools-linux-amd64.tar.gz` 里取；
- 没有工具包就构建一次（Go 1.27；`rv32emu` 已经在树内）：

  ```sh
  cd rv32emu
  go build -o ../build/rv32emu.exe .    # Windows
  # Linux/macOS: go build -o ../build/rv32emu .
  ```

运行：

```sh
build/rv32emu.exe -flashimg tinyos-esp32c3-generic-full.bin
```

Linux/macOS 把 `.exe` 去掉。它会直接启动 C3 的 kernel + littlefs，进 `tos>`：

```text
[flash] image 831488 bytes
[image] no partition table: booting the app at 0x0 directly
[xip] mmu[0]=0 want 0, window: e9 3 2 20
TinyOS shell (pid 1).
tos>
```

可以试：

```text
ls
cat readme.txt
df
uptime
free
py demo.py
```

这条路**不需要 Go/Go 工具链、clang、QEMU 或板子**（前提是 `rv32emu` 用预编译版）。

## 2. 写用户程序：goc32

只改用户态程序时，不需要 clang，也不需要 QEMU。

拿 `goc32`：

- 从 CI/Release 的 `tinyos-tools-*` 工具包里取 `goc32`；
- 或从树内构建一次（Go 1.25+）：

  ```sh
  cd goc32
  go build -o ../build/goc32.exe .    # Windows
  # Linux/macOS: go build -o ../build/goc32 .
  ```

编译：

```sh
goc32 -target esp32c3 -o build/hello.tos user/hello.c
```

上传到板子：

```sh
tools/tosput/tosput-cli.exe COM4 build/hello.tos /bin/hello
```

Linux/macOS 没有现成 `tosput-cli` 时：

```sh
cd tools/tosput
go build -o tosput-cli .
./tosput-cli /dev/ttyACM0 ../../build/hello.tos /bin/hello
```

然后在板子上运行 `hello`。这条路不需要 clang、QEMU 或完整镜像构建；`goc32` 直接生成 littlefs 里的 **LZ4TOS** 容器，`tosput-cli` 走控制台协议上传。

> RV32EMU 没有串口上传通道；想在模拟器里跑新程序，需要把 `.tos` 放进镜像重新构建（见第 3 节）。

## 3. 编译/定制整个镜像

需要：

| 依赖 | 用途 |
|---|---|
| Go 1.22+ | `tos`、测试工具 |
| clang + ld.lld | 编译内核和用户态 |
| Python + esptool | 只在烧 C3 时需要 |

```sh
go run ./cmd/tos build -target rv32
go run ./cmd/tos build -target esp32c3-generic
go run ./cmd/tos build all
```

QEMU 是可选的开发/回归工具，不是使用 TinyOS 的前提：

```sh
go run ./cmd/tostest smoke -target rv32
```

真正上板、烧写和 release 镜像见 [构建与烧写](Build-and-Flash)。

## 4. 上真机

### RP2040 / RP2350

```sh
go run ./cmd/tos build -target rpi-pico2
```

按住 BOOTSEL、插 USB，把 `build/tinyos-rpi-pico2.uf2` 复制到 `RP2350` 盘。Pico 用 `rpi-pico`，其他变体见 [板卡总表](Boards)。

### ESP32-C3

目前推荐 **esptool**（成熟、跨平台、文档多）：

```sh
python -m pip install esptool pyserial
python scripts/esp-c3/flash.py --full --build -p COM4
```

Linux 把 `COM4` 换成 `/dev/ttyACM0`，并确认用户在 `dialout` 组。`--full` 同时写内核和文件系统；只更新内核用 `--keep-fs`。

手工 esptool 等价于：

```sh
python -m esptool --chip esp32c3 -p COM4 -b 460800 write-flash 0x0 build/tinyos-esp32c3-generic-full.bin
```

> 用 WiFi/BLE 配置时，先 `go run ./cmd/tos build -config configs/...`，再 `python scripts/esp-c3/flash.py --full -p COM4`（不要加 `--build`，它只构建默认配置）。
>
> 单文件 Go 烧写工具还没有；如果做，会单独发布，届时这一节会并列两种方式。

## 常见问题

- **没有 Go 能玩吗？** 能，用预编译的 `rv32emu` + release 镜像。
- **没有 QEMU 能玩吗？** 能；QEMU 只用于开发和回归。
- **没有 clang 能写程序吗？** 能，用户程序用 `goc32`；只有编译/定制整个镜像才需要 clang。
- **C3 不想装 Python？** 目前只能先接受 esptool；Go 烧写工具是后续工作。
- **模拟器没有 prompt？** 确认 `-flashimg` 指向的是 `-full.bin`，不是只有内核的 `-bin`。

更多见 [故障排查](Troubleshooting) 和 [Issues](https://github.com/yafengabc/TinyOS/issues)。

---
事实来源：[`README.md`](https://github.com/yafengabc/TinyOS/blob/main/README.md) · [`docs/GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md) · [`rv32emu/README.md`](https://github.com/yafengabc/TinyOS/blob/main/rv32emu/README.md)
下一步：[板卡总表](Boards) · [写程序](Writing-Programs) · [构建与烧写](Build-and-Flash)
