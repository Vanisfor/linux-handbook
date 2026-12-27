# 文件类型、链接与 inode

## 先试一条 · 名字指向的文件编号是什么

```bash
ls -i /etc/hosts
```

-i 在文件名前显示 inode 编号。相同文件系统里不同名称可能共享一个编号，下面用两个名字试验。

[需要先补基础？02 · 建目录、找文件、复制和改名](./walk.md)

## 本章要解决的问题

目录保存名字到 inode 的映射。硬链接共享同一个 inode，软链接保存目标路径。跨文件系统不能创建普通硬链接。

## 做一次断链实验

### 逐步说明

**1**  `d=$(mktemp -d) && cd "$d" || exit 1`

创建并进入临时目录。任一步失败就中止子 Shell，避免在原位置创建链接。

**2**  `echo hello > original`

创建 original，写入 hello 和换行，后续两个链接都将读到这份内容。

**3**  `ln original hard`

创建名为 hard 的硬链接。此时同一文件有两个目录项，改写任意一端都会影响另一端。

**4**  `ln -s original soft`

-s 创建软链接。soft 保存相对于链接所在目录的路径 original。

**5**  `ls -li`

-l 查看详情，-i 显示 inode。hard 与 original 首列相同且链接数为 2，soft 单独占用一个 inode。

**6**  `mv original renamed`

把 original 改名为 renamed。硬链接引用的文件仍在，软链接内部记录的名字不会自动更新。

**7**  `cat hard`

从硬链接读取内容，预期输出 hello。

**8**  `test -L soft && test ! -e soft && echo dangling`

-L 检查链接自身，! -e 检查目标不存在。两个条件都成立时打印 dangling。

### 完整示例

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

**结果与注意事项**


hard 仍能读出 hello。soft 仍存在但目标路径已失效。删除最后一个硬链接后，若进程还持有文件描述符，空间可能暂时不释放。

## 读懂文件类型

### 逐步说明

**1**  `ls -ld /tmp /dev/null /dev/zero`

-d 让 ls 展示 /tmp 自身。对比第一列，目录以 d 开头，两个字符设备以 c 开头。

**2**  `stat /etc/hosts`

查看大小、inode、权限与时间戳。Modify 表示内容更新时间，Change 反映文件状态变化。

**3**  `file /bin/sh`

识别 /bin/sh 类型。若输出 symbolic link to dash，使用 Bash 数组的脚本应明确交给 Bash。

### 完整示例

```bash
ls -ld /tmp /dev/null /dev/zero
stat /etc/hosts
file /bin/sh
```

**结果与注意事项**


长列表首字符 d 为目录，l 为软链接，c 为字符设备，b 为块设备，p 为命名管道，s 为套接字，短横线为普通文件。ctime 是元数据变更时间。

## 单独练习 · 只看硬链接数量

%h 表示硬链接计数。结果为 1 时，当前文件只有一个硬链接。

```bash
stat -c '%h' /etc/hosts
```
