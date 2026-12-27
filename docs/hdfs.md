# HDFS 与本地文件系统

先确定命令由哪台机器执行。SSH 登录后，hdfs dfs -get 的本地目标是开发机。NameNode 管理元数据，DataNode 保存数据块。下面只使用虚构路径，需替换为有权限的测试目录。

## 核对集群和批次

```bash
command -v hdfs
hdfs getconf -confKey fs.defaultFS
src=/example/qc/batch01
hdfs dfs -ls "$src"
hdfs dfs -count -h "$src"
hdfs dfs -du -s -h "$src"
hdfs dfs -test -e "$src/manifest.jsonl" && echo found
```

确认默认文件系统指向预期集群。count 区分目录数、文件数和内容字节数，du 还可显示包含副本等开销的占用。非零状态继续看标准错误，区分权限、路径与客户端异常。

## 下载、验证和回读

```bash
(
  set -eo pipefail
  cd "$(mktemp -d)" || exit 1
  hdfs dfs -get "$src/manifest.jsonl" .
  wc -c manifest.jsonl
  sha256sum manifest.jsonl
  hdfs dfs -cat "$src/manifest.jsonl" | sha256sum
)
```

对小清单比较两个摘要。大对象重复读取代价高，优先使用上游交付摘要。HDFS 自带 checksum 与本地 SHA-256 的算法和计算方式可能不同。

## 上传到独立暂存目录

```bash
(
  set -eo pipefail
  test -s report.json
  dest="/example/qc/stage/$(date +%s)-$$"
  hdfs dfs -mkdir "$dest"
  hdfs dfs -put report.json "$dest/"
  hdfs dfs -cat "$dest/report.json" | cmp - report.json
  echo "$dest verified"
)
```

父目录需提前存在。cmp 成功后再记录路径。生产交付另按团队规则执行。遇到客户端 Python 模块错误回到解释器排查，遇到认证过期按平台流程续期。
