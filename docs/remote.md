# SSH、SCP 与增量同步

示例中的 dev.example.org、用户名和端口要换成已授权的开发机信息。在本地运行连接命令，登录后先核实远端身份。首次连接通过可信渠道核对主机指纹。

## 连接与远程执行

```bash
ssh -G analyst@dev.example.org | grep -E '^(user|hostname|port) '
ssh -p 22 analyst@dev.example.org 'hostname; id; pwd'
ssh -t analyst@dev.example.org 'bash -l'
```

第一条查看本地配置，第二条在远端执行一次，第三条开启交互会话。超时先查网络，公钥拒绝先核对账号和所选身份，主机指纹变更需向管理员核实。

## 传输脚本

```bash
scp -P 22 check.sh analyst@dev.example.org:~/
rsync -avhn ./src/ analyst@dev.example.org:~/src/
rsync -avh --partial ./src/ analyst@dev.example.org:~/src/
```

scp 的端口参数是大写 P。rsync 的 n 只预览，末尾斜杠表示复制目录内容。确认清单没有凭证和原始数据再执行最后一条。两端都要安装 rsync。
