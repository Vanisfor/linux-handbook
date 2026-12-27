# 05 · pip、Jinja2 和多个 Python

**现场**：你在开发机执行 HDFS 命令，报错最后一行是 `ModuleNotFoundError: No module named 'jinja2'`。先理解三层关系。

| 名字 | 它负责什么 | 你要问的问题 |
| --- | --- | --- |
| Bash | 根据命令名找到程序 | 输入 python 时启动了哪个文件 |
| Python 解释器 | 执行 Python 代码并查找模块 | 是系统的、项目的，还是工具自带的 Python |
| pip | 为某个 Python 环境管理第三方包 | 包被安装到哪个环境 |

Jinja2 是包的常见写法，在 Python 代码中通常写成小写的 `import jinja2`。Linux 上大小写有区别。

## 先只查，不安装

### 1. 找到执行入口

```bash
type -a python python3 pip pip3 hdfs
```

type 查询 Bash 怎样解释这些名字，-a 列出能找到的所有候选。某个名字不存在时可能报错，继续看其他行。以下是假设输出。

```text
python is /usr/bin/python
python3 is /home/analyst/project/.venv/bin/python3
python3 is /usr/bin/python3
pip is /usr/bin/pip
hdfs is /opt/tools/bin/hdfs
```

先看 python3 的第一项，路径中有 .venv，说明可能优先选中项目环境。pip 却在 /usr/bin 下。仅凭名字无法确定两者配套。

### 2. 让 Python 自己报出位置

```bash
python3 -c 'import sys; print(sys.executable); print(sys.version)'
```

-c 让解释器执行引号内的一小段代码。sys 是自带模块。第一行打印实际使用的解释器路径，第二行是版本。若还想查 python 指向哪个大版本，单独输入 `python --version`。不要假设它一定是 Python 3。

### 3. 只查这个解释器的 pip

```bash
python3 -m pip --version
```

-m 的意思是“用前面这个 Python 运行后面的模块”。如果输出包含 `pip ... from /home/analyst/project/.venv/...`，你就知道它来自项目环境。若显示 No module named pip，说明这个解释器无法加载 pip，另一个 pip 命令可能仍然存在。

### 4. 验证模块能否导入

```bash
python3 -c 'import jinja2; print(jinja2.__file__)'
```

看到一条以 jinja2/__init__.py 结尾的路径，说明**刚才这个解释器**能够导入模块。若报错，再检查 traceback 中的程序路径。你在终端测试成功，不能证明 hdfs 启动的另一个解释器也成功。

## 如果报错的是 HDFS 客户端

```bash
command -v hdfs
```

假设结果是 /opt/tools/bin/hdfs，下一步先检查文件类型。以下路径只作演示，实际请换成上一条打印的文件路径。

```bash
file /opt/tools/bin/hdfs
```

若确认是文本脚本，可用 `head -n 1 /opt/tools/bin/hdfs` 查看首行。比如 `#!/usr/bin/env bash` 表明外层用 Bash，它还可能再启动其他程序。结合错误堆栈找具体失败的脚本，向维护者提供脱敏后的路径、版本与异常行。不要自行替换系统 python 链接。

## 如果报错的是自己的练习项目

仅在自己的临时项目练习。下面在 Linux 上需要 Python 3 和 venv 支持。每一步成功后再继续。

```bash
project=$(mktemp -d)
python3 -m venv "$project/.venv"
```

第一行创建新目录。第二行让 Python 在里面建立独立环境。若出现 ensurepip is not available，回到 [apt 课](./apt.md) 用 apt-cache policy python3-venv 查对应依赖。环境创建失败就先不要安装。

```bash
"$project/.venv/bin/python" -m pip --version
```

这里把解释器路径写全，无需先激活。确认 pip 路径也在这个临时目录下。下面的安装会访问配置的软件源，只在允许安装依赖的环境运行。

```bash
"$project/.venv/bin/python" -m pip install Jinja2
"$project/.venv/bin/python" -c 'import jinja2; print(jinja2.__file__)'
```

第一行安装库，第二行用同一个解释器实际导入库，预期得到临时环境内的模块路径。此练习不会给平台客户端补依赖。

**过关题**：运行 python3 -m pip 成功，为什么 python -m pip 仍可能失败？两个命令可以指向不同解释器，各自可用的模块也可能不同。

[下一课 · 分清开发机路径和 HDFS 路径](./first-hdfs.md)
