# 发布与 CI

> **适用**：TinyOS v0.8.x（2026-12-05）
> **最近验证**：2026-12-05，v0.8.0 release

[中文](Releases-and-CI)

当前版本 **0.8.0**（2026-12-05）：UART RX 中断 + 共享 ring、运行时控制台波特率、
xfer 4 KiB/READY 握手、RP CDC 三端口对齐、用户 fault 报告统一。无 ABI/镜像格式变化。

发布镜像由 GitHub Actions 生成，tag 触发 Release。CI 的细节和盲区以 [`docs/CI.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/CI.md) 为准。

## 发布里有什么

每次 release 带 **11 个可烧录镜像**和每个目标的 sidecar：

| 类别 | 文件 |
|---|---|
| RP2040 | `tinyos-rpi-pico.uf2`、`tinyos-rpi-pico-smp.uf2` |
| RP2350 Pico 2 | `tinyos-rpi-pico2*.uf2`（ARM/RV32 × 单核/SMP） |
| ATK | `tinyos-atk-dnr2350am*.uf2`（ARM/RV32 × 单核/SMP） |
| ESP32-C3 | `tinyos-esp32c3-generic.bin`、`-full.bin`、ramdisk |
| 说明 | `tinyos-<target>.flash.txt`：烧写地址/步骤 |
| 配置 | `tinyos-<target>.build-config.txt`：target/features/参数 |
| SDK | `tinyos-sdk-windows-amd64.zip`、`tinyos-sdk-linux-amd64.tar.gz`（toscc + 头文件 + 运行时） |
| 工具 | `tinyos-tools-windows-amd64.zip`、`tinyos-tools-linux-amd64.tar.gz`（tosput、toscc 等） |

下载页：[Releases](https://github.com/yafengabc/TinyOS/releases)。

## 本地构建发布镜像

```sh
go run ./cmd/tos build -target rpi-pico2 -config configs/release.conf
go run ./cmd/tos build all
```

- `configs/release.conf` 关掉启动追踪和 `TOS_DIAG`，用于发布。
- `build all` 用各 target 的默认配置，不等价于 11 个 release 镜像；发布前要按 release 配置逐个构建或依赖 CI。
- 产物说明在 `build/build-config.txt`；release 里对应 `.build-config.txt`。

## CI 流程

`.github/workflows/images.yml`：

1. **checks**：`go test ./...`、`go vet ./...`（每次 push）。
2. **build**：11 个发布镜像，统一 `-config configs/release.conf`，`boot_trace = 0`。
3. **smoke**：`rv32smp` / `arm` / `x86` 的 QEMU smoke，外加一个只读构建
   （`rv32-fsro.conf`）。**rv32 UP 不在 CI 里**：hosted runner 的 TCG 饥饿会让
   `piperace` 偶发超时（`#107`），本地 T2 仍必须跑 `tostest smoke -target rv32`。
4. **tools/SDK**：构建 host tools 和 `toscc` SDK 包（Windows/Linux）。
5. **release**：tag 时把镜像、sidecar、SDK 和工具包上传到 Release。

本地等价检查：

```sh
go test ./... -count=1
go vet ./...
go run ./cmd/tos build -target rpi-pico2 -config configs/release.conf
go run ./cmd/tostest smoke -target rv32
```

## CI 不覆盖什么

- 真实硬件（Pico 2、C3、ATK、RP2040）。
- **QEMU rv32 UP**：只在本地跑（见上；`#107`）。
- `rv32nc` 的 CI 构建（T1 本地会跑）。
- x86 的发布产物（本地可构建，见 OPEN-ITEMS）。
- 长时间 soak 和 T4；这些要本地/单独跑并写验收记录。

**CI 绿不是全回归**。发布前按 [`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md) 和 [`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md) 补 T3/T4（如果改动涉及）。

## 发布前检查

- [ ] T0 绿，skip 列表没有增长。
- [ ] T1/受影响的 T2/T3 已跑；硬件没跑就写 `NOT RUN`。
- [ ] 验收记录在 `docs/acceptance/`，索引已更新。
- [ ] release 配置能构建，sidecar 与实际镜像一致。
- [ ] tag 说明里写清目标、commit、已知限制。

---
事实来源：[`docs/CI.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/CI.md) · [`.github/workflows/images.yml`](https://github.com/yafengabc/TinyOS/blob/main/.github/workflows/images.yml)
相关：[测试与验收](Testing-and-Acceptance) · [构建与烧写](Build-and-Flash) · [贡献指南](Contributing)
