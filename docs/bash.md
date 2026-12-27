# Bash 编程与调试

## 先试一条 · 变量为什么前面有美元符号

```bash
batch=demo; echo "$batch"
```

分号分开两条命令。左边保存字符串，右边使用美元符号取值，显示 demo。写成 echo batch 就只会显示字面名称。

[需要先补基础？02 · 建目录、找文件、复制和改名](./walk.md)

## 本章要解决的问题

把反复执行的检查写成脚本，约定 0 表示满足条件，1 表示数据不合格，2 表示使用方式或目录有误。

## 写一个可重复运行的检查器

### 逐步说明

**1**  `work=$(mktemp -d)`

建立临时项目目录，打印 echo "$work" 可查看位置。

**2**  `cat > "$work/check.sh" <<'BASH'`

用带引号的 here-document 生成脚本。直到单独一行 BASH 之前，变量都按字面写入，留到脚本运行时展开。

**3**  `#!/usr/bin/env bash`

指定从 PATH 查找 Bash，直接执行脚本时由系统识别这一行。

**4**  `set -u`

-u 让读取未设置的普通变量报错，可及时发现参数拼写错误。

**5**  `check() {`

定义 check 函数。此处只登记函数，执行到后面的调用才开始检查。

**6**  `local root=$1 name`

将函数的第一个参数保存为局部变量 root，同时声明局部变量 name。

**7**  `local -a required=(images labels)`

-a 声明索引数组。此处包含 images 和 labels 两个必需目录名。

**8**  `for name in "${required[@]}"; do`

逐项遍历数组。带双引号的数组展开保留每个元素的边界。

**9**  `if [[ ! -d "$root/$name" ]]; then`

-d 判断是否为目录，前面的 ! 取反。缺少 images 时第一次循环便进入分支。

**10**  `printf 'missing %s\n' "$name" >&2`

把缺少的目录名填到 %s，输出到标准错误，避免混入正常数据。

**11**  `return 1`

立即结束函数并返回 1。因此一次只报告第一个缺失目录。

**12**  `fi`

结束条件分支。目录存在时跳到这里继续下一轮。

**13**  `done`

结束循环。两次检查均通过时函数正常结束。

**14**  `}`

结束函数定义，下一条语句开始执行主流程。

**15**  `[[ $# == 1 && -d $1 ]] || exit 2`

要求恰好一个参数且它是目录。否则 exit 2，便于区分调用错误和检查未通过。

**16**  `check "$1"`

传入脚本的第一个参数并执行函数。末条命令状态成为脚本退出码。

**17**  `BASH`

关闭文本输入。这个标记需独占一行，与开头使用的名字一致。

**18**  `bash -n "$work/check.sh"`

-n 只检查 Bash 语法。无报错不代表目录规则正确，还要跑以下两个用例。

**19**  `bash "$work/check.sh" "$work" || echo "rc=$?"`

传入空项目目录。检查失败时 || 右侧打印 rc=1，错误流显示 missing images。

**20**  `mkdir "$work"/{images,labels}`

花括号展开为两个路径，一次创建 images 和 labels。

**21**  `bash "$work/check.sh" "$work" && echo OK`

再次运行。&& 仅在返回 0 时输出 OK，验证成功分支。

### 完整示例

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

**结果与注意事项**


第一遍缺 images，第二遍输出 OK。$# 是参数个数，$1 是第一个参数，双引号中的 $@ 保留各参数边界。bash -n 只查语法，bash -x 显示展开值，含密钥时避免使用。

## 读取清单并清理临时文件

### 逐步说明

**1**  `tmp=$(mktemp) || exit 1`

创建临时清单文件，失败时退出当前子 Shell。

**2**  `trap 'rm -f -- "$tmp"' EXIT`

用 EXIT 注册清理动作。单引号把变量展开放到退出时，rm -f 只移除这一个临时文件。

**3**  `printf 'a b\nc' > "$tmp"`

写入两行。第一行有空格，第二行只有 c，刻意不在末尾加换行。

**4**  `n=0`

把计数器初始化为整数形式的 0。

**5**  `while IFS= read -r item || [[ -n $item ]]; do`

IFS= 保留首尾空白，-r 保留反斜杠。末行无换行时 read 可能失败，-n 判断残留内容仍需处理。

**6**  `n=$((n+1))`

算术展开让计数器加一，第一次得到 1。

**7**  `printf '%d %s\n' "$n" "$item"`

%d 输出行号，%s 输出内容。首条应显示 1 a b。

**8**  `done < "$tmp"`

把整个循环的输入重定向到清单文件，循环内的变量更新会在本子 Shell 保留。

**9**  `echo "$n"`

打印最终条数。这里得到 2，若只用 wc -l 则只数到一个换行。

### 完整示例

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

**结果与注意事项**


输出两条，最后一行没有换行也保留。重定向让循环留在当前 Shell。set -e 在条件和部分管道里有例外，关键步骤显式检查退出状态。

## 单独练习 · 给缺失参数设置默认值

demo 占据脚本名位置，第一个位置参数没有值，所以打印 100。末尾再传 12 就会打印 12。

```bash
bash -c 'echo "${1:-100}"' demo
```
