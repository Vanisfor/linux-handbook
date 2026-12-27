# 文件类型、链接与 inode

目录保存名字到 inode 的映射。硬链接共享同一个 inode，软链接保存目标路径。跨文件系统不能创建普通硬链接。

## 做一次断链实验

```bash
(
  d=$(mktemp -d) && cd "$d" || exit 1
  echo hello > original
  ln original hard
  ln -s original soft
  ls -li
  mv original renamed
  cat hard
  test -L soft && test ! -e soft && echo dangling
)
```

hard 仍能读出 hello。soft 仍存在但目标路径已失效。删除最后一个硬链接后，若进程还持有文件描述符，空间可能暂时不释放。

## 读懂文件类型

```bash
ls -ld /tmp /dev/null /dev/zero
stat /etc/hosts
file /bin/sh
```

长列表首字符 d 为目录，l 为软链接，c 为字符设备，b 为块设备，p 为命名管道，s 为套接字，短横线为普通文件。ctime 是元数据变更时间。
