---
layout: home
hero:
  name: Linux 工作手册
  text: 从终端到批次验收
  tagline: 在一台 Linux 开发机上，读懂系统、排查故障、交付数据。
  actions:
    - theme: brand
      text: 从第一章开始
      link: /system
    - theme: alt
      text: 跑一次 JSONL 质检
      link: /lab
features:
  - title: 01 · 系统基础
    details: 从内核、启动流程到目录、链接与权限，弄清一条命令在哪里运行。
    link: /system
  - title: 02 · 命令与脚本
    details: 练习文件查找、日志统计、管道和 Bash，保留每一步的失败信息。
    link: /files
  - title: 03 · 开发机与运维
    details: 连接远端、隔离依赖、追踪后台进程，定位资源瓶颈。
    link: /remote
  - title: 04 · 数据处理实战
    details: 核对 HDFS 清单、图像与标注，复现一批带异常的数据交付。
    link: /hdfs
---

## 按问题查找

| 现场现象 | 从这里查起 |
| --- | --- |
| Permission denied 或 UID 不一致 | [逐层查目录权限](./access.md) |
| 安装了依赖仍提示 No module named | [核对解释器与 PATH](./env.md) |
| 管道返回成功，结果却少了一截 | [检查各阶段退出码](./streams.md) |
| 磁盘没满却写不进新文件 | [查 inode 与打开文件数](./perf.md) |
| 图片和标注数量相同却对不上 | [按样本键求差集](./labels.md) |

练习以 GNU/Linux 和 Bash 为准。Mac 可作为 SSH 客户端。请在独立练习目录中按章运行，先替换示例主机与路径。远程集群、容器和可选软件需自行具备相应环境。
