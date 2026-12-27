# JSON、XML 与图像标注

## 先试一条 · 怎样从标注中取一个字段

```bash
printf '%s\n' '{"label":"hand"}' | jq -r '.label'
```

左边打印一条假标注，右边提取 label 去掉引号，输出 hand。如果没有 jq，先看 [apt 入门](./apt.md) 的查询步骤。

[需要先补基础？03 · 从日志中找到失败的样本](./logs.md)

## 本章要解决的问题

文件数量相等依然可能错配。先核对样本键，再核对图像尺寸、标签枚举、几何范围和掩码。以下示例在含相应文件的目录运行。

## 两边各缺了什么

### 逐步说明

**1**  `export LC_ALL=C`

让两份列表和 comm 都按相同的字节顺序比较。只影响本次子 Shell。

**2**  `d=$(mktemp -d) || exit 1`

建临时目录存储中间清单，避免把清单误当成待检查的样本。

**3**  `find images -type f -name '*.jpg' -printf '%P\n' | sed 's/\.jpg$//' | sort > "$d/img"`

%P 去掉搜索起点，sed 删除末尾 .jpg 并排序。images/day1/a.jpg 变成 day1/a。

**4**  `find labels -type f -name '*.json' -printf '%P\n' | sed 's/\.json$//' | sort > "$d/lab"`

对标注做同样的转换。labels/day1/a.json 也变成 day1/a，因此可以按键配对。

**5**  `comm -23 "$d/img" "$d/lab"`

comm 默认输出仅左侧、仅右侧、两侧共有三列。-23 隐藏后两列，只留下缺少标注的图片键。

**6**  `comm -13 "$d/img" "$d/lab"`

-13 隐藏第一、三列，只留下找不到原图的标注键。两条命令都无输出且执行成功才表示列表相符。

### 完整示例

```bash
(
  export LC_ALL=C
  d=$(mktemp -d) || exit 1
  find images -type f -name '*.jpg' -printf '%P\n' | sed 's/\.jpg$//' | sort > "$d/img"
  find labels -type f -name '*.json' -printf '%P\n' | sed 's/\.json$//' | sort > "$d/lab"
  comm -23 "$d/img" "$d/lab"
  comm -13 "$d/img" "$d/lab"
)
```

**结果与注意事项**


第一组有图无标，第二组有标无图。以相对路径去后缀为键，保留子目录。假定文件名不含换行且后缀为小写。按项目约定处理允许的负样本。

## 检查 LabelMe 与 CVAT 导出

### 逐步说明

**1**  `jq '{imagePath,imageWidth,imageHeight,n:(.shapes|length)}' frame.json`

构造精简 JSON。保留图像路径和宽高，用 length 统计 shapes 的长度，两个形状时 n 为 2。需另查字段是否存在。

**2**  `jq -r '.shapes[].label' frame.json | sort | uniq -c`

-r 输出无引号文本。逐个提取形状标签，排序后按类别计数。两个 hand 标注会显示 2 hand。

**3**  `xmllint --nonet --noout annotations.xml`

--nonet 限制网络读取，--noout 不回显 XML 内容。标签未闭合时查看报错行号。

**4**  `xmllint --nonet --xpath 'count(/annotations/image)' annotations.xml`

按 XPath 统计 annotations 下直接的 image 元素。若输出 0，检查是否为轨迹格式或存在命名空间。

**5**  `file frame.jpg mask.png`

读取两份文件的类型提示。若后缀是 jpg 但识别结果为 PNG，核实上游导出方式。

### 完整示例

```bash
jq '{imagePath,imageWidth,imageHeight,n:(.shapes|length)}' frame.json
jq -r '.shapes[].label' frame.json | sort | uniq -c
xmllint --nonet --noout annotations.xml
xmllint --nonet --xpath 'count(/annotations/image)' annotations.xml
file frame.jpg mask.png
```

**结果与注意事项**


示例针对按图导出的 XML，视频轨迹需另查 track。语法通过不代表语义正确。多边形至少检查三个不同顶点、面积和自交。索引掩码先核对类别映射，别把调色板索引当 RGB。

## 检查单通道类别掩码

### 逐步说明

**1**  `python3 - <<'PY'`

短横线让解释器从标准输入读取代码，PY 标记界定整个 Python 示例。

**2**  `from PIL import Image`

导入 Pillow 的图像接口。缺少 PIL 时，在当前项目环境安装 Pillow。

**3**  `with Image.open('frame.jpg') as im, Image.open('mask.png') as mask:`

以资源管理器打开原图与掩码，离开代码块时自动关闭两个文件。

**4**  `if im.size != mask.size or mask.mode not in ('L','P'):`

比较宽高元组，同时要求掩码是灰度 L 或调色板 P。任意一条不满足都进入失败分支。

**5**  `raise SystemExit('size or mode mismatch')`

带错误信息结束程序。看到 size or mode mismatch 时先对比尺寸与模式。

**6**  `values = {i for i,n in enumerate(mask.histogram()) if n}`

遍历直方图，收集像素数非零的类别索引。例如只有黑白两值时可能得到 0 和 255。

**7**  `print('unknown', sorted(values - {0,1,2,255}))`

用集合差集找意外编号。若出现 7，输出 unknown [7]，应核实类别表或转换流程。

**8**  `PY`

结束输入并运行上面的 Python 代码。整段一起复制。

### 完整示例

```bash
python3 - <<'PY'
from PIL import Image
with Image.open('frame.jpg') as im, Image.open('mask.png') as mask:
    if im.size != mask.size or mask.mode not in ('L','P'):
        raise SystemExit('size or mode mismatch')
    values = {i for i,n in enumerate(mask.histogram()) if n}
    print('unknown', sorted(values - {0,1,2,255}))
PY
```

**结果与注意事项**


需 Pillow。这里假设 0 为背景、1 和 2 为目标、255 为忽略区。未知集合为空仍需抽查叠图，尤其是左右翻转和边缘偏移。

## 单独练习 · 用两份假清单找漏标

Bash 的进程替换把两段输出当作文件。只有 a 缺标，改成 -13 则看到孤立标注 c。

```bash
comm -23 <(printf 'a\nb\n') <(printf 'b\nc\n')
```
