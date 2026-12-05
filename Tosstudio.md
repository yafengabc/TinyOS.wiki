# tosstudio：桌面上写板上的 C

> **适用**：TinyOS v0.8.x（2026-12-05）
> **环境**：Windows x64；板子跑带 `rir` 的镜像（v0.8.x 发布镜像默认带 `csc`/`rvm`/`rcc`）
> **最近核对**：2026-12-05（版本引用）；编辑器功能与按键自 v0.1.1 起未变

[tosstudio](https://github.com/yafengabc/tosstudio) 是 TinyOS 的桌面 C 编辑器：
串口连板子，直接打开 littlefs 里的 `.c`，按一个键走完
`csc -> rvm -> rcc`，不用在终端里敲命令，也不用重新烧镜像。

下载：

```text
https://github.com/yafengabc/tosstudio/releases
```

解压/运行 `tosstudio.exe` 即可；纯 Go + Tk 9.0，不需要装 Tcl/Tk、clang 或 Go。

## 一次完整的循环

1. **连接**：选 COM 口，按 **Connect**。  
   板载 USB CDC 需要 DTR 置位；工具会处理。UART0 也可以。
2. **打开文件**：左侧栏双击板上的 `.c`，或输入路径按 **Open**。
3. **Compile（F5）**：调用板上的 `csc <src.c> <src.rir>`。  
   编译错误会标在对应行，按 **F4** 跳到下一个。
4. **Run（F6）**：调用 `rvm <src.rir>`，解释执行。
5. **Native+Run（F7）**：调用 `rcc <src.rir> /bin/<name>`，再运行原生程序。
6. **Save**：把当前缓冲区用 `xfer put` 写回板上；**Get** 用 `xfer get` 把板上文件下载到 PC（二进制也行）。

等价的手工命令：

```text
csc /hello.c /hello.rir
rvm /hello.rir
rcc /hello.rir /bin/hello
hello
```

## 为什么这样快

`csc`/`rvm`/`rcc` 都跑在板子上，源码和 RIR2 都在 littlefs 里：

- 改一行 → **F5** 重新编译，不用回宿主构建；
- 先 **F6** 用 `rvm` 调通，再 **F7** 用 `rcc` 生成原生码；
- `rcc` 的产物是普通 PIE ELF/LZ4TOS，和 `tos build` 放进镜像的程序同一种格式；
- 板子不需要 clang、Go 或完整 SDK。

## 编辑器功能

- C 高亮、行号、自动缩进、括号匹配、当前行高亮；
- 多标签（`Ctrl+N` 新建、`Ctrl+W` 关闭）、最近文件、会话恢复；
- 查找/替换（`Ctrl+F` / `Ctrl+H`，支持 Regex）、`F3` 下一个；
- 跳行（`Ctrl+G`）、补全（`Ctrl+Space`）；
- Tab 宽度 / 空格 / LF-CRLF 保存格式；
- 上传/下载进度和取消（`Esc` 或状态栏 **Cancel**）；
- 记住 COM 口和上次路径，拔插后自动重连。

## 板子要有什么

- 镜像里有 `csc`、`rvm`、`rcc`：v0.8.x 的 Pico 2 / ATK / RP2040 / C3 发布镜像默认
  打开 `rir`；老的 PVM 对照镜像显式关掉它。
- 镜像里有 `xfer`：v0.8.x 的发布镜像都有。
- 控制台：USB CDC 或 UART0 均可；CDC 上长输出依赖有序 TX 环和 DTR 置位
  （tosstudio v0.1.1 起按 `2e8a` VID 自动置位）。

## 相关

- [C Script：csc / rvm / rcc](C-Script)
- [写程序](Writing-Programs)
- [文件系统](Filesystem)
- [快速开始](Getting-Started)
- [`docs/TOOLCHAIN.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/TOOLCHAIN.md)
- [`docs/FILE-TRANSFER.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/FILE-TRANSFER.md)
