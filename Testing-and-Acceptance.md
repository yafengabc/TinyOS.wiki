# 测试与验收

> **适用**：TinyOS v0.4.x（2026-11-19）
> **最近验证**：2026-11-19，T0–T3

[中文](Testing-and-Acceptance)

TinyOS 的回归分五层。命令和细则以 [`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md) 为准；这里是速查。

| 层 | 内容 | 什么时候必须跑 |
|---|---|---|
| **T0** | gofmt、build、vet、test、skip 对比 | 每次提交 |
| **T1** | 所有可构建目标 + 受影响的板级 target | 构建系统/目标/配置改动 |
| **T2** | QEMU smoke + soak（rv32/rv32smp/arm） | 内核/arch/驱动/用户态改动 |
| **T3** | 实机：控制台、文件系统、用户程序、fault 隔离 | 板级/移植/驱动/控制台改动 |
| **T4** | 1000 轮 dd+rm、SMP soak、长时间 flash 压测 | 内核/内存/flash/长时间改动 |

## T0

```sh
gofmt -l $(git ls-files '*.go')
go build ./...
go vet ./...
go run ./cmd/tos build -target rv32
go test ./... -count=1
```

记录 skip 列表；不要为了变绿新增 `t.Skip`。改了 `user/lib.h` 或共享 ABI 头时，还要跑 goc32 示例编译和 `goc32`/`native32` 的 `go test`。

## T1

```sh
go run ./cmd/tos build all
```

本地是 18 个目标（含 QEMU/PC），其中 11 个是可烧录镜像。记录 `build/build-config.txt` 和失败的目标；不要只跑受影响的那个就称“全绿”。

发布镜像用：

```sh
go run ./cmd/tos build -target <target> -config configs/release.conf
```

## T2

```sh
for t in rv32 rv32smp arm; do
  go run ./cmd/tostest smoke -target $t \
    -commands "ps, ls /bin | wc, cat /proc/execfmt, piperace, prot stack, deep 3, rselftest" \
    -commandwait-ms 4000 || exit 1
done

python scripts/soak.py --cycles 3 --targets rv32,rv32smp,arm
```

需要 ABI/文件系统/兼容性时再跑 `tostest compat`。x86 目前是本地构建，发布矩阵不含它。

## T3

按板子跑，记录端口、镜像和最后一行串口输出：

- **Pico 2（RP2350）**：当前硬件门槛，ARM 和 RV32 的 SMP 都要过。
  ```sh
  python scripts/rp2350/pico2_heartbeat.py --target rpi-pico2-smp
  python scripts/rp2350/flash_heartbeat.py --uf2 build/tinyos-rpi-pico2-smp.uf2 -p COM19 --target rpi-pico2-smp
  python scripts/rp2350/dd_stress.py -p COM19 --target rpi-pico2 --rounds 1000
  ```
- **ESP32-C3**：由实现侧测试；`accept.py` 24 项，`soak.py` 长时间运行。
  ```sh
  python scripts/esp-c3/accept.py -p COM4
  python scripts/esp-c3/soak.py -p COM4 --cycles 20
  ```
- **ATK-DNRP2350AM**：参考板；`accept33.py` 只接受 ATK 目标（`--image atk-...`）。
- **RP2040**：不再是关闭 issue 的硬性条件；有改动时仍应跑目标板。

硬件未跑就写 `NOT RUN`，不要写成 PASS。细节见 [`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md) 第 5 节。

## T4

```sh
python scripts/soak.py --cycles 1000
python scripts/rp2350/dd_stress.py -p COM19 --target rpi-pico2 --rounds 1000
```

关注 flash 擦写寿命、长时间运行后的任务/窗口泄漏、UART 丢字节。T4 不是每次提交都跑，但涉及内存、flash、调度、长时间运行时要跑。

## 验收记录

一次运行一个文件，放在 `docs/acceptance/`，命名和字段见 [`docs/acceptance/README.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/acceptance/README.md)：

```text
commit:
change:
baseline:
target/config:
board/port/image:
toolchain:
host:
T0/T1/T2/T3/T4:
logs:
notes:
```

规则：原始日志不提交；不删测试、不加 skip、不为了变绿重生成 golden；预存失败写进 `OPEN-ITEMS`。

## CI 的盲区

CI 跑 `go test`/`go vet`、11 个发布镜像、一个只读构建、rv32/rv32smp/arm/x86 的 smoke；**不跑硬件、Pico 2、rv32nc、x86 发布产物**。CI 绿不等于全回归，见 [`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md) 和 [`docs/CI.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/CI.md)。

---
事实来源：[`docs/TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md) · [`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md)
相关：[板卡总表](Boards) · [发布与 CI](Releases-and-CI)
