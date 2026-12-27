# Git、容器与资源边界

用提交号追溯处理逻辑，用镜像和挂载信息追溯运行环境。容器共享宿主内核，命名空间隔离视图，控制组限制资源。

## 交付前记录代码版本

```bash
git status --short
git diff --stat
git diff --cached
git log -1 --oneline
git rev-parse HEAD
```

git add 选入暂存区，commit 生成本地快照，push 更新远端。工作区有改动时单独记录提交号不足以复现结果。提交前排除原始数据与环境变量文件。

## 容器内外不一致

```bash
docker context show
docker compose ps
docker compose logs --tail 30 app
docker compose exec app sh -c 'id; pwd; cat /proc/self/cgroup'
docker stats --no-stream
```

在已有 Compose 项目内替换 app。连接引擎失败先核对 context 与守护进程。挂载文件不可写要比较容器 UID 与宿主目录属主。退出码 137 只说明常见的强制终止情形，需结合 OOM 记录核实。
