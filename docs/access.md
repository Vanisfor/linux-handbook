# 用户、权限与 ACL

权限分属主、属组、其他人三组。r、w、x 权重分别为 4、2、1。目录的 x 允许穿过，r 允许列名，创建和删除目录项通常需要父目录的 w 和 x。

## 定位 Permission denied

```bash
id
id -u
groups
getent passwd "$(id -u)"
namei -l "$HOME/.bashrc"
getfacl "$HOME"
```

逐层找缺少 x 的父目录，再查 ACL 的有效权限。遇到 expected uid 时对比进程 UID、文件属主与运行环境约定。工具缺失可先用 ls -ld 分层查。

## 练习最小权限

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

640 表示本人读写、组只读。umask 会屏蔽请求的权限位。共享目录的 setgid 可让新文件继承组，/tmp 常见的 sticky 位限制他人删除文件。不要用递归 777 修复身份问题。
