# grep、sed、awk 与正则

## 先试一条 · 如何只读第一行

```bash
head -n 1 /etc/os-release
```

head 从开头读取，-n 1 限制一行。常见结果包含发行版名称。后面换成日志路径就是相同操作。

[需要先补基础？03 · 从日志中找到失败的样本](./logs.md)

## 本章要解决的问题

用同一份日志回答三个问题，哪里出错、哪个批次最多、处理了多少条。

## 定位上下文

### 逐步说明

**1**  `log=$(mktemp)`

创建空日志并保存路径。后续两组练习用同一个 log 变量，换终端需重新初始化。

**2**  `printf '%s\n' 'INFO A 10' 'ERROR B 3' 'WARN A 2' 'ERROR B 7' > "$log"`

%s 每次接收一个字符串，反斜杠 n 负责换行。生成四行，三列依次是级别、批次、数量。

**3**  `head -n 2 "$log"`

-n 2 读取开头两行，应看到 INFO A 10 与 ERROR B 3。适合快速核对字段顺序。

**4**  `tail -n 2 "$log"`

-n 2 查看最后两行，应看到 WARN A 2 与 ERROR B 7。跟踪持续写入时可以改用 tail -f。

**5**  `grep -nE -C 1 '^(ERROR|WARN) ' "$log"`

-n 显示行号，-E 开启扩展正则，-C 1 附带前后一行。第 2、3、4 行命中，第 1 行只是上下文。

**6**  `sed -n '2,3p' "$log"`

-n 关闭默认打印，2,3p 指定只打印第 2 到第 3 行，两端都包含。

**7**  `sed 's/^ERROR/FAIL/' "$log"`

s 表示替换，^ 限定行首。第 2 行显示 FAIL B 3，原文件仍保存 ERROR B 3。

### 完整示例

```bash
log=$(mktemp)
printf '%s\n' 'INFO A 10' 'ERROR B 3' 'WARN A 2' 'ERROR B 7' > "$log"
head -n 2 "$log"
tail -n 2 "$log"
grep -nE -C 1 '^(ERROR|WARN) ' "$log"
sed -n '2,3p' "$log"
sed 's/^ERROR/FAIL/' "$log"
```

**结果与注意事项**


^ 锚定行首，$ 锚定行尾，点匹配单字符，星号让前项重复零次或更多。grep -F 按字面查，-v 反选。sed 默认只改输出。大文件用 less 分页。

## 分组统计

### 逐步说明

**1**  `cut -d ' ' -f2 "$log" | sort | uniq -c | sort -nr`

cut 用空格分列并取第 2 列。sort 把相同值排在一起，uniq -c 计次，sort -nr 按次数从大到小排列。A 和 B 各 2 次。

**2**  `awk '$1=="ERROR" {sum[$2]+=$3} END{for(k in sum) print k,sum[k]}' "$log"`

只在第 1 列等于 ERROR 时，以第 2 列为键累加第 3 列。END 在输入结束后打印 B 10，即 3 加 7。

**3**  `tr '[:lower:]' '[:upper:]' < "$log"`

把小写字符转成大写，< 从文件读取。这里已全是大写。用 printf 'warn' | tr '[:lower:]' '[:upper:]' 可看到 WARN。

**4**  `wc -l "$log"`

-l 统计换行符数量，输出 4 和文件路径。末尾没有换行时会少算最后一条记录。

### 完整示例

```bash
cut -d ' ' -f2 "$log" | sort | uniq -c | sort -nr
awk '$1=="ERROR" {sum[$2]+=$3} END{for(k in sum) print k,sum[k]}' "$log"
tr '[:lower:]' '[:upper:]' < "$log"
wc -l "$log"
```

**结果与注意事项**


A、B 各两行，B 的错误数合计 10。uniq 只合并相邻重复。awk 默认按空白分字段，$0 是整行，NR 是行号，NF 是字段数。带引号和逗号的 CSV 用专用解析器。

## 单独练习 · 只看真正匹配的行

行首锚点排除出现在消息中间的 ERROR，唯一输出为 2:ERROR bad。

```bash
printf 'INFO ok\nERROR bad\n' | grep -n '^ERROR'
```
