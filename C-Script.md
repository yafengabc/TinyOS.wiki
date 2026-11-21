# C Script：TinyOS 的内置脚本系统

> **适用**：TinyOS v0.4.x（2026-11-21）
> **环境**：ESP32-C3、Pico / Pico 2（Cortex-M33 或 Hazard3）、ATK、QEMU
> **最近实测**：2026-11-21，C3 / Pico 2 两侧

TinyOS 的脚本系统叫 **C Script**：一门 C 语法子集，配三个可以**跑在 MCU 上**的
工具——`csc` 编译、`rvm` 解释、`rcc` 编译成原生代码。它不是通用 C，也不是
MicroPython 的替代品；目标是把“小段计算/时序/硬件访问”做成一个**没有 GC、内存
可算、时序相对固定**的脚本，而且整条链路不依赖宿主机。

## 为什么还要一个脚本系统

单片机上流行的脚本系统主要是 MicroPython 和 NodeMCU（Lua）。TinyOS 仍然选择
自己做一套，原因有三个：

1. **TinyOS 有 shell，REPL 的重要性下降了。** 点灯、读 ADC、扫 I2C、发 SPI，
   这些原本要靠 REPL 逐句试的事情，现在直接敲内建命令（`gpio`/`adc`/`i2c`/`spi`）
   或跑一个几行的 C 程序就能验证。脚本系统不必再承担“交互式探索”的职责，
   它可以更小、更静态。
2. **动态语言很难 AOT。** Python / Lua 的类型、对象模型和 GC 让“静态编译成
   机器码”变成另一个大工程；而静态的 C 子集可以**直接编译**，内存和调用栈在
   编译期就能算清楚。
3. **我们熟悉 C。** 用户不需要学新语法；TinyOS 的用户程序本来就是 C，脚本只是
   把“改一行、重新编译、烧写”缩短成“改一行、`csc`、`rvm`”。

所以定位很清楚：**不是“MCU 上的 Python”，而是“能随改随跑的小 C”。**

## 三个工具

```text
foo.c --csc--> foo.rir (RIR2) --rvm--> 解释执行
                              \--rcc--> /bin/foo（原生 ELF，LZ4TOS）
```

| 工具 | 输入 → 输出 | 作用 | 压缩后体积 |
|---|---|---|---:|
| `csc` | `.c` → `.rir`（RIR2） | 板上或宿主编译；按函数流式编译 | 约 36–38 KiB |
| `rvm` | `.rir` → 运行 | RIR2 解释器；指令按页读取 | 约 5–6 KiB |
| `rcc` | `.rir` → `.tos` / ELF | RIR2 → Thumb-1 / Thumb-2 / RV32 原生码 | 约 18–21 KiB |

`csa` + `pvm` 是早期的 AMX 字节码方案，只作为对照保留（见文末）。

三个工具**不会同时驻留**：在 RP2040 的 216 KiB 用户区里，`csc` 约 128 KiB、
`rcc` 约 100 KiB、`rvm` 约 44 KiB，任意两个都放不下。所以它们和普通程序一样放在
littlefs 里，由 shell 一次运行一个；这也是三者都必须**流式工作**的原因——
`csc` 不把整个源文件或 AST 留在内存里，`rcc` 按 4 KiB 块读 RIR2，`rvm` 把指令
数组分页。代价是函数体不能太大、全局优化做不了；收益是**在板子上就能完成
“写 → 编译 → 跑”的闭环**。

### 三种用法

```text
# 1) 解释执行（改得快，体积小）
csc /hello.c /hello.rir
rvm /hello.rir

# 2) 板上编译成原生（跑得快）
rcc /hello.rir /bin/hello
hello

# 3) 宿主编译进镜像（发布形态，板上只跑）
#    tinyos-script 的 csc/rcc 在宿主上生成 .tos，放进 files.local/bin
```

解释和原生用的是**同一份 RIR2**：`rvm` 是 `rcc` 的差分对照 oracle。板上的
`csc`/`rcc` 与宿主版本是同一套源码（TinyOS 只维护钉住副本）。

## 语言子集

刻意做成“够用的复杂语言”：

- 类型：`int`、`float`（Q16.16）、`struct`（可嵌套，可作参数/返回值）、结构体数组、
  数组、`string` / `char[]`；
- 控制流：`if` / `while` / `for`、函数与递归、UFCS；
- 运算：`+ - * / %`、比较、短路 `&&`/`||`、一元 `!`/`-`；整数和 Q16.16 常量折叠；
- 字符串：512 B 可变 arena，`strlen`/`strcmp`/`strlcpy`/`strlcat`/`atoi`、
  `print`、`printf("%s")`；
- 硬件/系统：GPIO、ADC、PWM、`sleep`、`uptime`；
- **没有**：闭包、异常、GC、动态列表、模块系统、REPL。

一个能跑的脚本长这样：

```c
int fib(int n) {
    if (n < 2)
        return n;
    return fib(n - 1) + fib(n - 2);
}

int main() {
    int i;
    int led = 25;               /* Pico 系列板载 LED 在 GP25 */

    printf("fib(20) = %d\n", fib(20));

    gpio_mode(led, 1);
    for (i = 0; i < 5; i = i + 1) {
        gpio_write(led, 1);
        sleep(100);
        gpio_write(led, 0);
        sleep(100);
    }
    return 0;
}
```

RIR2 是**寄存器 IR**，不是字节码栈机：每帧 16 个寄存器、最多 32 帧，指令记录
20 字节；数组/结构体数组的越界会 trap 成 `bounds`，不是静默踩内存。文件头 28
字节，靠 `RIR2` magic 识别，不依赖扩展名。格式与 opcode 见
[`spec/rir2.md`](https://github.com/yafengabc/tinyos-script/blob/main/spec/rir2.md)。

## 速度实测

同一份 `bench/bench.c`，四个整数内核（`fib(24)`、300k 次加法循环、1000×256
数组读写、200k 次 `% 7`），单位毫秒；每个数字一次运行。四个内核的校验和分别是
`46368 / 999850000 / 225792000 / 599994`，脚本逐行检查——校验和不一致的行不能比较。
`—` 表示该镜像没有这个引擎。

先看形状。两段都是**线性**的：同一段里柱子长度就是耗时比例；原生段标了
放大倍数，所以**不要跨段比长度**，跨段看数字（差一个数量级）。

**ESP32-C3 160 MHz**

```text
解释器组（满格 3518 ms；fib / loop / array / div）
micropython ████         1146  █████        1570  ████████     2411  ███           876
@native     ███           748  ██            631  ████         1314  ██            469
pvm         ██            603  ███████      1976  ████████████ 3518  ████         1274
rvm         █             343  ██            487  ███           977  ██            440

原生组（满格 84 ms，放大 ×42；fib / loop / array / div）
goc32       ████           29  ████           27  ███████        48  ████████       54
rcc         ████████████   84  ████           27  ██████████     71  ████████       58
clang       ██             15  ██             17  ████           26  ████           27
```

**Pico 2 M33 150 MHz**

```text
解释器组（满格 2358 ms；fib / loop / array / div）
micropython ██████       1096  ██████       1220  ██████████   2015  ████          696
@native     ███           635  ███           530  ██████       1149  ██            368
pvm         ██            398  ███████      1337  ████████████ 2358  ████          841
rvm         █             289  ██            407  ████          799  ██            340

原生组（满格 120 ms，放大 ×20；fib / loop / array / div）
goc32       ██             24  ███            32  ██████         62  ███            34
rcc         ███████        70  ████           44  ████████████  120  █████          47
clang       █              13  █              10  █               9  ████           36
```

**Pico 2 RV32 150 MHz**

```text
解释器组（满格 3078 ms；fib / loop / array / div）
pvm         ██            526  ███████      1724  ████████████ 3078  ████         1106
rvm         █             281  ██            397  ███           803  █             352

原生组（满格 61 ms，放大 ×50；fib / loop / array / div）
goc32       ████           21  █████          27  ████████       42  ████████       40
rcc         ████████████   61  █████          27  ████████████   60  ████████       42
clang       ███            14  ███            15  ███            14  ████           20
```

### C3 的四个内核

单色、线性轴，七个引擎放在同一张图里；原生组很细是真实比例（差一个数量级）。
其余两块板看下面的表。

```mermaid
---
config:
  xyChart:
    height: 250
---
xychart-beta horizontal
    title "ESP32-C3 fib（ms，越低越快）"
    x-axis ["micropython", "@native", "pvm", "rvm", "goc32", "rcc", "clang"]
    y-axis "ms" 0 --> 1200
    bar [1146, 748, 603, 343, 29, 84, 15]
```

```mermaid
---
config:
  xyChart:
    height: 250
---
xychart-beta horizontal
    title "ESP32-C3 loop（ms，越低越快）"
    x-axis ["micropython", "@native", "pvm", "rvm", "goc32", "rcc", "clang"]
    y-axis "ms" 0 --> 2000
    bar [1570, 631, 1976, 487, 27, 27, 17]
```

```mermaid
---
config:
  xyChart:
    height: 250
---
xychart-beta horizontal
    title "ESP32-C3 array（ms，越低越快）"
    x-axis ["micropython", "@native", "pvm", "rvm", "goc32", "rcc", "clang"]
    y-axis "ms" 0 --> 3600
    bar [2411, 1314, 3518, 977, 48, 71, 26]
```

```mermaid
---
config:
  xyChart:
    height: 250
---
xychart-beta horizontal
    title "ESP32-C3 div（ms，越低越快）"
    x-axis ["micropython", "@native", "pvm", "rvm", "goc32", "rcc", "clang"]
    y-axis "ms" 0 --> 1300
    bar [876, 469, 1274, 440, 54, 58, 27]
```

| 板 | 引擎 | fib | loop | array | div |
|---|---|---:|---:|---:|---:|
| **ESP32-C3** 160 MHz | `micropython` | 1146 | 1570 | 2411 | 876 |
| | `@native` | 748 | 631 | 1314 | 469 |
| | `pvm` | 603 | 1976 | 3518 | 1274 |
| | `rvm` | 343 | 487 | 977 | 440 |
| | `goc32` | 29 | **27** | 48 | 54 |
| | `rcc` | 84 | **27** | 71 | 58 |
| | `clang` | **15** | 17 | **26** | **27** |
| **Pico 2 M33** 150 MHz | `micropython` | 1096 | 1220 | 2015 | 696 |
| | `@native` | 635 | 530 | 1149 | 368 |
| | `pvm` | 398 | 1337 | 2358 | 841 |
| | `rvm` | 289 | 407 | 799 | 340 |
| | `goc32` | 24 | 32 | 62 | **34** |
| | `rcc` | 70 | 44 | 120 | 47 |
| | `clang` | **13** | **10** | **9** | 36 |
| **Pico 2 RV32** 150 MHz | `pvm` | 526 | 1724 | 3078 | 1106 |
| | `rvm` | 281 | 397 | 803 | 352 |
| | `goc32` | 21 | 27 | 42 | 40 |
| | `rcc` | 61 | 27 | 60 | 42 |
| | `clang` | **14** | **15** | **14** | **20** |

读法：

- **解释器组**：`rvm` 比旧的 `pvm` 快 1.4–4.1×（C3 的 loop 4.1×），比
  MicroPython 字节码快 2–3.8×，比 `@native` 快 1.1–2.2×。`@native` 仍是
  emitter 产物，不是手写原生，所以慢于 `rcc` 是预期。
- **原生组**：`clang -Oz` 和宿主 `goc32` 是原生组的参照，通常最快；`rcc` 相对
  `goc32` 通常慢 1.1–2.9×（差距最大的是 C3 的 fib：84 vs 29 ms），因为它流式、
  按函数编译，没有全局优化和指令调度。C3 的 `loop` 上 `rcc` 与 `goc32` 打平
  （27 ms）。
- **原生 vs 解释**：`rcc` 比 `rvm` 快 4.1–18×（C3 的 loop 18×，M33 约 9×，
  RV32 约 15×）。“先 `rvm` 调通，再 `rcc` 提速”是实用的工作流。
- **同一块 RP2350 的两个核心**：`rvm` 基本持平（289/281、407/397、799/803、
  340/352）；`rcc` 的 RV32 后端更快（fib 70→61、loop 44→27、array 120→60、
  div 47→42）。
- **板与板**：C3 与 Pico 2 的时钟和 ISA 不同，只比同一个引擎的量级，不做跨板
  加速比。

完整数据、原始 `BENCH` 行和复现命令在
[`docs/BENCH.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/BENCH.md)。

## 为什么达不到 clang

`csc` 是**按函数流式编译**的：解析一个函数体 → 优化 → 寄存器分配 → 追加 RIR2 →
复用 AST/IR 暂存区。这带来两条硬限制：

1. **函数体不能太大**：板上 AST 256 节点/函数、IR 256 条/函数；超了会报诊断并
   失败，不会静默截断。
2. **没有全局优化**：跨函数的内联、全局寄存器分配、循环变换都做不了；`rcc` 的
   输出基本是“没优化的汇编”。

所以和 clang / 宿主 `goc32` 比，`rcc` 在 `loop`/`array`/`div` 上通常慢 1.6–3×，
`fib` 因为调用和帧开销差距更大（C3 84 vs 15 ms）。它慢一些是预期的；它的价值是
**在板上生成原生码**、时序固定、体积小，而不是和宿主编译器拼峰值。

## 边界（写脚本前该知道的）

- **板上 `csc`**：AST 256 节点/函数、IR 256 条/函数、256 个函数、64 个符号、
  8 个 struct 类型 / 8 个字段、字符串池 1 KiB、可变 arena 512 B。大程序在宿主上
  编译，板上只跑 `rcc`/`rvm`。
- **`rcc`**：当前约 2000 IR / 256 标签（`PC_MAX` 2048、text 48 KiB）；8000+ IR
  需要放宽标签表（见 `OPEN-ITEMS` §12）。
- **`rvm`**：指令已改成分页读取，没有 256 IR 的硬上限（实测 2948 IR 能跑）；
  32 帧。
- **语言**：没有 `&` 位运算（基准里的累加器用自减绕回）；`csc` 一次 `printf`
  只支持一个转换；没有动态列表、闭包、GC。

## 状态与验证

- 功能语料 **44 个**：37 项严格逐行比对 + 7 项故障/观察项；期望输出由宿主 `rvm`
  产生，三个后端共用。
- 后端：**Thumb-1**（ARMv6-M / RP2040）、**Thumb-2**（Cortex-M33 / Pico 2 ARM）、
  **RV32**（Hazard3 / Pico 2 RV32、ESP32-C3）。`[target] rcc_arch` 显式选择，
  不从芯片猜。
- 真机：RP2040 与 Pico 2 ARM 上都跑通了板上 `csc → rvm → rcc → exec`
  （RP2040 是整链验证，M33 是跑分镜像）；Pico 2 RV32 的 44 程序语料用宿主生成的
  `.tos` 跑通，板内工具链正在 #44 收尾（16 KiB grain 与 PMP 映射已修，等重刷复测）。
- `pvm`（pawncc 的字节码 VM）是**最初的选型**，体验下来速度和体积都不理想，
  所以有了 `csc`/`rcc`；表里保留它是为了对照，不是推荐。

更细的设计与限制：`docs/OPEN-ITEMS.md` §12、`docs/PLATFORM-DESIGN.md` §8.9；
编译器/VM 的源码在 [`tinyos-script`](https://github.com/yafengabc/tinyos-script)
（TinyOS 里是钉住副本）。

---

事实来源：[`docs/BENCH.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/BENCH.md)、
[`docs/OPEN-ITEMS.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/OPEN-ITEMS.md) §12、
[`spec/rir2.md`](https://github.com/yafengabc/tinyos-script/blob/main/spec/rir2.md)
相关：[Shell 与脚本](Shell-and-Scripts) · [写程序](Writing-Programs)
