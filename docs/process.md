# 进程、信号与后台任务

PID 标识进程，PPID 指向父进程。线程共享进程地址空间。R 可运行，S 可中断睡眠，D 通常在等内核 I/O，Z 已退出等待父进程回收。

## 只终止自己的实验进程

```bash
sleep 120 &
pid=$!
jobs -l
ps -o pid,ppid,stat,etime,args -p "$pid"
kill -TERM "$pid"
wait "$pid" || echo "rc=$?"
```

Ctrl+C 通常发 INT，Ctrl+Z 暂停前台任务，bg 继续后台执行，fg 调回。TERM 给程序清理机会。KILL 无法被捕获，不能替僵尸进程完成回收。

## 断线后看进度

```bash
tmux new -s qc
# 在 tmux 中启动任务，按 Ctrl+B 后松开，再按 D
tmux ls
tmux attach -t qc
```

重新连接同一台机器和账号。简单任务也可用 nohup bash check.sh . >run.log 2>&1 < /dev/null & 启动，再用 tail -F run.log 跟踪。机器回收会中断任务。
