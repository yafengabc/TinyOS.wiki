# 快速开始

> **适用**：TinyOS v0.8.x（2026-12-05）
> **最近核对**：2026-12-05（工具名 `goc32` → `toscc`、各模块 Go 版本、镜像默认配置）；流程自 v0.6 起未变

先选你想做的事：

| 你想做什么 | 需要 |
|---|---|
| **只想看看** | 一个 release 镜像 + `rv32emu`（CI 工具包）；不需要板子、Go、QEMU |
| **写用户程序** | `toscc`（`goc32/` 树）+ `tosput`；不需要 clang、QEMU |
| **在桌面上编辑板上的 C** | [tosstudio](Tosstudio) + 带 `rir` 的镜像；不需要 clang/Go |
| **写脚本（板上编译）** | 带 `rir` 的镜像；不需要 clang、Go、QEMU，也不用重烧 |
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
```

这条路**不需要 Go/Go 工具链、clang、QEMU 或板子**（前提是 `rv32emu` 用预编译版）。

## 2. 写用户程序：toscc

只改用户态程序时，不需要 clang，也不需要 QEMU。

拿 `toscc`（命令名是 `toscc`，树与 Go 模块仍叫 `goc32/`）：

- 从 CI/Release 的 `tinyos-tools-*` / `tinyos-sdk-*` 工具包里取 `toscc`；
- 或从树内构建一次（Go 1.25+，`goc32/go.mod` 声明 `go 1.25.0`）：

  ```sh
  cd goc32
  bash build.sh                          # -> goc32/bin/toscc.exe（Windows 用 .\build.ps1）
  ```

编译（`-target` 默认 `rv32`；可选 `rv32` / `esp32c3` / `rv32nc` / `arm` / `rp2040` / `rp2350`）：

```sh
toscc user/hello.c -target esp32c3 -o build/hello.tos
```

上传到板子：

```sh
tools/tosput/tosput.exe COM4 build/hello.tos /bin/hello
```

Linux/macOS 没有现成 `tosput` 时：

```sh
cd tools/tosput
go build -o tosput .
./tosput /dev/ttyACM0 ../../build/hello.tos /bin/hello
```

然后在板子上运行 `hello`。这条路不需要 clang、QEMU 或完整镜像构建；`toscc` 直接生成 littlefs 里的 **LZ4TOS** 容器，`tosput` 走控制台协议上传。

> RP2040 / Pico 2 的原生 USB CDC 需要 DTR 置位；0.6.0 的 `tosput` 为兼容 C3 保持低 DTR，CDC 上传请走 UART0，或用 tosstudio 的 **Save/Get**（v0.1.1 起自动识别 `2e8a`）。

> RV32EMU 没有串口上传通道；想在模拟器里跑新程序，需要把 `.tos` 放进镜像重新构建（见第 4 节）。

## 2b. 在桌面上：tosstudio

不想敲命令时，用 [tosstudio](Tosstudio)：

1. 打开板上的 `.c`（或新建）；
2. **F5** 调板上的 `csc`，错误按 **F4** 跳转；
3. **F6** 用 `rvm` 解释执行，**F7** 用 `rcc` 生成原生码并运行；
4. **Save** / **Get** 用 `xfer put/get` 在板子和 PC 之间传文件。

镜像只要带 `rir`（v0.8.x 的发布镜像默认带 `csc`/`rvm`/`rcc`）和 `xfer` 即可；不需要在宿主装 clang 或 Go。下载见 [tosstudio Releases](https://github.com/yafengabc/tosstudio/releases)。

## 3. 写脚本：板上 csc（不需要宿主编译器）

TinyOS 自带一条 **C 语法脚本**工具链，而且三件套可以整个住在板子上：

- `csc`：脚本 → RIR2（寄存器 IR，`spec/rir2.md`）
- `rvm`：直接解释 RIR2
- `rcc`：RIR2 → 原生 ELF（LZ4TOS）

板级镜像默认把三件套装进 `/bin`（board.conf 的 `rir` feature），三件套压缩后合计
约 63 KiB；只有 PVM/legacy 配置显式设 `rir = false`。`csc` 的数据窗 ≥ 88 KiB
（2026-11-25 实测 span）+ 16 KiB 栈窗，一次只能跑一个。仓库里现成的：

```text
configs/esp32c3-rir.conf          ESP32-C3
configs/rpi-pico-rir.conf         RP2040
configs/rpi-pico2-rir.conf        Pico 2 Cortex-M33
configs/rpi-pico2-rv32-rir.conf   Pico 2 Hazard3 RV32
configs/rv32-rir.conf / arm-rir.conf   QEMU
```

上板后在 `tos>` 里：

```text
tosput COM4 hello.c /hello.c    # 从宿主传；没有 tosput 就用下面两行
wfile /hello.c                  # 在板上建一个空文件
edit /hello.c                   # 输入脚本；^S 保存，^X 退出

csc /hello.c /hello.rir
rvm /hello.rir                  # 先解释执行，改一行就能看结果
rcc /hello.rir /bin/hello
hello                           # 原生码，比 rvm 快 4–18×
```

一条覆盖测试（脚本在镜像的 `/tests/cover.c`，走完 csc → rvm → rcc → 原生，并和
`tests/onboard/cover.expected` 比对）：

```sh
python scripts/rvm-cover.py          # QEMU rv32；--target arm 走 mps2
```

这就是它相对“宿主编译、只上传二进制”的优势：**板子自己就是开发机**——改脚本不用重新构建/烧写整个镜像，也不需要 clang 或 Go；C 语法、无 GC、时序相对固定。三个工具不会同时驻留（`csc` 数据窗 ≥ 88 KiB、`rcc` 约 76 KiB、`rvm` 约 28 KiB，各再加自己的栈窗），它们放在 littlefs 里，由 shell 一次跑一个。

> 板级镜像默认带 `csc`/`rvm`/`rcc`；PVM 兼容镜像（`configs/pvm.conf`）显式
> `rir = false`。三件套约 63 KiB，flash 不是瓶颈；`csc` 一次只能跑一个。
> 只想在宿主上生成 `.tos` 再传进去，见第 2 节的 `toscc` 路线。

## 4. 编译/定制整个镜像

需要：

| 依赖 | 用途 |
|---|---|
| Go（根 `go.mod` 声明 `go 1.21`） | `tos`、测试工具 |
| clang + ld.lld | 编译内核和用户态 |
| Python + esptool | 只在烧 C3 时需要 |

> `goc32/`（`toscc`）要 Go 1.25+，`rv32emu/` 要 Go 1.27；只有编译/定制整个镜像时用根模块。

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

## 5. 上真机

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
- **没有 clang 能写程序吗？** 能，用户程序用 `toscc`；只有编译/定制整个镜像才需要 clang。
- **没有 clang/Go 能写脚本吗？** 能，带 `rir` 的镜像里 `csc`/`rvm`/`rcc` 都在板上，改完脚本直接在板上编译、解释或生成原生码（第 3 节）。
- **换程序必须重烧镜像吗？** 不必：`.tos` 用 `tosput` 传（第 2 节）；板上写的脚本用 `csc`/`rcc` 直接生成（第 3 节）。
- **C3 不想装 Python？** 目前只能先接受 esptool；Go 烧写工具是后续工作。
- **模拟器没有 prompt？** 确认 `-flashimg` 指向的是 `-full.bin`，不是只有内核的 `-bin`。

更多见 [故障排查](Troubleshooting) 和 [Issues](https://github.com/yafengabc/TinyOS/issues)。

---
事实来源：[`README.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/README.zh-CN.md) · [`docs/GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md) · [`goc32/README.md`](https://github.com/yafengabc/TinyOS/blob/main/goc32/README.md) · [`rv32emu/README.md`](https://github.com/yafengabc/TinyOS/blob/main/rv32emu/README.md)
下一步：[板卡总表](Boards) · [写程序](Writing-Programs) · [构建与烧写](Build-and-Flash) · [设计取舍](Design-Tradeoffs) · [文档地图](Docs-Map)
