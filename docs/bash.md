# Bash 编程与调试

把反复执行的检查写成脚本，约定 0 表示满足条件，1 表示数据不合格，2 表示使用方式或目录有误。

## 写一个可重复运行的检查器

```bash
work=$(mktemp -d)
cat > "$work/check.sh" <<'BASH'
#!/usr/bin/env bash
set -u
check() {
  local root=$1 name
  local -a required=(images labels)
  for name in "${required[@]}"; do
    if [[ ! -d "$root/$name" ]]; then
      printf 'missing %s\n' "$name" >&2
      return 1
    fi
  done
}
[[ $# == 1 && -d $1 ]] || exit 2
check "$1"
BASH
bash -n "$work/check.sh"
bash "$work/check.sh" "$work" || echo "rc=$?"
mkdir "$work"/{images,labels}
bash "$work/check.sh" "$work" && echo OK
```

第一遍缺 images，第二遍输出 OK。$# 是参数个数，$1 是第一个参数，双引号中的 $@ 保留各参数边界。bash -n 只查语法，bash -x 显示展开值，含密钥时避免使用。

## 读取清单并清理临时文件

```bash
(
  tmp=$(mktemp) || exit 1
  trap 'rm -f -- "$tmp"' EXIT
  printf 'a b\nc' > "$tmp"
  n=0
  while IFS= read -r item || [[ -n $item ]]; do
    n=$((n+1))
    printf '%d %s\n' "$n" "$item"
  done < "$tmp"
  echo "$n"
)
```

输出两条，最后一行没有换行也保留。重定向让循环留在当前 Shell。set -e 在条件和部分管道里有例外，关键步骤显式检查退出状态。
