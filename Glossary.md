# 术语表

[中文](Glossary)

| 术语 | 含义 |
|---|---|
| **T0–T4** | 回归层级：静态/单元、全目标构建、QEMU smoke/soak、实机、压测 |
| **window（窗口）** | 一个任务的连续内存区：镜像 + 堆 + 栈 + guard |
| **grain** | 窗口分配粒度，常见 4 KiB 或 16 KiB |
| **guard** | 栈下方的保护空洞，越界访问先撞它 |
| **TOS_STACK / TOS_HEAP** | 程序在文件作用域声明的栈/堆下限，写进 ELF note |
| **littlefs / LFS** | TinyOS 使用的掉电安全文件系统 |
| **grow** | 首次挂载时把出厂小镜像扩展到真实分区 |
| **block** | littlefs 的 4 KiB 分配单位 |
| **XIP** | 代码在 flash 原地执行（C3 的 `0x42000000` 窗口） |
| **MMU / PMP / MPU** | 地址转换/保护单元；TinyOS 不用 MMU 做虚拟内存，只用 PMP/MPU 做窗口保护 |
| **PMSAv8** | Cortex-M33 的 MPU 架构 |
| **PMP TOR / NAPOT** | RISC-V 物理内存保护的两种匹配方式 |
| **UF2** | RP2040/RP2350 的 USB 拖放烧写格式 |
| **boot2** | RP2040 的 256 字节第二阶段启动块 |
| **LZ4TOS** | TinyOS 用户程序的容器：头部 + 窗口 hint + LZ4 块 |
| **PIE / ELF32** | 位置无关的 32 位 ELF；内核把它重定位到任务窗口 |
| **sidecar** | release 里每个镜像旁边的 `.flash.txt` / `.build-config.txt` |
| **devfs / procfs** | `/dev/...` 设备节点 / `/proc/...` 运行时快照 |
| **msh / sh** | `sh` 是默认 shell（交互 + 脚本）；`msh` 已冻结，只作为 16 KiB 窗口记录 |
| **goc32** | 树内的单文件 C 编译器，输出 LZ4TOS |
| **tosput / xfer** | 主机侧文件发送工具 / 板上双向传文件程序（`put`/`get`） |
| **tosstudio** | 桌面 C 编辑器：串口打开板上的 `.c`，`F5/F6/F7` 调 `csc`/`rvm`/`rcc` |
| **RP2350 gate** | Pico 2 的 ARM + RV32 SMP 硬件验收门槛 |
| **NOT RUN** | 没有执行，不是通过；验收记录里必须显式写 |
