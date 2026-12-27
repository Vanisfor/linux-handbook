# Git、容器与资源边界

## 先试一条 · 当前文件夹属于 Git 项目吗

```bash
git rev-parse --show-toplevel
```

在已安装 Git 的终端执行。成功时打印项目顶层路径，看到 not a git repository 表示当前位置没有找到仓库，先切换目录。

[需要先补基础？02 · 建目录、找文件、复制和改名](./walk.md)

## 本章要解决的问题

用提交号追溯处理逻辑，用镜像和挂载信息追溯运行环境。容器共享宿主内核，命名空间隔离视图，控制组限制资源。

## 交付前记录代码版本

### 逐步说明

**1**  `git status --short`

--short 显示简短状态。两列分别反映暂存区与工作树，?? 表示尚未追踪的文件。

**2**  `git diff --stat`

--stat 汇总工作树与暂存区的差异。看哪些已跟踪文件发生增删，未追踪文件不会出现在这里。

**3**  `git diff --cached`

--cached 展示准备提交的具体改动。逐行核对新增内容，尤其是配置和样本文件。

**4**  `git log -1 --oneline`

-1 只看最近一次提交，--oneline 压缩为短提交号与标题。

**5**  `git rev-parse HEAD`

把 HEAD 解析为完整提交号。将它写进批次记录，方便之后定位代码版本。

### 完整示例

```bash
git status --short
git diff --stat
git diff --cached
git log -1 --oneline
git rev-parse HEAD
```

**结果与注意事项**


git add 选入暂存区，commit 生成本地快照，push 更新远端。工作区有改动时单独记录提交号不足以复现结果。提交前排除原始数据与环境变量文件。

## 容器内外不一致

### 逐步说明

**1**  `docker context show`

显示当前 Docker 上下文名，例如 default。先确认命令会连接预期引擎。

**2**  `docker compose ps`

列出当前 Compose 项目的容器与状态。若 app 没有出现，再用 docker compose ps -a 查退出实例。

**3**  `docker compose logs --tail 30 app`

--tail 30 限制为 app 最近 30 行日志。启动失败时先找具体异常及文件路径。

**4**  `docker compose exec app sh -c 'id; pwd; cat /proc/self/cgroup'`

在运行中的 app 内通过 sh -c 串行查询容器身份、工作目录和控制组。对照宿主机 id 的结果检查映射。

**5**  `docker stats --no-stream`

--no-stream 只输出一轮资源快照。观察 MEM USAGE / LIMIT，判断哪个容器接近配额。

### 完整示例

```bash
docker context show
docker compose ps
docker compose logs --tail 30 app
docker compose exec app sh -c 'id; pwd; cat /proc/self/cgroup'
docker stats --no-stream
```

**结果与注意事项**


在已有 Compose 项目内替换 app。连接引擎失败先核对 context 与守护进程。挂载文件不可写要比较容器 UID 与宿主目录属主。退出码 137 只说明常见的强制终止情形，需结合 OOM 记录核实。

## 单独练习 · 只核对已跟踪文件的改动

在 Git 项目内运行。若只改了未暂存的 docs/files.md，就只出现这条路径。

```bash
git diff --name-only
```
