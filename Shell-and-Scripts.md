# Shell 与脚本

> **适用**：TinyOS v0.8.x（2026-12-05）
> **环境**：任意板子的控制台，或 QEMU
> **最近核对**：2026-12-05（`sh` / `msh` 现状）；命令与语法自 v0.6 起未变

[中文](Shell-and-Scripts)

TinyOS 启动后跑的是 **`sh`**（pid 1，`kernel/main.c` 启动 `/bin/sh`），交互与脚本都是它。
`msh` **已冻结**（2026-11-28，`user/msh/msh.c` 顶部写明）：默认镜像不打包它，源码只作为
"曾经塞进一个 16 KiB 窗口的最小 shell"记录。先敲 `help` 看当前镜像实际带了的命令。

## 常用命令

| 命令 | 作用 |
|---|---|
| `ls [dir\|file]` | 列目录 / 看文件信息 |
| `cd` / `pwd` | 切换 / 打印当前目录 |
| `cat <file>` | 输出文件 |
| `echo ...` | 打印参数（内建） |
| `rm <file>...` | 删除文件 |
| `ps` / `free` / `df` | 任务 / 内存 / 文件系统 |
| `uptime` | 开机时间 |
| `sleep <ms>` | 睡眠（脚本里内建，控制台走 `bin/sleep`） |
| `dd of=f bs=n count=n` | 写测试图案；`if=f` 读回校验 |
| `edit <file>` | 全屏编辑器（`^S` 保存，`^X` 退出） |
| `reboot` | 重启 |
| `run <prog> [args]` | 运行 `/bin` 里的程序 |
| `source <file>` | 在当前 shell 里执行脚本 |

重定向、管道、后台：

```text
ps > /f
cat /f | wc
sleep 500 &
```

`ps`、`df`、`free` 也能写成文件，例如 `ps > /proc/ps` 这种用法在文档里用来做快照。

## 脚本

脚本是普通文本文件，用 `source`（当前 shell）或 `run sh`（作为任务）执行。支持：

- 变量：`name=text`、`name=$(prog args)`、`$name`、`${name}`、`$?`
- 整数：`incr name [n]`
- 条件：`if <a> == <b>`、`!=`、`-eq`、`-ne`、`-lt`、`-gt`、`-le`、`-ge`、`-n`、`-z`，配 `else` / `fi`
- 循环：`while <cond>` / `done` / `break`
- 状态：`true` / `false`
- 退出：`exit [code]`

示例 `/etc/demo.sh`：

```sh
name=TinyOS
echo "hello $name"

if "$name" == "TinyOS"; then
    echo "shell ok"
fi

n=0
while "$n" -lt 3; do
    echo "tick $n"
    incr n
done
```

运行：

```text
source /etc/demo.sh
run sh /etc/demo.sh
```

`/etc/rc` 如果存在，启动时会作为初始化脚本执行；可以放环境变量、别名或启动任务。实际镜像里的 `etc/` 内容见 `files/etc/`。

## 和 POSIX sh 的差别

这不是 bash。它只实现 TinyOS 需要的子集：没有完整的外部命令搜索、没有复杂展开、没有 `for` 语法糖；控制结构就是 `if` / `while`，命令来自内建或 `/bin`。写复杂逻辑时优先用 C 程序；需要在板上改一行、编译、马上跑，用 [C Script](C-Script)。

- 内建：`help`、`cd`、`pwd`、`rm`、`ps`、`exit`、`reboot`、`source`、`run`、`nice`、`prio`、`incr`、`true`、`false`
- `/bin` 下的 ELF：`ls`、`cat`、`uptime`、`dd`、`edit`、`hello`、`py` 等
- 同一个名字既是内建又是 `/bin` 程序时，控制台优先内建；脚本里需要外部程序时用 `run <name>`

完整语法、边界和实测例子见 [`docs/SHELL-GUIDE.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/SHELL-GUIDE.md)。

---
事实来源：[`docs/SHELL-GUIDE.md`](https://github.com/yafengabc/TinyOS/blob/main/docs/SHELL-GUIDE.md) · `kernel/main.c` · `user/sh/sh.c` · `user/msh/msh.c`
相关：[C Script](C-Script) · [写程序](Writing-Programs) · [文件系统](Filesystem) · [术语表](Glossary)
