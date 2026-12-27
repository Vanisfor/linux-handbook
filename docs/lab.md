# 实验：六行 JSONL 到验收报告

## 先试一条 · 如何读懂一条 JSONL

```bash
python3 -c 'import json; print(json.loads("{\"id\":\"a\"}")["id"])'
```

JSONL 文件通常每行包含一个 JSON 值。这里解析一行对象，按字段名 id 取值，显示 a。下面的脚本把这个操作重复六次。

[需要先补基础？03 · 从日志中找到失败的样本](./logs.md)

## 本章要解决的问题

只需要 Bash、Python 3 和 GNU 常用工具。三个代码块在同一终端依次执行。目标是每一行都有去向，坏行不阻断后续处理。

## 构造输入

### 逐步说明

**1**  `batch=$(mktemp -d)`

创建这一次实验的独立目录。用 echo "$batch" 记录路径，后续可在这里找回产物。

**2**  `cd "$batch" || exit 1`

进入实验目录。失败时 exit 1 会结束所在 Shell，建议在单独练习终端运行。

**3**  `cat > raw.jsonl <<'DATA'`

开始写六行原始样本。带引号的 DATA 让内容原样写入，直到同名结束标记。

**4**  `{"id":"a","score":0.9}`

第 1 行是合法的 a，分数 0.9，进入通过清单并占用这个 ID。

**5**  `{"id":"a","score":0.95}`

第 2 行虽分数更高，但 a 已通过，按首条合格优先规则记为 duplicate。

**6**  `broken`

第 3 行无法解析为 JSON，记为 json，程序继续处理后面的行。

**7**  `{"id":"b","score":0.7}`

第 4 行 b 的分数只有 0.7，记为 score。

**8**  `{"id":"","score":1}`

第 5 行的 ID 为空，即使得分为 1 也记为 id。

**9**  `{"id":"c","score":0.8}`

第 6 行 c 正好等于下限，按包含边界的规则通过。

**10**  `DATA`

结束数据写入。这一行本身不会进入 raw.jsonl。

**11**  `sha256sum raw.jsonl > input.sha256`

把原始文件摘要和文件名保存下来，后面用于核实输入是否被改写。

### 完整示例

```bash
batch=$(mktemp -d)
cd "$batch" || exit 1
cat > raw.jsonl <<'DATA'
{"id":"a","score":0.9}
{"id":"a","score":0.95}
broken
{"id":"b","score":0.7}
{"id":"","score":1}
{"id":"c","score":0.8}
DATA
sha256sum raw.jsonl > input.sha256
```

**结果与注意事项**


规则按解析、ID、分数、重复顺序执行。阈值包含 0.8，同一 ID 保留首条合格记录。尝试先预测 a、b、c 的去向。

## 逐行分流

### 逐步说明

**1**  `cat > qc.py <<'PY'`

将代码保存成 qc.py，方便用同一脚本重复验证。

**2**  `import json`

加载标准库 JSON 解析器，负责读入和输出结构化记录。

**3**  `from collections import Counter`

导入计数器。尚未出现的原因也可以直接从 0 开始累加。

**4**  `seen = set()`

创建去重集合，仅记录已经通过所有检查的 ID。

**5**  `counts = Counter()`

创建按结果分类的计数器，初始为空。

**6**  `with open('raw.jsonl', encoding='utf8') as src, open('ok.jsonl','w') as ok, open('reject.jsonl','w') as bad:`

以 UTF-8 读源文件，用写入模式重新建立两份输出，防止重跑时追加旧结果。

**7**  `for i,line in enumerate(src,1):`

流式读取，每条从 1 开始编号，确保拒绝记录能回到原始行。

**8**  `try:`

只对下一步解析设置异常处理，避免把文件写入故障归为坏 JSON。

**9**  `row = json.loads(line)`

把文本解析成 Python 对象，例如第一行得到带 id 和 score 的字典。

**10**  `except json.JSONDecodeError:`

仅捕获 JSON 语法错误。第 3 行 broken 会触发此分支。

**11**  `reason = 'json'`

为解析失败设置原因 json，后面统一记录。

**12**  `else:`

解析成功才进入字段检查。

**13**  `key = row.get('id') if isinstance(row,dict) else None`

只从字典读取 ID。缺字段或输入为数组时得到 None。

**14**  `score = row.get('score') if isinstance(row,dict) else None`

提取 score，缺字段时得到 None，交给类型检查。

**15**  `if not isinstance(key,str) or not key.strip():`

要求非空字符串。strip 去除首尾空白，纯空格也会被拒绝。

**16**  `reason = 'id'`

记录 id 错误。第 5 行在这里被拦下。

**17**  `elif type(score) not in (int,float) or not 0.8 <= score <= 1:`

仅接受整数或浮点数且在闭区间 0.8 到 1 内，布尔值不会当作数字通过。

**18**  `reason = 'score'`

记录 score 错误。第 4 行被拒绝，0.8 仍可继续。

**19**  `elif key.strip() in seen:`

对去除首尾空格的 ID 查重。只有已经合格的记录才占用此键。

**20**  `reason = 'duplicate'`

记录 duplicate 错误。第 2 行不会覆盖第 1 行。

**21**  `else:`

前面所有拦截条件都未命中，进入通过分支。

**22**  `seen.add(key.strip())`

把规范化 ID 加入集合，供后续行判重。

**23**  `print(json.dumps(dict(id=key.strip(),score=score)),file=ok)`

将清理后的 ID 和得分写成一行 JSON 到 ok.jsonl。

**24**  `counts['ok'] += 1`

通过条数加一。最终 a 和 c 共两条。

**25**  `continue`

开始下一轮读取，跳过下面的拒绝记录逻辑。

**26**  `counts[reason] += 1`

按拒绝类型累加，每条失败记录只记一个原因。

**27**  `print(json.dumps(dict(line=i,reason=reason)),file=bad)`

把原始行号和原因写入 reject.jsonl，便于回查，又不重复存储整条原文。

**28**  `print(json.dumps(counts,sort_keys=True))`

全部处理完后按键排序输出汇总，让重复运行的报告顺序稳定。

**29**  `PY`

结束脚本文件写入。此时尚未运行质检程序。

**30**  `python3 qc.py > report.json`

运行脚本并把标准输出保存为报告，异常信息仍在终端显示。

**31**  `cat report.json reject.jsonl`

先看汇总再看四条明细。原因数合计 4，加上通过的 2 应等于输入 6。

### 完整示例

```bash
cat > qc.py <<'PY'
import json
from collections import Counter
seen = set()
counts = Counter()
with open('raw.jsonl', encoding='utf8') as src, open('ok.jsonl','w') as ok, open('reject.jsonl','w') as bad:
    for i,line in enumerate(src,1):
        try:
            row = json.loads(line)
        except json.JSONDecodeError:
            reason = 'json'
        else:
            key = row.get('id') if isinstance(row,dict) else None
            score = row.get('score') if isinstance(row,dict) else None
            if not isinstance(key,str) or not key.strip():
                reason = 'id'
            elif type(score) not in (int,float) or not 0.8 <= score <= 1:
                reason = 'score'
            elif key.strip() in seen:
                reason = 'duplicate'
            else:
                seen.add(key.strip())
                print(json.dumps(dict(id=key.strip(),score=score)),file=ok)
                counts['ok'] += 1
                continue
        counts[reason] += 1
        print(json.dumps(dict(line=i,reason=reason)),file=bad)
print(json.dumps(counts,sort_keys=True))
PY
python3 qc.py > report.json
cat report.json reject.jsonl
```

**结果与注意事项**


预期通过 a、c，拒绝第 2 至 5 行，各一种原因。逐行读限制了原始数据占用，seen 仍随唯一键增长。超大批次可按键分区或使用磁盘数据库唯一索引。

## 对账、重跑和打包

### 逐步说明

**1**  `set -e`

本段任一未处理的检查失败就中止打包，避免交付不完整结果。

**2**  `sha256sum -c input.sha256`

-c 按清单重新计算输入摘要。成功显示 raw.jsonl: OK。

**3**  `test "$(wc -l < ok.jsonl)" -eq 2`

统计通过文件的换行数，-eq 要求正好为 2。test 成功时不打印内容。

**4**  `test "$(wc -l < reject.jsonl)" -eq 4`

同理要求拒绝文件有 4 行。若失败，先检查是哪条规则改变了。

**5**  `sha256sum ok.jsonl reject.jsonl report.json > checksums`

生成三份产物的基准摘要，写入 checksums，供第二次运行对照。

**6**  `python3 qc.py > report.json`

第二次执行相同脚本，覆盖先前的报告与两份结果文件。

**7**  `sha256sum -c checksums`

逐个验证第二次输出。应出现三行 OK，任何 FAILED 都需要调查。

**8**  `tar -czf delivery.tar.gz ok.jsonl report.json checksums reject.jsonl`

-c 创建归档，-z 使用 gzip 压缩，-f 后接文件名。包中包含两份分流结果、报告和摘要清单。

**9**  `tar -tzf delivery.tar.gz`

-t 列出归档成员，不解压。核对四个文件都在，且不包含 raw.jsonl。

**10**  `sha256sum delivery.tar.gz`

计算压缩包本身的摘要，接收端可据此检查传输完整性。重新打包时元数据变化可能导致摘要变化。

### 完整示例

```bash
(
  set -e
  sha256sum -c input.sha256
  test "$(wc -l < ok.jsonl)" -eq 2
  test "$(wc -l < reject.jsonl)" -eq 4
  sha256sum ok.jsonl reject.jsonl report.json > checksums
  python3 qc.py > report.json
  sha256sum -c checksums
  tar -czf delivery.tar.gz ok.jsonl report.json checksums reject.jsonl
  tar -tzf delivery.tar.gz
  sha256sum delivery.tar.gz
)
```

**结果与注意事项**


这里的程序保证每条输出都有换行。重跑摘要一致能验证本例的稳定性，正确性还要与预期 ID 和原因对照。练习包包含拒绝清单，实际外发前按接收方权限分包。

## 单独练习 · 核对通过的 ID 是否正确

完成上面的实验后在批次目录执行。打印 ['a', 'c'] 且退出码为 0 才符合预期。即使总数为 2，错误的 ID 也会触发失败。

```bash
python3 -c 'import json; ids=[json.loads(x)["id"] for x in open("ok.jsonl")]; print(ids); raise SystemExit(ids != ["a","c"])'
```
