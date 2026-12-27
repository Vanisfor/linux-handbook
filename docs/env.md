# PATH、包管理与 Python

## 先试一条 · python3 会启动哪个文件

```bash
command -v python3
```

-v 让 Shell 展示找到的入口。看到 /usr/bin/python3 说明找到了系统路径，若无输出，先检查当前机器和 PATH。

[需要先补基础？05 · pip、Jinja2 和多个 Python](./python-check.md)

## 本章要解决的问题

同名程序可能来自系统、虚拟环境或用户目录。先查实际解释器，再决定依赖装在哪。不要替换系统 Python。

## 找不到 pip 或 Jinja2

### 逐步说明

**1**  `type -a python python3 pip uv`

-a 展示同名程序的所有候选路径。例如 python 指向旧环境，python3 却指向 /usr/bin/python3，就要分别核实版本。

**2**  `printf '%s\n' "$PATH" | tr ':' '\n'`

把 PATH 中的冒号换成换行。若 .venv/bin 在 /usr/bin 前，外部命令搜索通常优先命中虚拟环境。

**3**  `python3 -c 'import sys; print(sys.executable,sys.version)'`

-c 直接执行 Python 代码。sys.executable 给出解释器路径，sys.version 显示版本和构建信息。

**4**  `python3 -m pip --version`

-m 使用指定解释器运行 pip。输出结尾显示 Python 版本，No module named pip 表示该解释器没有可用的 pip。

**5**  `python3 -c 'import jinja2; print(jinja2.__file__)'`

导入模块并打印其源文件路径。路径落在预期项目环境才说明当前进程能用到该副本。

**6**  `command -v java && java -version`

先检查 PATH 能否找到 java，成功后输出运行时版本。找不到时先核对 JDK 安装位置与 PATH。

### 完整示例

```bash
type -a python python3 pip uv
printf '%s\n' "$PATH" | tr ':' '\n'
python3 -c 'import sys; print(sys.executable,sys.version)'
python3 -m pip --version
python3 -c 'import jinja2; print(jinja2.__file__)'
command -v java && java -version
```

**结果与注意事项**


若工具脚本报错，先用 head -n 1 查看文本启动脚本的 shebang。项目环境里安装的包不会自动出现在系统脚本中。export 传给子进程，交互式 Bash 常读 ~/.bashrc，登录时还需查看 profile。

## 隔离项目依赖

### 逐步说明

**1**  `python3 -m venv .venv`

-m venv 在 .venv 建立隔离环境。成功后应出现 .venv/bin/python，若提示 ensurepip 缺失则检查系统 venv 包。

**2**  `source .venv/bin/activate`

在当前 Shell 读取激活脚本。运行 command -v python 应显示项目内的解释器。

**3**  `python -m pip install Jinja2`

让已激活环境的 Python 安装 Jinja2。安装完成后运行 python -c 'import jinja2' 验证导入。

**4**  `python -m pip show Jinja2`

show 查询包元数据。核对 Version 和 Location，确认安装位置与项目环境一致。

**5**  `deactivate`

恢复激活前的 Shell 设置。虚拟环境目录仍在，需要时可再次激活。

### 完整示例

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install Jinja2
python -m pip show Jinja2
deactivate
```

**结果与注意事项**


在新项目内运行。已有 uv.lock 的项目优先用 uv sync --frozen，再用 uv run --frozen python -V 核对。老系统若缺 venv，先检查对应发行版的软件源和权限。

## 确认系统包来源

### 逐步说明

**1**  `dpkg -S /usr/bin/bash`

-S 按文件路径查询所属 Debian 包。若查不到，可改查 /bin/bash，合并目录系统可能使用不同登记路径。

**2**  `apt-cache policy python3-venv`

查看已安装版本与候选版本。Candidate 为 (none) 时先查当前源是否有对应包。

**3**  `apt list --installed 2>/dev/null | head`

--installed 限制已安装项，2>/dev/null 隐藏诊断信息，head 截取前十行。排错时先移除错误重定向。

### 完整示例

```bash
dpkg -S /usr/bin/bash
apt-cache policy python3-venv
apt list --installed 2>/dev/null | head
```

**结果与注意事项**


适用于 Debian 系。apt update 刷新索引，apt install 安装包，均需相应权限。RPM 系用 rpm -qf /usr/bin/bash 与 dnf info bash 查询。

## 单独练习 · 仅为一条命令设置变量

子进程打印 32，外层终端原有变量不会被覆盖。

```bash
BATCH_SIZE=32 python3 -c 'import os; print(os.environ["BATCH_SIZE"])'
```
