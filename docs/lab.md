# 实验：六行 JSONL 到验收报告

只需要 Bash、Python 3 和 GNU 常用工具。三个代码块在同一终端依次执行。目标是每一行都有去向，坏行不阻断后续处理。

## 构造输入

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

规则按解析、ID、分数、重复顺序执行。阈值包含 0.8，同一 ID 保留首条合格记录。尝试先预测 a、b、c 的去向。

## 逐行分流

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

预期通过 a、c，拒绝第 2 至 5 行，各一种原因。逐行读限制了原始数据占用，seen 仍随唯一键增长。超大批次可按键分区或使用磁盘数据库唯一索引。

## 对账、重跑和打包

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

这里的程序保证每条输出都有换行。重跑摘要一致能验证本例的稳定性，正确性还要与预期 ID 和原因对照。练习包包含拒绝清单，实际外发前按接收方权限分包。
