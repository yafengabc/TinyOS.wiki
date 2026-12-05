# WiFi 与网络

> **适用**：ESP32-C3（`esp32c3-generic`）
> **最近核对**：2026-12-05（任务区数字与 WiFi 配置的 heap/kstack）；功能自 2026-11-19 实机验证后未变

[中文](Networking-WiFi)

C3 的 WiFi 是 ESP32-C3 SoC 自带的，TinyOS 用 Espressif 的预编译 blob（`libnet80211` / `libpp` / `libphy` / `libcoexist`）加上树内的小型 supplicant 和 IPv4/DHCP/ICMP 层。它不是完整的 POSIX socket 栈。

## 配置

| 配置文件 | 内容 |
|---|---|
| `configs/esp32c3-wifi.conf` | WiFi station + IPv4/DHCP/ICMP，全部命令 |
| `configs/esp32c3-wifi-nonet.conf` | 只关联 AP，不带 IP 层 |
| `configs/esp32c3-wifi-softmin.conf` | 同上，软浮点用饱和版本 |
| `configs/esp32c3-wifi-ble.conf` | WiFi/net + `-Oz`，给未来 BLE 留空间 |

`[wifi]` 段：

```ini
[wifi]
lib_dir = drivers/wifi/esp32c3/lib
ld_script = drivers/wifi/esp32c3/lib/esp32c3.rom.ld
ld_symbol = wifi_probe
```

blob 在 `drivers/wifi/esp32c3/lib/`；没有这个目录时只能构建非 WiFi 配置。

## 构建和烧写

```sh
go run ./cmd/tos build -config configs/esp32c3-wifi.conf
python scripts/esp-c3/flash.py --full -p COM4
```

注意：`flash.py --build` 只会构建**默认**配置；用 WiFi 配置时要先手动 build，再 `--full`（不加 `--build`）。`--full` 会重写文件系统。

## 命令

| 命令 | 作用 |
|---|---|
| `wifiscan` | 扫描 AP |
| `wificonn` | 连接（参数见 `help`/源码） |
| `net` | 网络状态 |
| `dhcp` | 获取地址 |
| `ping <host>` | ICMP |
| `host <name>` | 解析（按配置） |
| `http` | 小型 HTTP 示例（按配置） |

设备节点是 `/dev/wifi` 和 `/dev/net`；非 WiFi 配置会在 `[user] exclude` 里去掉这些命令。

## 资源开销

WiFi 配置固定 `heap = 80k`、`kstack = 16k`（blob 的 malloc 走 `wifi_shim.c` → `kmalloc()`，
调用深度未测）。`.data/.bss` 约 +66 KiB，任务区约 **176 KiB**；`py` 的 128 KiB 窗口在 WiFi 版里
可能因为 128 KiB 对齐放不下（`exec: ... needs a 116 KiB window, the largest free block is 160 KiB`）。
这是 RAM 限制，不是文件系统问题。

- 不需要 WiFi 时用默认 `esp32c3-generic`（或 `configs/esp32c3.conf` 只裁 WiFi 命令）：
  15 KiB 堆 / 8 槽 / 8 KiB 内核栈，任务区 **320 KiB**（数据窗可用 300 KiB）。
- 需要更多进程槽时用 `configs/esp32c3-16k.conf`（16 KiB 堆、16 槽，任务区 304 KiB，仅无 WiFi）。
- WiFi + `-Oz` 的内核约 361 KiB（XIP 从 `0x4000` 起）；文件系统仍在 `0x80000`。

## BLE

BLE 还没有实现。`configs/esp32c3-wifi-ble.conf` 只是把 WiFi/net 版本用 `-Oz` 构建，并把 XIP 默认 `0x4000` 带来的约 160 KiB 余量留给未来的 BLE blob；它不包含 BLE 代码。

## 限制

- 只有 station 关联 + 小型 IPv4/DHCP/ICMP；没有完整 socket API、没有 AP 模式。
- 没有 TLS；`http` 是明文示例。
- WiFi blob 只针对 C3；其他目标不带。
- 认证/加密依赖树内的 supplicant 和 blob，具体能力以 `wifi_wpa.c`/`wifi_crypto.c` 为准。

细节和实机记录见 [`board/esp32c3-generic/README.md`](https://github.com/yafengabc/TinyOS/blob/main/board/esp32c3-generic/README.md) 和 [`docs/GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md) 的 C3 WiFi 一节。

---
事实来源：[`configs/esp32c3-wifi.conf`](https://github.com/yafengabc/TinyOS/blob/main/configs/esp32c3-wifi.conf) · [`board/esp32c3-generic/README.md`](https://github.com/yafengabc/TinyOS/blob/main/board/esp32c3-generic/README.md) · [`docs/RESOURCE-BUDGET.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-BUDGET.md)
相关：[板卡总表](Boards) · [文件系统](Filesystem) · [体积与内存](Resource-Usage)
