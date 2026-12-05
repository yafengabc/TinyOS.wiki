# 文档地图

> **适用**：TinyOS v0.8.x（2026-12-05）
> 这页是仓库 `docs/` 的索引（镜像 [`docs/README.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/README.md)），
> 并标出对应的 wiki 页面。**按你是谁**选一条路径，不要从头翻。
> 文档与源码冲突时以源码为准，并在 `docs/OPEN-ITEMS.md` 记一条。

## 我是使用者（用板子、跑 shell、写程序）

| 仓库文档 | 回答什么 | wiki |
|---|---|---|
| [`SHELL-GUIDE.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/SHELL-GUIDE.md) | shell 怎么用、脚本语法、优先级、`ps` 各列含义 | [Shell 与脚本](Shell-and-Scripts) |
| [`GUIDE.zh-CN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/GUIDE.zh-CN.md) | 长手册：环境准备、各目标怎么跑、syscall ABI | — |
| [`FILE-TRANSFER.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/FILE-TRANSFER.md) | 只有一根 USB 线怎么把文件放进 littlefs（`tosput` / `xfer` 协议） | [写程序](Writing-Programs) |
| [`TOOLCHAIN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TOOLCHAIN.md) | 板上 `csc` / `rvm` / `rcc` 三段式脚本链路 | [C Script](C-Script) |
| [`PIO.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PIO.md) | RP2040 PIO 装载器与它的控制台 | — |
| [`FAQ.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/FAQ.md) | 常见问题：选型、容量、能不能跑某个程序 | [FAQ](FAQ) |

## 我是移植工程师（把 TinyOS 放到新板子上）

| 仓库文档 | 回答什么 | wiki |
|---|---|---|
| [`PLATFORM-CONTRACT.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-CONTRACT.md) | **先读这个。** 每个 `plat_*` 能在什么上下文调、不能在哪调 | [移植新板](Porting-a-Board) |
| [`PLATFORM-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PLATFORM-DESIGN.md) | 移植契约全貌：trap/用户态入口、PMP/MPU 布局、内存布局 | [架构](Architecture) |
| [`BOARD-ATK-DNRP2350AM.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/BOARD-ATK-DNRP2350AM.md) | 一个完整板级目录的样板 | [板卡总表](Boards) |
| [`HW-ACCEPTANCE.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/HW-ACCEPTANCE.md) | 上机验收清单：把"只构建过"变成可判 PASS/FAIL 的步骤 | [测试与验收](Testing-and-Acceptance) |
| [`RESOURCE-BUDGET.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-BUDGET.md) | 新板子该给多少 heap / kstack / max_procs，怎么测 | [体积与内存](Resource-Usage) |
| [`STACK-AREA-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/STACK-AREA-DESIGN.md) | 栈区：每线程独立栈窗，按 16 KiB 步进伸缩 | [设计取舍](Design-Tradeoffs) §3 |

## 我是内核贡献者（改调度、内存、锁、驱动）

| 仓库文档 | 回答什么 | wiki |
|---|---|---|
| [`CONCURRENCY.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/CONCURRENCY.md) | **改锁前必读。** 全局锁总表、锁序、持锁规则 | [设计取舍](Design-Tradeoffs) §8 |
| [`PROC-THREAD-MODEL.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PROC-THREAD-MODEL.md) | 进程拥有资源、线程是唯一调度单位（现行模型） | [架构](Architecture) |
| [`REAL-THREADS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/REAL-THREADS.md) | kthread 的能力边界与 SMP 规则 | — |
| [`TESTING.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TESTING.md) | 回归纪律：T0–T4 分级、命令、证据要求 | [测试与验收](Testing-and-Acceptance) · [贡献指南](Contributing) |
| [`AGENTS.md`](https://github.com/yafengabc/TinyOS/blob/main/AGENTS.md) | 规范性规则（所有 agent 必须遵守） | [贡献指南](Contributing) |

## 我在做方案选型（要不要用 TinyOS）

| 仓库文档 | 回答什么 | wiki |
|---|---|---|
| [`DESIGN-TRADEOFFS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/DESIGN-TRADEOFFS.md) | **先读这个。** 为省资源做了哪些让步、代价多大 | [设计取舍](Design-Tradeoffs) |
| [`RESOURCE-BUDGET.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-BUDGET.md) | 各目标实测 RAM / Flash / 栈峰值 / 任务窗口数 | [体积与内存](Resource-Usage) |
| [`NUTTX-COMPARE.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/NUTTX-COMPARE.md) | 与 NuttX 在同一批芯片上的取舍对照 | [FAQ](FAQ) |
| [`ZEPHYR-REFERENCE.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/ZEPHYR-REFERENCE.md) | 参考了 Zephyr 的什么、为什么不照抄 | — |
| [`FAQ.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/FAQ.md) | "能不能跑 X"、"和 X 比怎么样" | [FAQ](FAQ) |

## 性能与资源数据在哪

这三份**测的不是同一件事**，不要混用：

| 文档 | 测什么 | 口径 |
|---|---|---|
| [`RESOURCE-BUDGET.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-BUDGET.md) | 静态占用：`.text`/`.rodata`/`.bss`/`.data`、任务区、堆峰值 | 链接产物 + 板侧 `free` |
| [`PERF-REPORT-2026-12-01.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PERF-REPORT-2026-12-01.md) | **内核与 libc 吞吐**：pipe / memcpy / fs / 调度 | 板端自计时，5 次取中位 |
| [`BENCH.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/BENCH.md) | **脚本引擎**跑分：`pvm`/`rvm`/`rcc`/`toscc` vs MicroPython | 同一套 fib/loop/array/div 内核 |

> [!WARNING]
> `BENCH.md` 的名字容易被误读成"内核性能评测"。它测的是**板上脚本引擎**的毫秒数，
> 与内核调度/内存性能无关。选型看内核性能请用 `PERF-REPORT-2026-12-01.md`。

其余性能记录：[`PERF-UNROLL-2026-12-02.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PERF-UNROLL-2026-12-02.md)（拷贝循环手工展开）、
[`PERF-UNROLL-LONG-2026-12-02.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PERF-UNROLL-LONG-2026-12-02.md)（长跑对照）。

## 评审、决策与历史（过程记录，不是现行规范）

这些文档记录"当时为什么这么决定"，**不能当作现状描述**：

| 文档 | 性质 |
|---|---|
| [`OPEN-ITEMS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/OPEN-ITEMS.md) | **仍然未结的问题**（按 §N 引用） |
| [`HISTORY.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/HISTORY.md) | 已关闭项 + 关闭它的那个测量 |
| [`acceptance/`](https://github.com/yafengabc/TinyOS/tree/main/docs/acceptance) | 357 张验收卡，每次真机运行一张 |
| [`RESOURCE-REVIEW-2026-12-05.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-REVIEW-2026-12-05.md) | 资源评审原文（基线 `6692bc8`） |
| [`RESOURCE-REVIEW-2026-12-05-OUTCOMES.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RESOURCE-REVIEW-2026-12-05-OUTCOMES.md) | 上述评审的逐项落地结论 |
| [`ARCHITECTURE-NEXT.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/ARCHITECTURE-NEXT.md) | 架构演进提案（契约已冻结，Phase A 落地、B 部分落地） |
| [`ARCHITECTURE-REVIEW-2026-11-22.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/ARCHITECTURE-REVIEW-2026-11-22.md) | 架构审查报告（时点快照） |
| [`PROJECT-REVIEW-2026-11-16.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PROJECT-REVIEW-2026-11-16.md) | 项目审查报告（时点快照） |
| [`SCRIPT-DESIGN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/SCRIPT-DESIGN.md) | 脚本引擎选型：**VM 路线最终未采用** |
| [`BERRY-EVAL.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/BERRY-EVAL.md) | Berry 评估：71.7 KiB，不适合小板 |
| [`SMALL-BOARD-128K.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/SMALL-BOARD-128K.md) | 128 KiB RAM / 512 KiB flash 可行性评估 |
| [`PICO2-VS-ATK-BOOT.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/PICO2-VS-ATK-BOOT.md) | 两块 RP2350 板的启动差异 |
| [`RP2040-BOOTSEL.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RP2040-BOOTSEL.md) / [`RP2040-CTRL-D-FIX.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/RP2040-CTRL-D-FIX.md) | RP2040 特定问题 |
| [`THREAD-MODEL.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/THREAD-MODEL.md) | **已被 `PROC-THREAD-MODEL.md` 取代**（保留实测数据） |
| [`HANDOFF-2026-11-16.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/HANDOFF-2026-11-16.md) / [`HANDOFF-REBUTTAL-2026-11-16.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/HANDOFF-REBUTTAL-2026-11-16.md) | **已废弃**，讨论迁到 issue #2 |
| [`blog/`](https://github.com/yafengabc/TinyOS/tree/main/docs/blog) | 博客草稿 |

## 维护约定

- 术语统一：**任务窗口 / 数据窗**（不是"地址空间"）、**栈区**、**grain**（窗口粒度）、
  **内核栈**（`kstack`）、**堆竞技场**（heap arena）。见 [术语表](Glossary)。
- 数字必须可复现：写"实测"就附命令或验收卡链接，不写估算值。
- 文档与源码冲突时**改文档**，并在 commit 里说明；不要为了文档好看去改代码。
- 新增文档先挂到 `docs/README.md` 的对应受众下，wiki 侧挂到本页，否则等于没写。

---
事实来源：[`docs/README.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/README.md)
相关：[首页](Home) · [设计取舍](Design-Tradeoffs) · [体积与内存](Resource-Usage) · [贡献指南](Contributing)
