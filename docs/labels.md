# JSON、XML 与图像标注

文件数量相等依然可能错配。先核对样本键，再核对图像尺寸、标签枚举、几何范围和掩码。以下示例在含相应文件的目录运行。

## 两边各缺了什么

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

第一组有图无标，第二组有标无图。以相对路径去后缀为键，保留子目录。假定文件名不含换行且后缀为小写。按项目约定处理允许的负样本。

## 检查 LabelMe 与 CVAT 导出

```bash
jq '{imagePath,imageWidth,imageHeight,n:(.shapes|length)}' frame.json
jq -r '.shapes[].label' frame.json | sort | uniq -c
xmllint --nonet --noout annotations.xml
xmllint --nonet --xpath 'count(/annotations/image)' annotations.xml
file frame.jpg mask.png
```

示例针对按图导出的 XML，视频轨迹需另查 track。语法通过不代表语义正确。多边形至少检查三个不同顶点、面积和自交。索引掩码先核对类别映射，别把调色板索引当 RGB。

## 检查单通道类别掩码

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

需 Pillow。这里假设 0 为背景、1 和 2 为目标、255 为忽略区。未知集合为空仍需抽查叠图，尤其是左右翻转和边缘偏移。
