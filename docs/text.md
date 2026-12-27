# grep、sed、awk 与正则

用同一份日志回答三个问题，哪里出错、哪个批次最多、处理了多少条。

## 定位上下文

```bash
log=$(mktemp)
printf '%s\n' 'INFO A 10' 'ERROR B 3' 'WARN A 2' 'ERROR B 7' > "$log"
head -n 2 "$log"
tail -n 2 "$log"
grep -nE -C 1 '^(ERROR|WARN) ' "$log"
sed -n '2,3p' "$log"
sed 's/^ERROR/FAIL/' "$log"
```

^ 锚定行首，$ 锚定行尾，点匹配单字符，星号让前项重复零次或更多。grep -F 按字面查，-v 反选。sed 默认只改输出。大文件用 less 分页。

## 分组统计

```bash
cut -d ' ' -f2 "$log" | sort | uniq -c | sort -nr
awk '$1=="ERROR" {sum[$2]+=$3} END{for(k in sum) print k,sum[k]}' "$log"
tr '[:lower:]' '[:upper:]' < "$log"
wc -l "$log"
```

A、B 各两行，B 的错误数合计 10。uniq 只合并相邻重复。awk 默认按空白分字段，$0 是整行，NR 是行号，NF 是字段数。带引号和逗号的 CSV 用专用解析器。
