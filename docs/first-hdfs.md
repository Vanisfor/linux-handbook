# 06 · 第一次从 HDFS 取一份清单

假设你收到一条消息，“看一下 batch01 里有没有 manifest.jsonl，第一条样本编号是什么？”本课只读取远端数据。在完成授权和环境配置前，可以直接做最后的离线练习。

## 同一个路径，三种位置

| 你实际在哪儿输入 | 输入什么 | 查的是什么 |
| --- | --- | --- |
| Mac 本地终端 | `ls /data` | Mac 看到的 /data |
| 登录开发机后 | `ls /data` | 开发机看到的 /data |
| 开发机上，已确认 Hadoop 默认文件系统为 HDFS | `hdfs dfs -ls /data` | 默认 HDFS 里的 /data |

普通 ls 查看当前系统能访问的路径。hdfs 是客户端，dfs 表示进入文件系统命令，-ls 是它提供的列目录操作。**普通 ls 和这里的 -ls 写法不同**。

## 第一步 · 确认当前机器与文件系统

```bash
hostname
command -v hdfs
hdfs getconf -confKey fs.defaultFS
```

第一行确认开发机名字，第二行查客户端位置，第三行读取默认文件系统配置。若没有 hdfs，先查开发机环境。若显示 file:///，没有协议前缀的路径默认按本地处理。若是逻辑服务名或其他协议，先确认它对应哪个存储。不要通过猜测路径找数据。

## 第二步 · 列目录，先看大小

下面的 /example/qc/batch01 是虚构路径。把引号里的内容换成你有权限的练习目录，等号两边不加空格。

```bash
src='/example/qc/batch01'
echo "$src"
hdfs dfs -ls "$src"
```

假设看到以下简化输出。

```text
Found 2 items
drwxr-xr-x   - analyst qc    0 2026-12-27 09:00 /example/qc/batch01/images
-rw-r--r--   3 analyst qc  840 2026-12-27 09:00 /example/qc/batch01/manifest.jsonl
```

第一列开头 d 表示目录，短横线表示普通文件。第二列在普通副本文件上表示副本数。analyst 与 qc 是用户和组。840 是这个文件的字节数。目录这一行的 0 不能说明 images 里没有图片，汇总大小要另用 `hdfs dfs -du -s -h "$src/images"`。

## 第三步 · 判断文件是否存在

```bash
hdfs dfs -test -e "$src/manifest.jsonl"
echo "$?"
```

-test 做判断，-e 问“存在吗”。第一条成功通常安静无输出，立即执行第二条查看状态。0 表示存在。非零时查错误信息，并用上一步核对父目录。若是 Permission denied，先处理权限，不要把样本判为缺失。

## 第四步 · 下载一份小清单

确认清单足够小且允许存到开发机后，再执行。

```bash
dest=$(mktemp -d)
echo "$dest"
df -h "$dest"
```

先看 dest 是否指向新目录，再看 Avail 是否够用。接着执行下载。

```bash
hdfs dfs -get "$src/manifest.jsonl" "$dest/"
```

-get 后面先写远端文件，再写接收目录。这里的接收目录位于开发机。它没有自动同步到 Mac 的下载文件夹。

```bash
wc -c "$dest/manifest.jsonl"
head -n 1 "$dest/manifest.jsonl"
```

第一条统计字节，应与远端同一版本的 840 对应。第二条查看首行，只在允许查看且单行不大的前提下使用。字节相同不能证明文件内容完全一致。

## 离线练习 · 不连集群也能做

以下命令只操作本地假数据。不需要 hdfs 或 jq。

```bash
demo=$(mktemp -d)
mkdir "$demo/source" "$demo/received"
printf '%s\n' '{"id":"007"}' '{"id":"008"}' > "$demo/source/manifest.jsonl"
cp "$demo/source/manifest.jsonl" "$demo/received/"
wc -l "$demo/received/manifest.jsonl"
head -n 1 "$demo/received/manifest.jsonl"
```

前两行创建来源和接收目录，第三行写入两条记录，第四行用本地 cp 模拟复制，最后两行验收。这里的 cp 只模拟数据流向，不验证网络或 HDFS 权限。

```text
2 /tmp/随机目录/received/manifest.jsonl
{"id":"007"}
```

**过关题**：如果真实任务只要确认文件存在，要执行到哪一步？第三步即可。如果第二步已确认正确目录下有这个精确文件名，通常也已足够。

继续阅读 [HDFS 上传和回读校验](./hdfs.md) 或 [JSONL 质检实验](./lab.md)。
