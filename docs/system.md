# Linux、内核与发行版

终端负责收发字符，Bash 解析命令，内核管理硬件和资源。发行版把内核、软件包和管理工具组合起来。判断安装方法先看发行版，判断内核接口再看版本。

## 识别运行环境

```bash
uname -srmo
cat /etc/os-release
ps -p 1 -o pid,comm,args
printf '%s\n' "$SHELL" "$0"
```

看到 Debian 和 5.x 并不矛盾，前者是发行版，后者可能是内核。SHELL 通常记录登录 shell，当前脚本可能由其他解释器执行。

## 理解系统调用

```bash
type -a printf
command -v strace && strace -e openat,read,write cat /etc/hostname
```

内建命令可以在 Shell 内执行。外部程序通常由子进程运行。观察自己启动的 cat 怎样打开文件、读取字节并写到描述符 1。容器可能限制跟踪。
