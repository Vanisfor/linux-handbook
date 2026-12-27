# 创建、复制、查找与清理

## 先试一条 · 我站在哪里开始找

```bash
ls -A
```

不写路径默认查看当前目录。大写 A 会包含隐藏文件并省略点与双点。若目录为空，可能直接回到提示符。

[需要先补基础？02 · 建目录、找文件、复制和改名](./walk.md)

## 本章要解决的问题

以下练习在同一 Bash 会话运行。只在新建的临时目录内修改文件。

## 建立工作区

### 逐步说明

**1**  `lab=$(mktemp -d)`

用 mktemp -d 创建不重名目录，命令替换把路径存到 lab。运行 echo "$lab" 可看到类似 /tmp/tmp.ABC123 的路径。

**2**  `mkdir -p "$lab"/{raw,out,logs}`

-p 自动创建缺少的父目录。花括号展开后一次建立 raw、out、logs 三个子目录。

**3**  `printf 'a\n' > "$lab/raw/frame 1.txt"`

向含空格的文件名写入 a 和一个换行。> 会覆盖同名文件，双引号确保路径作为一个参数传入。

**4**  `cp -iv -- "$lab/raw/frame 1.txt" "$lab/out/"`

复制文件。-i 在覆盖前询问，-v 打印来源与去向，-- 结束选项。原件留在 raw 里。

**5**  `mv -i "$lab/out/frame 1.txt" "$lab/out/result.txt"`

移动并改名。-i 防止静默覆盖。执行后 out 下的文件名变为 result.txt。

**6**  `diff -u "$lab/raw/frame 1.txt" "$lab/out/result.txt"`

按行比较原件和副本。-u 展示带上下文的差异，内容相同则无输出。若改写副本，会出现减号和加号开头的行。

### 完整示例

```bash
lab=$(mktemp -d)
mkdir -p "$lab"/{raw,out,logs}
printf 'a\n' > "$lab/raw/frame 1.txt"
cp -iv -- "$lab/raw/frame 1.txt" "$lab/out/"
mv -i "$lab/out/frame 1.txt" "$lab/out/result.txt"
diff -u "$lab/raw/frame 1.txt" "$lab/out/result.txt"
```

**结果与注意事项**


花括号一次展开三个名字。双引号保护含空格路径，-- 结束选项解析。diff 返回 0 表示一致，1 表示存在差异，超过 1 表示出错。

## 筛选与批量操作

### 逐步说明

**1**  `find "$lab" -type f \( -iname '*.txt' -o -iname '*.json' \) -print`

从 lab 递归寻找普通文件。-iname 忽略大小写，-o 表示或，转义括号限定条件范围。这里应找到两个 txt 文件。

**2**  `find "$lab" -type f -empty`

-empty 筛出零字节普通文件。本例没有输出。先执行 touch "$lab/raw/empty.txt" 再试就能看到路径。

**3**  `find "$lab" -type f -mmin -30 -exec stat -c '%s %n' {} +`

-mmin -30 表示近 30 分钟修改。-exec 把匹配项分批传给 stat，{} 是路径位置，+ 允许批量处理。示例文件各为 2 字节。

**4**  `find "$lab" -type f -print0 | xargs -0 -r wc -c`

-print0 和 -0 用空字符交接路径，-r 避免空输入仍运行。wc -c 统计字节，未添加其他文件时合计 4。

**5**  `rm -i -- "$lab/out/result.txt"`

交互删除副本。确认路径后输入 y，输入 n 则保留文件。原始文件不受影响。

**6**  `rmdir "$lab/out"`

只删除空目录。若上一步选 n，会得到 Directory not empty。先用 ls -la 核对其中的内容。

### 完整示例

```bash
find "$lab" -type f \( -iname '*.txt' -o -iname '*.json' \) -print
find "$lab" -type f -empty
find "$lab" -type f -mmin -30 -exec stat -c '%s %n' {} +
find "$lab" -type f -print0 | xargs -0 -r wc -c
rm -i -- "$lab/out/result.txt"
rmdir "$lab/out"
```

**结果与注意事项**


单引号让 find 自己匹配通配符。NUL 分隔可处理空格和换行。删除前逐项确认，rmdir 只接受空目录。GNU 专有参数在 Mac 上可能不同。

## 单独练习 · 只找大于 1 MiB 的文件

点号代表当前目录，最大深度 2。只有 ./raw/big.jpg 超过 1 MiB 时，就只输出这一条。

```bash
find . -maxdepth 2 -type f -size +1M -print
```
