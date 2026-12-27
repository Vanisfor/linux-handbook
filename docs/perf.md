# CPU、内存、磁盘与 I/O

先确认是系统整体变慢还是单个任务停顿，再采多次样。高负载既可能是 CPU 忙，也可能是不可中断等待。

## 性能快照

```bash
nproc
uptime
free -h
vmstat 1 4
ps -eo pid,stat,pcpu,pmem,rss,comm --sort=-rss | head
top -b -n 1 | head -20
```

free 看 available。vmstat 首行通常是启动以来的统计，后续看 r、b、wa 和 si/so。持续换页同时延迟上升时先缩小批次。RSS 是驻留内存，共享页可能重复计算。

## 磁盘有空间却不能写

```bash
df -h .
df -i .
du -xhd1 . | sort -h | tail
ulimit -n
ls /proc/$$/fd | wc -l
iostat -xz 1 3
```

df 看文件系统，du 看目录可见文件。小文件太多会耗尽 inode。两者差距大时可用 lsof +L1 排查被删除但仍打开的文件。Too many open files 先查描述符泄漏。iostat 需 sysstat。
