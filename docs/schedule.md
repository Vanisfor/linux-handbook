# 定时任务、日志与互斥

定时任务常因工作目录、时区或 PATH 与交互环境不同而失败。先手动跑通，并让每次执行留下时间和状态。

## 模拟精简环境

```bash
date -Is
date -u
crontab -l
env -i HOME="$HOME" PATH=/usr/bin:/bin /bin/bash -c 'pwd; command -v python3'
```

crontab -e 编辑个人计划。五个时间字段依次是分、时、日、月、星期。下面一行放入 crontab 前替换路径并建立日志目录。

## 每天两点十分验收

```bash
# crontab 示例，复制时去掉开头的注释标记
# 10 2 * * * cd /home/demo/qc && /usr/bin/flock -n run.lock /bin/bash run.sh >>run.log 2>&1
```

flock -n 遇到锁立即返回，防止同一锁路径上的合作任务重叠。锁冲突需要监控。用 tail -F 跟随轮转日志，用 zgrep ERROR run.log.1.gz 查历史。
