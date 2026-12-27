# 用户、权限与 ACL

## 先试一条 · 我要核对哪个用户编号

```bash
id -u
```

-u 只查当前有效用户的数字编号。假设输出 1001，程序要求 1000，两者就不一致。先确认登录环境，不用改权限。

[需要先补基础？01 · 第一次打开终端](./start.md)

## 本章要解决的问题

权限分属主、属组、其他人三组。r、w、x 权重分别为 4、2、1。目录的 x 允许穿过，r 允许列名，创建和删除目录项通常需要父目录的 w 和 x。

## 定位 Permission denied

### 逐步说明

**1**  `id`

查账号、主组和附加组。例如 uid=1001(analyst) gid=1001(analyst) 表示用户与主组编号都为 1001。

**2**  `id -u`

只打印有效 UID。程序要求 1000 而这里得到 1001 时，先核对运行账号。

**3**  `groups`

列出所属组。若目录要求 qc 组，确认输出包含 qc，刚加入组后可能需要重新登录。

**4**  `getent passwd "$(id -u)"`

内层 id -u 先得到编号，外层从账号数据库查对应记录。末尾两项通常是家目录和登录 Shell。

**5**  `namei -l "$HOME/.bashrc"`

-l 逐层显示权限、属主和属组。若中间目录对当前身份没有 x，即便末尾文件可读也打不开。

**6**  `getfacl "$HOME"`

读取家目录的访问控制列表。若出现 effective 字段，按实际生效的权限判断。

### 完整示例

```bash
id
id -u
groups
getent passwd "$(id -u)"
namei -l "$HOME/.bashrc"
getfacl "$HOME"
```

**结果与注意事项**


逐层找缺少 x 的父目录，再查 ACL 的有效权限。遇到 expected uid 时对比进程 UID、文件属主与运行环境约定。工具缺失可先用 ls -ld 分层查。

## 练习最小权限

### 逐步说明

**1**  `umask 027`

设置当前子 Shell 的权限掩码。一般新文件从 666 屏蔽 027 得到 640，新目录从 777 得到 750。

**2**  `d=$(mktemp -d) || exit 1`

-d 创建私有临时目录，路径存入 d。失败时 exit 1 终止本次子 Shell。

**3**  `touch "$d/report"`

创建空文件 report。目标已存在时会更新时间戳，不会清空内容。

**4**  `chmod 640 "$d/report"`

调整权限。6 是读加写，4 是只读，0 禁止其他用户访问。

**5**  `stat -c '%a %U %G' "$d/report"`

-c 指定格式，%a、%U、%G 分别输出八进制权限、用户名和组名。例如 640 analyst analyst。

**6**  `ls -ld /tmp`

-d 查看目录自身，-l 展示长格式。末尾 t 表示 sticky 位与其他人的执行位同时开启。

### 完整示例

```bash
(
  umask 027
  d=$(mktemp -d) || exit 1
  touch "$d/report"
  chmod 640 "$d/report"
  stat -c '%a %U %G' "$d/report"
  ls -ld /tmp
)
```

**结果与注意事项**


640 表示本人读写、组只读。umask 会屏蔽请求的权限位。共享目录的 setgid 可让新文件继承组，/tmp 常见的 sticky 位限制他人删除文件。不要用递归 777 修复身份问题。

## 单独练习 · 判断当前身份能否进入目录

第一个条件确认目录存在，第二个检查搜索权限。自己的家目录通常输出 enter。

```bash
if test -d "$HOME" && test -x "$HOME"; then echo enter; else echo blocked; fi
```
