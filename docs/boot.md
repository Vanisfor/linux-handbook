# 启动、服务与运行日志

典型物理机由固件启动引导程序，加载内核与初始内存文件系统，再挂载真正的根目录，由 PID 1 管理用户空间。容器常直接启动应用。

## 系统启动到哪一步

```bash
uptime
ps -p 1 -o comm=
systemctl get-default
systemctl --failed
systemd-analyze blame | head
```

后三条适用于 systemd 主机。blame 的耗时可能重叠，不能直接求和。multi-user.target 常用于无桌面的服务器。

## 服务启动失败

```bash
systemctl status ssh --no-pager
systemctl cat ssh
journalctl -u ssh -b -n 30 --no-pager
```

服务名也可能为 sshd。先看退出码，再核对 ExecStart、用户和工作目录。start 影响当前运行，enable 设置启动关联。远程排查时保留现有连接。
