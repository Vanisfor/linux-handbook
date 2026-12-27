# DNS、路由、端口与 HTTP

域名先解析为 IP，路由决定从哪个接口发包。TCP 提供有序字节流，UDP 按数据报传输。HTTP 建立在应用层，HTTPS 还涉及 TLS。

## 本机服务打不开

```bash
ip -br addr
ip route
getent hosts localhost
ss -lntp
curl -sS --max-time 5 -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/
```

127.0.0.1 指当前网络环境自身。连接拒绝先核对监听进程，超时检查路由与访问策略。404 说明已收到 HTTP 回复，接下来查路径。不要把 ICMP 不通直接等同服务离线。

## 复现一次成功请求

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

预期看到 200 和 ready。端口被占用时换一个空闲端口，服务只绑定回环地址。
