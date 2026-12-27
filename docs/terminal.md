# 终端、帮助与编辑器

命令通常由程序名、选项和参数组成。遇到陌生命令，先分辨别名、函数、内建命令和可执行文件。

## 现场查用法

```bash
type -a ls cd
help cd
ls --help | head
man 1 find
```

man 中按 / 输入关键词，n 看下一处，q 退出。Tab 补全，Ctrl+R 搜历史，Ctrl+A 和 Ctrl+E 跳行首行尾，Ctrl+U 清掉光标之前的内容。

## 编辑临时配置

```bash
f=$(mktemp)
printf 'workers=2\n' > "$f"
vim "$f"
cat "$f"
```

按 i 进入插入，Esc 回普通模式，/workers 搜索，dd 剪切行，p 粘贴，u 撤销，输入 :wq 保存退出或 :q! 放弃。nano 可用 Ctrl+O 写入、回车确认、Ctrl+X 退出。
