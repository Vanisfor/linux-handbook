# 启动、服务与运行日志

## 先试一条 · 机器运行多久了

```bash
uptime -p
```

-p 把开机时长写成易读文字。例如 up 2 hours 表示系统启动已有两小时，不能据此推断当前任务跑了多久。

[需要先补基础？01 · 第一次打开终端](./start.md)

## 本章要解决的问题

典型物理机由固件启动引导程序，加载内核与初始内存文件系统，再挂载真正的根目录，由 PID 1 管理用户空间。容器常直接启动应用。

## 系统启动到哪一步

### 逐步说明

**1**  `uptime`

读开机时长和最近 1、5、15 分钟平均负载。例如 up 3 days 说明系统连续运行约三天。

**2**  `ps -p 1 -o comm=`

-p 1 查询第一个进程，comm= 省略表头。若输出 bash，则当前环境可能没有 systemd 管理器。

**3**  `systemctl get-default`

查询默认启动目标。graphical.target 通常包含图形登录，multi-user.target 常见于服务器。

**4**  `systemctl --failed`

筛选失败单元。若看到 ssh.service，下一步查看它的 status。空列表表示当前没有被标为失败的单元。

**5**  `systemd-analyze blame | head`

blame 按启动耗时排序，head 默认取前十行。靠前的服务值得调查，但可能与其他服务同时启动。

### 完整示例

```bash
uptime
ps -p 1 -o comm=
systemctl get-default
systemctl --failed
systemd-analyze blame | head
```

**结果与注意事项**


后三条适用于 systemd 主机。blame 的耗时可能重叠，不能直接求和。multi-user.target 常用于无桌面的服务器。

## 服务启动失败

### 逐步说明

**1**  `systemctl status ssh --no-pager`

读取服务状态，--no-pager 直接打印。active (running) 表示正在运行，failed 时记录退出原因。

**2**  `systemctl cat ssh`

合并展示服务定义及覆盖文件。定位 ExecStart，确认真正执行的程序和参数。

**3**  `journalctl -u ssh -b -n 30 --no-pager`

-u 限制服务，-b 限制本次启动，-n 30 取最近 30 条。找失败之前的第一条具体错误。

### 完整示例

```bash
systemctl status ssh --no-pager
systemctl cat ssh
journalctl -u ssh -b -n 30 --no-pager
```

**结果与注意事项**


服务名也可能为 sshd。先看退出码，再核对 ExecStart、用户和工作目录。start 影响当前运行，enable 设置启动关联。远程排查时保留现有连接。

## 单独练习 · 查看上一次启动的警告

负一选择上一次启动，warning 包含更严重的级别。最多显示五条，需要保留历史日志的 systemd 主机。

```bash
journalctl -b -1 -p warning -n 5 --no-pager
```
