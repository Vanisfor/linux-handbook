# PATH、包管理与 Python

同名程序可能来自系统、虚拟环境或用户目录。先查实际解释器，再决定依赖装在哪。不要替换系统 Python。

## 找不到 pip 或 Jinja2

```bash
type -a python python3 pip uv
printf '%s\n' "$PATH" | tr ':' '\n'
python3 -c 'import sys; print(sys.executable,sys.version)'
python3 -m pip --version
python3 -c 'import jinja2; print(jinja2.__file__)'
command -v java && java -version
```

若工具脚本报错，先用 head -n 1 查看文本启动脚本的 shebang。项目环境里安装的包不会自动出现在系统脚本中。export 传给子进程，交互式 Bash 常读 ~/.bashrc，登录时还需查看 profile。

## 隔离项目依赖

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install Jinja2
python -m pip show Jinja2
deactivate
```

在新项目内运行。已有 uv.lock 的项目优先用 uv sync --frozen，再用 uv run --frozen python -V 核对。老系统若缺 venv，先检查对应发行版的软件源和权限。

## 确认系统包来源

```bash
dpkg -S /usr/bin/bash
apt-cache policy python3-venv
apt list --installed 2>/dev/null | head
```

适用于 Debian 系。apt update 刷新索引，apt install 安装包，均需相应权限。RPM 系用 rpm -qf /usr/bin/bash 与 dnf info bash 查询。
