# Linux、内核与发行版

## 先试一条 · 操作系统叫什么

```bash
uname -s
```

-s 只显示内核名称。Linux 开发机通常输出 Linux，Mac 通常输出 Darwin。找发行版名称再看下面的 os-release。

[需要先补基础？01 · 第一次打开终端](./start.md)

## 本章要解决的问题

终端负责收发字符，Bash 解析命令，内核管理硬件和资源。发行版把内核、软件包和管理工具组合起来。判断安装方法先看发行版，判断内核接口再看版本。

## 识别运行环境

### 逐步说明

**1**  `uname -srmo`

-s 看内核名，-r 看内核发行号，-m 看架构，-o 看操作系统。例如 Linux 6.x x86_64 GNU/Linux，安装二进制包时核对架构。

**2**  `cat /etc/os-release`

读取发行版信息。优先看 ID 和 VERSION_ID，例如 debian 和 12，选择对应的软件包说明。

**3**  `ps -p 1 -o pid,comm,args`

-p 限定 PID，-o 挑选进程号、程序名和完整启动参数。看到 systemd 后再尝试 systemctl。

**4**  `printf '%s\n' "$SHELL" "$0"`

按行显示登录 Shell 配置和当前调用名。例如 /bin/bash 与 -bash。运行脚本时第二项也可能是脚本路径。

### 完整示例

```bash
uname -srmo
cat /etc/os-release
ps -p 1 -o pid,comm,args
printf '%s\n' "$SHELL" "$0"
```

**结果与注意事项**


看到 Debian 和 5.x 并不矛盾，前者是发行版，后者可能是内核。SHELL 通常记录登录 shell，当前脚本可能由其他解释器执行。

## 理解系统调用

### 逐步说明

**1**  `type -a printf`

-a 列出所有同名实现。可能同时看到 shell builtin 与 /usr/bin/printf，前者通常先执行。

**2**  `command -v strace && strace -e openat,read,write cat /etc/hostname`

command -v 确认工具存在。-e 只跟踪三类调用。看 read 的返回字节数和 write(1, …) 的输出去向。

### 完整示例

```bash
type -a printf
command -v strace && strace -e openat,read,write cat /etc/hostname
```

**结果与注意事项**


内建命令可以在 Shell 内执行。外部程序通常由子进程运行。观察自己启动的 cat 怎样打开文件、读取字节并写到描述符 1。容器可能限制跟踪。

## 单独练习 · 快速确认机器架构

常见结果为 x86_64 或 aarch64，可据此选择对应的程序包。

```bash
uname -m
```
