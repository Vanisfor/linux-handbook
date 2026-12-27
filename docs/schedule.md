# 定时任务、日志与互斥

## 先试一条 · 定时任务的时间该怎么对

```bash
date '+%F %T %z'
```

%F 是日期，%T 是时分秒，%z 是时区偏移。先和任务使用的时区对照，再排查为什么日志里差了八小时。

[需要先补基础？01 · 第一次打开终端](./start.md)

## 本章要解决的问题

定时任务常因工作目录、时区或 PATH 与交互环境不同而失败。先手动跑通，并让每次执行留下时间和状态。

## 模拟精简环境

### 逐步说明

**1**  `date -Is`

-I 用 ISO 格式，s 精确到秒。末尾如 +08:00 表示与 UTC 的偏移。

**2**  `date -u`

-u 按 UTC 展示同一时刻。对齐跨时区日志时先统一时区。

**3**  `crontab -l`

-l 查看个人定时计划。no crontab for ... 表示当前用户尚未创建计划。

**4**  `env -i HOME="$HOME" PATH=/usr/bin:/bin /bin/bash -c 'pwd; command -v python3'`

-i 从空环境开始，仅保留指定的 HOME 和 PATH。比较输出和交互终端的 Python 路径，定位环境依赖。

### 完整示例

```bash
date -Is
date -u
crontab -l
env -i HOME="$HOME" PATH=/usr/bin:/bin /bin/bash -c 'pwd; command -v python3'
```

**结果与注意事项**


crontab -e 编辑个人计划。五个时间字段依次是分、时、日、月、星期。下面一行放入 crontab 前替换路径并建立日志目录。

## 每天两点十分验收

### 逐步说明

**1**  `# crontab 示例，复制时去掉开头的注释标记`

这是配置文件练习。先在终端核对 /home/demo/qc 和 run.sh 是否存在，再用 crontab -e 打开个人配置。

**2**  `# 10 2 * * * cd /home/demo/qc && /usr/bin/flock -n run.lock /bin/bash run.sh >>run.log 2>&1`

前五段表示每天 02 时 10 分。cd 成功后 flock -n 尝试独占锁，拿到锁才执行脚本，两路输出追加到 run.log。保存后用 crontab -l 复核。

### 完整示例

```bash
# crontab 示例，复制时去掉开头的注释标记
# 10 2 * * * cd /home/demo/qc && /usr/bin/flock -n run.lock /bin/bash run.sh >>run.log 2>&1
```

**结果与注意事项**


flock -n 遇到锁立即返回，防止同一锁路径上的合作任务重叠。锁冲突需要监控。用 tail -F 跟随轮转日志，用 zgrep ERROR run.log.1.gz 查历史。

## 单独练习 · 明确计划使用的时区

输出形如 2026-12-27 02:10:00 +0800。该变量只对本次 date 有效。

```bash
TZ=Asia/Shanghai date '+%F %T %z'
```
