# 02 · 建目录、找文件、复制和改名

**操作位置**：Linux 开发机或 WSL 的 Bash。按顺序在同一个终端运行。所有新文件都放在临时练习目录。路径中的随机后缀每次不同。

## mktemp · 准备空白工作区

```bash
lab=$(mktemp -d)
echo "$lab"
```

先看括号内。mktemp 创建临时文件，-d 表示这次建目录。美元符号加括号取出命令打印的路径，等号左边的 lab 是给路径起的名字。等号两侧不加空格。echo 把保存的值显示出来。

示例结果为 `/tmp/tmp.D7KxS2pQ8a`。**若没有打印目录或出现错误，先停下。** 后面直接用 "$lab" 就能引用你自己的路径，无需抄这个随机名字。

## cd · 移动到目标目录

```bash
cd "$lab"
pwd
```

cd 只改变当前终端站的位置，不搬动文件。pwd 应该显示刚才的临时路径。路径外面的双引号让带空格的名字保持完整。

| 写法 | 从哪里出发 | 例子 |
| --- | --- | --- |
| `/` 开头 | 根目录 | `cd /tmp` |
| 不以斜杠开头的普通名字 | 当前目录 | `cd raw` |
| `.` 和 `..` | 当前目录、上一级 | `cd ..` |
| `~` 和 `-` | 自己的家、上次所在目录 | `cd ~` 后可用 `cd -` 回来 |

表格是查阅用的。若刚才试了别的路径，执行 `cd "$lab"` 回来。

## mkdir · 给原件和结果分家

```bash
mkdir -p raw/images raw/labels out
ls
ls raw
```

mkdir 后面可以跟多个路径。-p 会补齐不存在的上级目录。第一次 ls 列出当前目录中的 out 和 raw，第二次只列 raw 里面的 images 与 labels。看到的排列顺序可能不同。

## touch 和 printf · 造两份样本

```bash
touch raw/images/001.jpg
printf '%s\n' '{"id":"001"}' > raw/labels/001.json
ls -lh raw/images
cat raw/labels/001.json
```

- touch 在文件不存在时建空文件。这里的 jpg 大小为 0，只用来练文件名，打不开是正常的。
- printf 按格式打印。%s 代表后面的字符串，反斜杠 n 表示换行。单引号保留 JSON 里的双引号。
- 大于号把输出写入文件，**同名文件会被清空再写入**。两个大于号才是追加。
- cat 在终端展示文本。本例应看到 `{"id":"001"}`。二进制图片不要拿 cat 直接看。

## cp 和 mv · 只改副本

```bash
cp -i raw/labels/001.json out/
mv -i out/001.json "out/frame 001.json"
ls -1 out
ls -1 raw/labels
```

两条命令都按“来源、目标”的顺序写。cp 复制，原件保留。mv 在此处改名，旧的副本名字消失。-i 在目标已存在时询问是否覆盖，不确定就输入 n。ls 的 -1 是数字一，每行显示一个名字。

示例结果依次是 `frame 001.json` 和 `001.json`。这说明改名只影响 out 中的副本。

## find · 不记得文件放在哪里了

```bash
find . -type f -name '*.json'
```

点号表示从这里往下找。-type f 只选普通文件，换成 -type d 就找目录。-name 按名字筛选，星号可以匹配任意长度的字符。单引号让 find 自己处理星号。

```text
./raw/labels/001.json
./out/frame 001.json
```

如果只想找原件，把点号换成 raw。如果输出为空，先查 pwd，再试 `find . -type f` 去掉文件名限制。大写 JSON 可用 -iname 忽略大小写。

## rm 和 rmdir · 清理自己的副本

以下两行只在刚完成练习且确认文件确属练习副本时运行。

```bash
rm -i -- "$lab/out/frame 001.json"
```

-- 结束选项，之后都按路径处理。确认提示中的路径是刚创建的临时副本后输入 y，回车。终端删除通常没有回收站。

```bash
rmdir "$lab/out"
ls "$lab/raw/labels"
```

rmdir 只移除空目录。若选了 n 会提示目录非空。最后仍应看到 001.json。原件留给你继续试验。

[下一课 · 从四行日志中找到具体错误](./logs.md)
