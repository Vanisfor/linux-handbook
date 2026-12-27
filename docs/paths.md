# 目录、路径与挂载点

/ 是目录树起点，~ 通常展开为自己的家目录。/etc 放系统配置，/var 放日志等变化数据，/usr 放程序和库，/opt 常放附加软件，/tmp 可能被清理。/proc 和 /sys 展示运行状态，/dev 提供设备入口。

## 不确定自己在哪台机器

```bash
hostname
whoami
pwd -P
ls -lah ~
(cd /etc && pwd)
pwd
```

括号启动子 Shell，里面的 cd 不改变外部目录。点表示当前目录，双点表示上级，cd - 回到上次位置。以点开头的名字默认隐藏。

## 文件实际写到哪里

```bash
findmnt -T "$HOME"
lsblk -f
df -hT "$HOME"
```

findmnt 显示路径所属挂载点。lsblk 展示块设备层级，网络挂载可能不在其中。多个目录可能共享同一份磁盘额度。
