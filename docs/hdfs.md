# HDFS 与本地文件系统

## 先试一条 · 开发机能找到 HDFS 客户端吗

```bash
command -v hdfs
```

看到可执行文件路径才说明入口可用。没有输出时先核对机器与环境。请先完成入门课的只读练习，后面的上传会写入远端。

[需要先补基础？06 · 第一次从 HDFS 取一份清单](./first-hdfs.md)

## 本章要解决的问题

先确定命令由哪台机器执行。SSH 登录后，hdfs dfs -get 的本地目标是开发机。NameNode 管理元数据，DataNode 保存数据块。下面只使用虚构路径，需替换为有权限的测试目录。

## 核对集群和批次

### 逐步说明

**1**  `command -v hdfs`

查看客户端所在位置。返回路径说明 Shell 能定位命令，仍需继续验证配置和认证。

**2**  `hdfs getconf -confKey fs.defaultFS`

读取默认文件系统 URI。若为 file:///，无协议的路径会落到本地文件系统，此时先停止后续写入。

**3**  `src=/example/qc/batch01`

把示例批次路径保存到 src。先换成实际授权的测试目录。赋值本身不会检查路径。

**4**  `hdfs dfs -ls "$src"`

列出批次直接子项。看权限、属主、长度和最后一列路径，确认存在 manifest.jsonl。

**5**  `hdfs dfs -count -h "$src"`

-h 使用易读单位。前三项依次为目录数、文件数、数据长度。例如 1 3 600 表示一个目录、三个文件、合计 600 字节。

**6**  `hdfs dfs -du -s -h "$src"`

-s 汇总整个路径，-h 换算单位。常见输出前两列分别为逻辑大小和实际存储消耗。

**7**  `hdfs dfs -test -e "$src/manifest.jsonl" && echo found`

-e 检查目标存在，成功才执行 echo found。没有输出时立即查 echo "$?" 和错误提示，不能直接认定文件缺失。

### 完整示例

```bash
command -v hdfs
hdfs getconf -confKey fs.defaultFS
src=/example/qc/batch01
hdfs dfs -ls "$src"
hdfs dfs -count -h "$src"
hdfs dfs -du -s -h "$src"
hdfs dfs -test -e "$src/manifest.jsonl" && echo found
```

**结果与注意事项**


确认默认文件系统指向预期集群。count 区分目录数、文件数和内容字节数，du 还可显示包含副本等开销的占用。非零状态继续看标准错误，区分权限、路径与客户端异常。

## 下载、验证和回读

### 逐步说明

**1**  `set -eo pipefail`

-e 让未处理的失败终止子 Shell，pipefail 让下载端失败也能反映到整条管道的状态。

**2**  `cd "$(mktemp -d)" || exit 1`

创建临时接收目录并切换进去。括号结束后外层目录保持不变，临时文件仍在开发机。

**3**  `hdfs dfs -get "$src/manifest.jsonl" .`

-get 的第一个参数是远端源，点号表示当前本地目录。成功后可用 ls -l manifest.jsonl 验证。

**4**  `wc -c manifest.jsonl`

-c 统计本地文件字节数。要与远端 -ls 中同一文件的长度对应，不能拿整个批次的长度比较。

**5**  `sha256sum manifest.jsonl`

计算本地文件的 SHA-256，记下第一列的 64 个十六进制字符。

**6**  `hdfs dfs -cat "$src/manifest.jsonl" | sha256sum`

-cat 把远端字节送到标准输出，sha256sum 从管道读取。核实管道成功后比较两次摘要，忽略文件名列。

### 完整示例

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

**结果与注意事项**


对小清单比较两个摘要。大对象重复读取代价高，优先使用上游交付摘要。HDFS 自带 checksum 与本地 SHA-256 的算法和计算方式可能不同。

## 上传到独立暂存目录

### 逐步说明

**1**  `set -eo pipefail`

在独立子 Shell 中开启失败退出和管道错误传播。上传失败时应停在出错步骤。

**2**  `test -s report.json`

-s 要求本地报告存在且非空。0 字节文件会阻止后续上传，JSON 结构还需另行解析。

**3**  `dest="/example/qc/stage/$(date +%s)-$$"`

date +%s 取秒级时间戳，$$ 追加 Shell 编号，组成暂存路径。仍可能重名，下一步创建失败就停止。

**4**  `hdfs dfs -mkdir "$dest"`

在已有父目录下创建新的 HDFS 目录。不带 -p，目标已存在时可阻止意外复用。

**5**  `hdfs dfs -put report.json "$dest/"`

-put 将本地 report.json 写到远端目录。末尾斜杠表示目录目标，未要求覆盖已有文件。

**6**  `hdfs dfs -cat "$dest/report.json" | cmp - report.json`

回读远端内容，cmp 的短横线表示标准输入。相同返回 0 且无输出，有差异时报告位置并终止。

**7**  `echo "$dest verified"`

输出已验证的暂存路径。记录这个值，方便下游定位本次报告。

### 完整示例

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

**结果与注意事项**


父目录需提前存在。cmp 成功后再记录路径。生产交付另按团队规则执行。遇到客户端 Python 模块错误回到解释器排查，遇到认证过期按平台流程续期。

## 单独练习 · 在本地练习回读对比

用 printf 模拟远端输出，相同会打印 verified。把管道前的 ok 换成 bad 则报告差异，整个练习无需集群。

```bash
( f=$(mktemp) || exit 1; printf 'ok' > "$f"; printf 'ok' | cmp - "$f" && echo verified; rm -- "$f" )
```
