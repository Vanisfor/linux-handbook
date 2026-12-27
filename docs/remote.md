# SSH、SCP 与增量同步

## 先试一条 · 怎么确认是否有 SSH 客户端

```bash
ssh -V
```

大写 V 只打印本地客户端版本，不会发起连接。请在 Mac 或本机终端运行。下面的示例域名和账号必须换成实际连接信息。

[需要先补基础？01 · 第一次打开终端](./start.md)

## 本章要解决的问题

示例中的 dev.example.org、用户名和端口要换成已授权的开发机信息。在本地运行连接命令，登录后先核实远端身份。首次连接通过可信渠道核对主机指纹。

## 连接与远程执行

### 逐步说明

**1**  `ssh -G analyst@dev.example.org | grep -E '^(user|hostname|port) '`

-G 只展开 SSH 配置。grep -E 筛出用户名、主机名和端口。若端口为 2222，后续命令需同步调整。

**2**  `ssh -p 22 analyst@dev.example.org 'hostname; id; pwd'`

-p 指定 SSH 端口。单引号内的三条命令由远端执行，依次返回机器名、身份、工作路径，然后断开。

**3**  `ssh -t analyst@dev.example.org 'bash -l'`

-t 分配伪终端，bash -l 启动登录 Shell。看到远端提示符后用 hostname 确认，用 exit 退出。

### 完整示例

```bash
ssh -G analyst@dev.example.org | grep -E '^(user|hostname|port) '
ssh -p 22 analyst@dev.example.org 'hostname; id; pwd'
ssh -t analyst@dev.example.org 'bash -l'
```

**结果与注意事项**


第一条查看本地配置，第二条在远端执行一次，第三条开启交互会话。超时先查网络，公钥拒绝先核对账号和所选身份，主机指纹变更需向管理员核实。

## 传输脚本

### 逐步说明

**1**  `scp -P 22 check.sh analyst@dev.example.org:~/`

-P 指定端口，冒号右边是远端路径。完成后在远端用 ls -l ~/check.sh 核对文件大小。

**2**  `rsync -avhn ./src/ analyst@dev.example.org:~/src/`

-a 保留目录结构和常用属性，-v 列出变化，-h 方便阅读大小，-n 只演练。核对每个将传输的文件。

**3**  `rsync -avh --partial ./src/ analyst@dev.example.org:~/src/`

去掉 n 才真正同步。--partial 保留中断的部分文件。成功后再次执行上一条预览，稳定的文件应不再列为待传输。

### 完整示例

```bash
scp -P 22 check.sh analyst@dev.example.org:~/
rsync -avhn ./src/ analyst@dev.example.org:~/src/
rsync -avh --partial ./src/ analyst@dev.example.org:~/src/
```

**结果与注意事项**


scp 的端口参数是大写 P。rsync 的 n 只预览，末尾斜杠表示复制目录内容。确认清单没有凭证和原始数据再执行最后一条。两端都要安装 rsync。

## 单独练习 · 不连接服务器也能查看配置

只展开配置并过滤端口行，预期 port 2222。实际连接前可用它检查端口参数。

```bash
ssh -G -p 2222 example.org | grep '^port '
```
