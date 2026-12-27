# CPU、内存、磁盘与 I/O

## 先试一条 · 还能放多少文件

```bash
df -h .
```

点号代表当前目录，-h 把字节换成易读单位。看 Avail 列，若只剩 2G，就先别下载 5G 的文件。

[需要先补基础？02 · 建目录、找文件、复制和改名](./walk.md)

## 本章要解决的问题

先确认是系统整体变慢还是单个任务停顿，再采多次样。高负载既可能是 CPU 忙，也可能是不可中断等待。

## 性能快照

### 逐步说明

**1**  `nproc`

查询当前进程可用的处理单元数。输出 8 可作为观察并行度的起点，容器还要核对 CPU 配额。

**2**  `uptime`

读取最近 1、5、15 分钟平均负载。若依次为 12、5、2，说明近期负载在上升，继续查等待原因。

**3**  `free -h`

-h 自动选择单位。available 为 3 GiB 时，新开预期占 6 GiB 的任务可能导致内存压力。

**4**  `vmstat 1 4`

每隔 1 秒采集，共 4 行统计。看后 3 行的 r 运行队列、b 阻塞任务、wa 等待 I/O 时间占比。

**5**  `ps -eo pid,stat,pcpu,pmem,rss,comm --sort=-rss | head`

-e 取所有进程，-o 指定字段，--sort=-rss 按驻留内存降序。RSS 为 102400 KiB 约等于 100 MiB。

**6**  `top -b -n 1 | head -20`

-b 批处理模式，-n 1 只刷新一次，head 保留前 20 行。通常能看到 CPU 摘要和最忙的几个进程。

### 完整示例

```bash
nproc
uptime
free -h
vmstat 1 4
ps -eo pid,stat,pcpu,pmem,rss,comm --sort=-rss | head
top -b -n 1 | head -20
```

**结果与注意事项**


free 看 available。vmstat 首行通常是启动以来的统计，后续看 r、b、wa 和 si/so。持续换页同时延迟上升时先缩小批次。RSS 是驻留内存，共享页可能重复计算。

## 磁盘有空间却不能写

### 逐步说明

**1**  `df -h .`

查询当前目录所在文件系统。-h 便于读数，重点看 Avail 和 Use%。

**2**  `df -i .`

-i 改查 inode。若 IUse% 已达 100%，即使剩余很多字节，也可能无法再创建文件。

**3**  `du -xhd1 . | sort -h | tail`

-x 不跨文件系统，-h 转换单位，-d1 展示一层。sort -h 按容量排序，tail 取最大几项，点号是目录合计。

**4**  `ulimit -n`

-n 查询当前 Shell 打开文件数的软限制。例如 1024 表示要留意同时打开的大量图片句柄。

**5**  `ls /proc/$$/fd | wc -l`

$$ 代表当前 Shell 的 PID。列出其描述符并计数。排查 Python 作业时把 $$ 换为该作业的实际 PID。

**6**  `iostat -xz 1 3`

-x 展示扩展设备指标，-z 跳过空闲设备，每秒一次共三次。对比 await 和吞吐量，看高延迟是否持续。

### 完整示例

```bash
df -h .
df -i .
du -xhd1 . | sort -h | tail
ulimit -n
ls /proc/$$/fd | wc -l
iostat -xz 1 3
```

**结果与注意事项**


df 看文件系统，du 看目录可见文件。小文件太多会耗尽 inode。两者差距大时可用 lsof +L1 排查被删除但仍打开的文件。Too many open files 先查描述符泄漏。iostat 需 sysstat。

## 单独练习 · 只看当前目录剩余字节

GNU df 用 1 字节作为单位，表头下面的数字就是可用字节数。

```bash
df -B1 --output=avail .
```
