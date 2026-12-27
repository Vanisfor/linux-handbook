# 引号、管道与退出码

## 先试一条 · 上一条命令成功了吗

```bash
true && echo OK
```

true 固定返回成功，两个与号让右侧只在左侧成功时执行。试把 true 换成 false，就不会打印 OK。

[需要先补基础？03 · 从日志中找到失败的样本](./logs.md)

## 本章要解决的问题

每个进程通常有标准输入 0、标准输出 1 和错误输出 2。管道默认只连接前一条的 1 与下一条的 0。

## 把日志和数据分开

### 逐步说明

**1**  `cd "$(mktemp -d)" || exit 1`

先创建独立目录再进入。若创建或切换失败，退出子 Shell，避免误写当前目录。

**2**  `printf 'a b\n' > data`

把 a、空格、b 和换行写入 data，共 4 字节。

**3**  `cat data missing > good 2> errors`

依次读两个文件。描述符 1 写入 good，描述符 2 写入 errors。第二个文件不存在，第一份内容仍会保留。

**4**  `echo "$?"`

立即读取上一条命令的退出码。GNU cat 在本例返回 1，若插入其他命令就会读到其他状态。

**5**  `cat < good | tee copy`

< 让 cat 从 good 读取，管道把内容传给 tee，同时打印 a b 并写入 copy。

**6**  `cat errors`

查看独立的错误日志。应看到 missing 与 No such file or directory 或对应的本地化提示。

### 完整示例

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

**结果与注意事项**


cat 能输出有效内容同时返回失败。> 截断，>> 追加。先写 >run.log 再写 2>&1 才能把两路都送到同一文件。切勿把输入文件同时当重定向目标。

## 找出管道中途失败

### 逐步说明

**1**  `set -o pipefail`

打开管道失败检测。任何阶段失败时，管道返回最右侧失败阶段的状态。

**2**  `false | cat`

false 返回 1，cat 读到空输入返回 0。用这条命令复现上游失败而下游成功。

**3**  `echo "status=$? stages=${PIPESTATUS[*]}"`

在同一条 echo 中展开总状态与各阶段状态。输出 status=1 stages=1 0。

**4**  `x='one two'`

把带空格的字符串赋给变量 x。等号两侧不能加空格。

**5**  `printf '%s\n' '$x' "$x" "$(date +%F)"`

按行打印三个参数。第一行保留字面量 $x，第二行为 one two，第三行为当前本地日期，例如 2026-12-27。

### 完整示例

```bash
(
  set -o pipefail
  false | cat
  echo "status=$? stages=${PIPESTATUS[*]}"
  x='one two'
  printf '%s\n' '$x' "$x" "$(date +%F)"
)
```

**结果与注意事项**


应看到 status=1 stages=1 0。下一条命令会刷新状态。单引号保留原文，双引号展开变量并保留边界。&& 在成功时继续，|| 在失败时继续。

## 单独练习 · 比较覆盖与追加

先写后追加得到两行。把第二个重定向改成单个大于号，只剩 second。

```bash
( f=$(mktemp) || exit 1; echo first > "$f"; echo second >> "$f"; cat "$f"; rm -- "$f" )
```
