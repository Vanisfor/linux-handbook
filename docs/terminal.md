# 终端、帮助与编辑器

## 先试一条 · 命令是内置的还是单独的文件

```bash
type cd
```

若在 Bash 中看到 cd is a shell builtin，说明切换目录是 Shell 自己完成的。继续输入 type ls 比较结果。

[需要先补基础？01 · 第一次打开终端](./start.md)

## 本章要解决的问题

命令通常由程序名、选项和参数组成。遇到陌生命令，先分辨别名、函数、内建命令和可执行文件。

## 现场查用法

### 逐步说明

**1**  `type -a ls cd`

-a 列出所有候选。若 ls 是别名，输出会显示附加选项。cd 通常是内建命令。

**2**  `help cd`

用 Bash 内建帮助查 cd。看到 -P 可知它按物理目录处理软链接。

**3**  `ls --help | head`

--help 查看 GNU ls 的参数摘要，head 只显示前十行。方括号通常表示可选项。

**4**  `man 1 find`

打开手册第 1 节的 find 命令。输入 /-mtime 再回车定位按时间查找的说明，按 q 返回。

### 完整示例

```bash
type -a ls cd
help cd
ls --help | head
man 1 find
```

**结果与注意事项**


man 中按 / 输入关键词，n 看下一处，q 退出。Tab 补全，Ctrl+R 搜历史，Ctrl+A 和 Ctrl+E 跳行首行尾，Ctrl+U 清掉光标之前的内容。

## 编辑临时配置

### 逐步说明

**1**  `f=$(mktemp)`

创建临时文件，路径保存进 f。用 echo "$f" 确认编辑目标。

**2**  `printf 'workers=2\n' > "$f"`

写入一行 workers=2。单引号保护格式串，printf 会解释换行转义。

**3**  `vim "$f"`

用 Vim 打开文件。按 $ 跳到行尾，输入 r4 将 2 换成 4，再输入 :wq 并回车。

**4**  `cat "$f"`

重新读取磁盘内容。保存成功应看到 workers=4，若仍为 2，检查是否放弃了修改。

### 完整示例

```bash
f=$(mktemp)
printf 'workers=2\n' > "$f"
vim "$f"
cat "$f"
```

**结果与注意事项**


按 i 进入插入，Esc 回普通模式，/workers 搜索，dd 剪切行，p 粘贴，u 撤销，输入 :wq 保存退出或 :q! 放弃。nano 可用 Ctrl+O 写入、回车确认、Ctrl+X 退出。

## 单独练习 · 不用编辑器预览行号

-b a 表示所有行都编号，输出中 alpha 对应 1，beta 对应 2。

```bash
printf 'alpha\nbeta\n' | nl -ba
```
