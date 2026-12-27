# 04 · apt：查找、安装和管理工具

**工作场景**：同事发来一条 `jq '.id' sample.json`，你一执行就看到 `bash: jq: command not found`。jq 是读取 JSON 的命令行工具。Shell 没找到这个程序，甚至还没开始读 JSON。先别改数据。

## 第一步 · 确认系统和工具

在需要执行 jq 的那台机器上，逐行输入。

```bash
hostname
cat /etc/os-release
command -v apt
command -v jq
```

| 观察结果 | 怎么理解 |
| --- | --- |
| ID=debian 或 ID=ubuntu | 本课的包管理命令通常适用 |
| /usr/bin/apt | 当前 Shell 可以找到 apt |
| /usr/bin/jq | 已经有 jq，先用 jq --version 确认，跳过安装 |
| 最后一行没有输出 | 当前搜索路径里找不到 jq，可能未装，也可能路径没配好 |

如果你在 Mac 上打开了本地终端，先登录 Linux 开发机。在 Mac 上安装工具只改变本机。若 Linux 用的是其他包管理器，就不要照搬下面的安装步骤。

## 第二步 · 读懂 apt 的语法

软件包可以理解成发行版整理好的一套程序和文件。软件源是获取这些包的地方。索引是保存在本机的可用包目录。apt 会根据索引找包，并计算还需要什么依赖。

```text
apt [选项] 子命令 [软件包名]
```

例如 `apt show jq`。apt 是工具，show 表示看说明，jq 是包名。方括号表示对应部分有时可以省略。update 用来刷新整个目录，所以后面不用写包名。

### search · 只记得名字的一部分

```bash
apt search '^jq$'
```

search 从本机索引查找。单引号把搜索模式原样传入，^ 和 $ 分别限制开头和结尾。这里用完整名字减少无关结果。想搜与 JSON 有关的工具可以试 `apt search json`。

### show · 看包是做什么的

```bash
apt show jq
```

找 Package（名称）、Version（版本）、Depends（依赖）、Description（用途）。能显示说明只代表有相应包信息，不代表已经安装。

### policy · 区分已安装与可安装

```bash
apt-cache policy jq
```

apt-cache 是同一套工具中的查询程序。下面是简化示例，不同机器的版本会不同。

```text
jq:
  Installed: (none)
  Candidate: 1.6-2.1
```

Installed 是当前已装版本；Candidate 是按当前软件源和优先级准备选择的版本。本例没装，但有候选。如果两项都没有，或整个查询没有输出，先核实系统版本、索引和团队提供的软件源。

### list · 从已安装清单中找包

```bash
apt list --installed jq
```

--installed 只看已装包。看到类似 jq/... 和版本、架构的一行才算匹配。只有 Listing... 不能证明装好了。

## 第三步 · 先模拟安装

```bash
apt-get -s install jq
```

apt-get 是另一套常用于脚本的命令行入口。-s 表示模拟，不实际写入软件包。install 后面指定要安装的 jq。输出可能出现下列行，实际依赖随系统变化。

```text
The following NEW packages will be installed:
  jq libjq1 libonig5
```

你只点名一个 jq，系统算出还需要两个库。若显示 already the newest version，说明按当前索引无需再装。若模拟出现计划移除其他包，先停下查清原因。

### 实测案例 · 能运行却搜不到包

本手册的测试环境中，三条命令给出了看似矛盾的结果。

| 命令 | 实际观察 |
| --- | --- |
| `command -v jq` | /usr/bin/jq |
| `jq --version` | jq-1.7 |
| `apt-get -s install jq` | Unable to locate package jq |

前两条查当前磁盘上能运行的程序，第三条查包管理器能否按现有信息安排安装。这两件事可以同时成立。测试中还出现了读取 apt 配置的权限警告，仅凭这些信息无法确定具体原因。可以用 `dpkg -S /usr/bin/jq` 查本机包登记，再核对软件源和索引。如果目标只是处理一条 JSON，先完成第五步即可。

## 第四步 · 理解实际会改变系统的操作

::: warning 下面是操作参考，不要整表连续执行
在共享开发机上，先查团队的环境管理方式。需要管理员权限时，请有权限的维护者处理。没有 sudo 也能完成上面的查询和下一课的大部分练习。
:::

| 想做的事情 | 示例 | 执行后会发生什么 |
| --- | --- | --- |
| 刷新包目录 | `sudo apt update` | 下载配置的软件源索引，不会因此把已装程序全部升级 |
| 安装工具 | `sudo apt install jq` | 显示依赖与占用情况，确认后安装，可能同时升级相关包 |
| 只升级已经装过的包 | `sudo apt install --only-upgrade jq` | 未安装时跳过 |
| 预览可升级包 | `apt list --upgradable` | 只列出候选，不安装 |
| 升级一批包 | `sudo apt upgrade` | 可能改变大量软件版本，装 jq 不需要先做这一步 |
| 卸载程序 | `sudo apt remove jq` | 移除包，通常保留由包管理的系统配置 |
| 连同包配置移除 | `sudo apt purge jq` | 还会清理包管理的配置，不能视作清除所有用户数据 |

sudo 让获授权的用户以指定身份执行命令，默认通常是 root。看到确认提示时先读新增、升级和移除清单，拿不准就输入 n 回车。示例没有加自动确认选项。

## 第五步 · 用一行假数据验收

有 jq 才执行以下两条。第一条看版本，第二条验证能否实际处理 JSON。

```bash
jq --version
printf '%s\n' '{"id":"007","label":"hand"}' | jq -r '.id'
```

第一行应显示 jq 开头的版本。第二行左侧产生一条 JSON，右侧 .id 取出字段，-r 去掉字符串外层引号。你应看到 **007**。把 .id 改成 .label，应看到 hand。

## 常见报错怎么分

| 报错片段 | 先做什么 |
| --- | --- |
| apt: command not found | 查 hostname 和 /etc/os-release，确认终端与发行版 |
| Unable to locate package | 对照包名与 apt-cache policy 结果，确认索引是否可用 |
| Could not get lock | 看提示中是否有其他包管理进程，等待它完成，别直接删除锁文件 |
| Permission denied | 查 id，确认是否获准安装系统包 |
| Temporary failure resolving | 先确认配置的软件源域名能否解析，按团队网络流程排查 |
| No module named jinja2 | 这是 Python 导入问题，先查报错程序使用哪个 Python |

**过关题**：需要解析 XML，命令叫 xmllint，是否一定要安装名为 xmllint 的包？

::: details 看答案
命令名和包名有时不同。在 Debian 上可先看 `apt show libxml2-utils`。如果工具已经安装，可以用 `dpkg -S /usr/bin/xmllint` 查文件属于哪个包。
:::

延伸阅读：[菜鸟教程 · Linux apt 命令](https://www.runoob.com/linux/linux-comm-apt.html) · [Debian apt 手册](https://manpages.debian.org/bookworm/apt/apt.8.en.html)

[下一课 · 为什么装了依赖，程序仍然找不到](./python-check.md)
