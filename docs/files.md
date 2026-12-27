# 创建、复制、查找与清理

以下练习在同一 Bash 会话运行。只在新建的临时目录内修改文件。

## 建立工作区

```bash
lab=$(mktemp -d)
mkdir -p "$lab"/{raw,out,logs}
printf 'a\n' > "$lab/raw/frame 1.txt"
cp -iv -- "$lab/raw/frame 1.txt" "$lab/out/"
mv -i "$lab/out/frame 1.txt" "$lab/out/result.txt"
diff -u "$lab/raw/frame 1.txt" "$lab/out/result.txt"
```

花括号一次展开三个名字。双引号保护含空格路径，-- 结束选项解析。diff 返回 0 表示一致，1 表示存在差异，超过 1 表示出错。

## 筛选与批量操作

```bash
find "$lab" -type f \( -iname '*.txt' -o -iname '*.json' \) -print
find "$lab" -type f -empty
find "$lab" -type f -mmin -30 -exec stat -c '%s %n' {} +
find "$lab" -type f -print0 | xargs -0 -r wc -c
rm -i -- "$lab/out/result.txt"
rmdir "$lab/out"
```

单引号让 find 自己匹配通配符。NUL 分隔可处理空格和换行。删除前逐项确认，rmdir 只接受空目录。GNU 专有参数在 Mac 上可能不同。
