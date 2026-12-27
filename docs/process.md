# 进程、信号与后台任务

## 先试一条 · 当前终端的 Shell 编号是多少

```bash
echo "$$"
```

Bash 用两个美元符号表示本 Shell 的进程号。新开一个终端执行同一行，比较两个数字。只查询，不要终止这两个进程。

[需要先补基础？01 · 第一次打开终端](./start.md)

## 本章要解决的问题

PID 标识进程，PPID 指向父进程。线程共享进程地址空间。R 可运行，S 可中断睡眠，D 通常在等内核 I/O，Z 已退出等待父进程回收。

## 只终止自己的实验进程

### 逐步说明

**1**  `sleep 120 &`

sleep 等待 120 秒，末尾 & 让它在后台运行。交互式 Bash 可能显示 [1] 31415，前者是作业号。

**2**  `pid=$!`

$! 取最近一次启动的后台进程号。立即保存，避免后续后台命令改变它。

**3**  `jobs -l`

-l 在作业列表中显示 PID。找到 Running 和 sleep 120，确认它是本次实验作业。

**4**  `ps -o pid,ppid,stat,etime,args -p "$pid"`

指定 PID，依次看进程号、父进程、状态、已运行时间和命令。sleep 等待时通常显示 S。

**5**  `kill -TERM "$pid"`

向已核实的实验进程发送 TERM。命令成功只表示信号已发出，下一步等待实际退出。

**6**  `wait "$pid" || echo "rc=$?"`

wait 回收当前 Shell 的子进程。被 TERM 终止时 Bash 通常打印 rc=143，即 128 加信号编号 15。

### 完整示例

```bash
sleep 120 &
pid=$!
jobs -l
ps -o pid,ppid,stat,etime,args -p "$pid"
kill -TERM "$pid"
wait "$pid" || echo "rc=$?"
```

**结果与注意事项**


Ctrl+C 通常发 INT，Ctrl+Z 暂停前台任务，bg 继续后台执行，fg 调回。TERM 给程序清理机会。KILL 无法被捕获，不能替僵尸进程完成回收。

## 断线后看进度

### 逐步说明

**1**  `tmux new -s qc`

-s 给新会话命名为 qc。进入后可以运行长任务，若提示 duplicate session，先查看已有会话。

**2**  `# 在 tmux 中启动任务，按 Ctrl+B 后松开，再按 D`

先按前缀键 Ctrl+B，松开再按 D。看到 detached 后回到外层终端，会话仍在。

**3**  `tmux ls`

列出当前用户可见的会话。出现 qc 和窗口数表示可以接回。

**4**  `tmux attach -t qc`

-t 指定目标 qc。重新进入后应看到离开时的窗口及后续输出。

### 完整示例

```bash
tmux new -s qc
# 在 tmux 中启动任务，按 Ctrl+B 后松开，再按 D
tmux ls
tmux attach -t qc
```

**结果与注意事项**


重新连接同一台机器和账号。简单任务也可用 nohup bash check.sh . >run.log 2>&1 < /dev/null & 启动，再用 tail -F run.log 跟踪。机器回收会中断任务。

## 单独练习 · 查看当前 Shell 的父进程

PPID 是父进程号。输出可能是终端程序、sshd 或另一个 Shell。

```bash
ps -p "$PPID" -o pid,comm
```
