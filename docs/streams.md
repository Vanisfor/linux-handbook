# 引号、管道与退出码

每个进程通常有标准输入 0、标准输出 1 和错误输出 2。管道默认只连接前一条的 1 与下一条的 0。

## 把日志和数据分开

```bash
(
  cd "$(mktemp -d)" || exit 1
  printf 'a b\n' > data
  cat data missing > good 2> errors
  echo "$?"
  cat < good | tee copy
  cat errors
)
```

cat 能输出有效内容同时返回失败。> 截断，>> 追加。先写 >run.log 再写 2>&1 才能把两路都送到同一文件。切勿把输入文件同时当重定向目标。

## 找出管道中途失败

```bash
(
  set -o pipefail
  false | cat
  echo "status=$? stages=${PIPESTATUS[*]}"
  x='one two'
  printf '%s\n' '$x' "$x" "$(date +%F)"
)
```

应看到 status=1 stages=1 0。下一条命令会刷新状态。单引号保留原文，双引号展开变量并保留边界。&& 在成功时继续，|| 在失败时继续。
