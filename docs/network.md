# DNS、路由、端口与 HTTP

## 先试一条 · localhost 指向谁

```bash
getent hosts localhost
```

通过本机系统的地址簿查询 localhost。127.0.0.1 和 ::1 都是回到当前机器的地址。开发机里的 localhost 通常指开发机自己。

[需要先补基础？01 · 第一次打开终端](./start.md)

## 本章要解决的问题

域名先解析为 IP，路由决定从哪个接口发包。TCP 提供有序字节流，UDP 按数据报传输。HTTP 建立在应用层，HTTPS 还涉及 TLS。

## 本机服务打不开

### 逐步说明

**1**  `ip -br addr`

-br 使用简表。查看网卡状态及 IP 前缀，例如 lo 上的 127.0.0.1/8 表示回环地址。

**2**  `ip route`

列出路由。default via 后是常见的默认网关，dev 后是出口接口。专用网段可能另有匹配项。

**3**  `getent hosts localhost`

通过系统名称解析机制查 localhost。出现 ::1 或 127.0.0.1 都属于回环地址，注意服务监听的地址族。

**4**  `ss -lntp`

-l 仅监听，-n 使用数字地址和端口，-t 限 TCP，-p 查询进程。查找 :8000，权限不足时可能看不到 PID。

**5**  `curl -sS --max-time 5 -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/`

-sS 隐藏进度但保留报错，最长等 5 秒，-o 丢弃响应体，-w 打印状态码。000 表示没有取得有效 HTTP 状态。

### 完整示例

```bash
ip -br addr
ip route
getent hosts localhost
ss -lntp
curl -sS --max-time 5 -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/
```

**结果与注意事项**


127.0.0.1 指当前网络环境自身。连接拒绝先核对监听进程，超时检查路由与访问策略。404 说明已收到 HTTP 回复，接下来查路径。不要把 ICMP 不通直接等同服务离线。

## 复现一次成功请求

### 逐步说明

**1**  `d=$(mktemp -d) && cd "$d" || exit 1`

进入新建的临时目录，让演示服务器仅暴露本次练习文件。

**2**  `echo ready > index.html`

写入默认首页。请求根路径时，预期正文为 ready。

**3**  `python3 -m http.server 18765 --bind 127.0.0.1 >server.log 2>&1 &`

-m 启动 Python 自带服务，18765 指定端口，--bind 限制回环访问。合并日志到 server.log 并放入后台。

**4**  `pid=$!`

记录服务器 PID。后续只对刚启动的进程检查和清理。

**5**  `trap 'kill "$pid" 2>/dev/null || true' EXIT`

注册退出处理。子 Shell 离开时终止测试服务，进程已结束则忽略清理失败。

**6**  `sleep 1`

等待一秒给服务启动。慢机器若仍连接失败，查看 server.log 中的启动信息。

**7**  `kill -0 "$pid" && curl -i http://127.0.0.1:18765/`

信号 0 检查进程存在且有权发信号。curl -i 同时打印响应头和正文，期望 200 与 ready。

### 完整示例

```bash
(
  d=$(mktemp -d) && cd "$d" || exit 1
  echo ready > index.html
  python3 -m http.server 18765 --bind 127.0.0.1 >server.log 2>&1 &
  pid=$!
  trap 'kill "$pid" 2>/dev/null || true' EXIT
  sleep 1
  kill -0 "$pid" && curl -i http://127.0.0.1:18765/
)
```

**结果与注意事项**


预期看到 200 和 ready。端口被占用时换一个空闲端口，服务只绑定回环地址。

## 单独练习 · 检查本机回环接口

只查看 lo。常见结果包含 127.0.0.1/8，状态 UNKNOWN 在回环接口上也可能正常。

```bash
ip -br addr show lo
```
