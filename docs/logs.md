# 03 · 从日志中找到失败的样本

日志是程序运行时写下的记录。遇到“这批任务失败了”，先找**哪条记录出错、前后发生了什么、相同错误出现几次**。以下例子在 Linux Bash 中依次执行，不需要上一课的文件。

## 准备四行可核对的日志

```bash
log=$(mktemp)
printf '%s\n' 'INFO 001 ready' 'ERROR 002 missing_mask' 'INFO 003 ready' 'ERROR 004 missing_mask' > "$log"
cat -n "$log"
```

mktemp 创建临时文件。printf 为每个字符串写一行。cat 的 -n 给每行加编号，编号只显示在屏幕上。

```text
     1  INFO 001 ready
     2  ERROR 002 missing_mask
     3  INFO 003 ready
     4  ERROR 004 missing_mask
```

每行按空格分成三个字段，分别是日志级别、样本编号、事件。这里 missing_mask 表示程序报告缺少掩码，仍需检查路径配置和文件是否存在。

## head 与 tail · 先看小片段

```bash
head -n 1 "$log"
tail -n 2 "$log"
```

head 从开头读一行，看到 001。tail 从结尾读两行，依次看到 003 和 004。同样的 -n 在这两个命令中指定行数，和 cat 的编号功能不同。

要持续观察正在写入的日志，可以单独执行 `tail -f "$log"`。终端会等待新内容，按 Ctrl + C 退出。这里是静态样本，不会自己产生新行。

## grep · 按内容筛选

语法为 `grep [选项] '查找内容' 文件`。先试最常用的固定文本查找。

```bash
grep -nF 'ERROR' "$log"
```

-n 显示原行号，-F 按字面查找，避免把点号等符号解释成特殊规则。

```text
2:ERROR 002 missing_mask
4:ERROR 004 missing_mask
```

如果只想看 002 附近发生了什么，试下面这一条。

```bash
grep -n -C 1 '002' "$log"
```

-C 1 把前后各一行也显示出来。只有冒号所在的第 2 行匹配，带短横线的行提供上下文。

```text
1-INFO 001 ready
2:ERROR 002 missing_mask
3-INFO 003 ready
```

## 管道 · 把结果交给下一条命令

```bash
grep '^ERROR ' "$log" | wc -l
```

先执行左边，^ 表示行首，只留下以 ERROR 加空格开头的行。竖线把左边的正常输出送到右边。wc -l 统计换行，得到 2。

如果只想计数，也可以用 `grep -c '^ERROR ' "$log"`。注意这是命中行数，同一样本可能报错多次。

## awk · 导出需要复查的 ID

```bash
ids=$(mktemp)
awk '$1=="ERROR" {print $2}' "$log" > "$ids"
cat "$ids"
```

awk 默认按空白切列。$1 是第一列，双等号判断是否相同，花括号内的 print $2 只打印第二列。单引号防止 Bash 提前展开美元符号。输出应是两行，分别为 002、004，前导零保留。

## 没有输出等于没有错误吗

```bash
grep -F 'TIMEOUT' "$log"
echo "$?"
```

第二行要紧跟第一行。这里显示 1，表示成功查过但未命中。0 表示找到；GNU grep 返回 2 时表示命令遇到错误，例如路径写错。管道默认只给出最后一段的状态，见[管道失败实验](./streams.md)。

**自己试试**：把 ERROR 换成 INFO，预测导出的编号，再运行 awk 核对。应得到 001 和 003。

[下一课 · 先查有没有工具，再看 apt 怎么装](./apt.md)
