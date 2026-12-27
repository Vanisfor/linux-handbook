---
layout: page
sidebar: false
aside: false
title: Linux 工作手册
---

<div class="lh">
<div class="lh-hero">
<h1>Linux 工作手册</h1>
<p>从终端到批次验收。</p>
<div><a class="lh-pill" href="./start.html">从零开始</a><a class="lh-more" href="./lab.html">跑一次 JSONL 质检 ›</a></div>
</div>
<div class="lh-band">
<nav class="lh-lessons" aria-label="零基础入门"><a href="./start.html">01 · 第一次打开终端</a><a href="./walk.html">02 · 建目录、找文件、复制和改名</a><a href="./logs.html">03 · 从日志中找到失败的样本</a><a href="./apt.html">04 · apt：查找、安装和管理工具</a><a href="./python-check.html">05 · pip、Jinja2 和多个 Python</a><a href="./first-hdfs.html">06 · 第一次从 HDFS 取一份清单</a></nav>
<div class="lh-wrap">
<h2>目录</h2>
<div class="lh-grid">
<div class="lh-col">
<section>
<div class="lh-head"><i style="background:#0071e3" aria-hidden="true">/</i><div><h3>系统基础</h3><p>弄清一条命令在哪里运行。</p></div></div>
<ul><li><a href="./system.html">Linux、内核与发行版</a></li><li><a href="./boot.html">启动、服务与运行日志</a></li><li><a href="./paths.html">目录、路径与挂载点</a></li><li><a href="./inode.html">文件类型、链接与 inode</a></li><li><a href="./access.html">用户、权限与 ACL</a></li><li><a href="./terminal.html">终端、帮助与编辑器</a></li></ul>
</section>
<section>
<div class="lh-head"><i style="background:#248a3d" aria-hidden="true">|</i><div><h3>命令与脚本</h3><p>保留每一步的失败信息。</p></div></div>
<ul><li><a href="./files.html">创建、复制、查找与清理</a></li><li><a href="./streams.html">引号、管道与退出码</a></li><li><a href="./text.html">grep、sed、awk 与正则</a></li><li><a href="./bash.html">Bash 编程与调试</a></li></ul>
</section>
</div>
<div class="lh-col">
<section>
<div class="lh-head"><i style="background:#8944ab" aria-hidden="true">@</i><div><h3>开发机与运维</h3><p>连接远端，定位资源瓶颈。</p></div></div>
<ul><li><a href="./remote.html">SSH、SCP 与增量同步</a></li><li><a href="./env.html">PATH、包管理与 Python</a></li><li><a href="./process.html">进程、信号与后台任务</a></li><li><a href="./perf.html">CPU、内存、磁盘与 I/O</a></li><li><a href="./network.html">DNS、路由、端口与 HTTP</a></li><li><a href="./schedule.html">定时任务、日志与互斥</a></li><li><a href="./containers.html">Git、容器与资源边界</a></li></ul>
</section>
<section>
<div class="lh-head"><i style="background:#c93400" aria-hidden="true">{}</i><div><h3>数据处理实战</h3><p>复现一批带异常的数据交付。</p></div></div>
<ul><li><a href="./hdfs.html">HDFS 与本地文件系统</a></li><li><a href="./labels.html">JSON、XML 与图像标注</a></li><li><a href="./lab.html">实验：六行 JSONL 到验收报告</a></li></ul>
</section>
</div>
</div>
</div>
</div>
<div class="lh-wrap lh-narrow">
<h2>按问题查找</h2>
<a class="lh-row" href="./access.html"><span>Permission denied 或 UID 不一致</span><em>逐层查目录权限 ›</em></a>
<a class="lh-row" href="./env.html"><span>装了依赖仍提示 No module named</span><em>核对解释器与 PATH ›</em></a>
<a class="lh-row" href="./streams.html"><span>管道返回成功，结果却少了一截</span><em>检查各阶段退出码 ›</em></a>
<a class="lh-row" href="./perf.html"><span>磁盘没满却写不进新文件</span><em>查 inode 与打开文件数 ›</em></a>
<a class="lh-row" href="./labels.html"><span>图片和标注数量相同却对不上</span><em>按样本键求差集 ›</em></a>
<p class="lh-note">练习以 GNU/Linux 和 Bash 为准，Mac 可作为 SSH 客户端。请在独立练习目录中按章运行，先替换示例主机与路径。远程集群、容器和可选软件需自行具备相应环境。</p>
</div>
</div>

<style>.lh{--bg:#fff;--soft:#f5f5f7;--card:#fff;--ink:#1d1d1f;--sub:#6e6e73;--line:#d2d2d7;--blue:#0066cc;background:var(--bg);color:var(--ink);font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","PingFang SC","Microsoft YaHei",sans-serif;-webkit-font-smoothing:antialiased}
.dark .lh{--bg:#000;--soft:#101010;--card:#1d1d1f;--ink:#f5f5f7;--sub:#a1a1a6;--line:#38383a;--blue:#2997ff}
.lh h1,.lh h2,.lh h3,.lh p,.lh ul{margin:0;padding:0;border:0}
.lh a{color:inherit;text-decoration:none}
.lh a:focus-visible{outline:2px solid var(--blue);outline-offset:3px}
.lh-hero{text-align:center;padding:128px 24px 120px}
.lh h1{font-size:clamp(40px,7vw,80px);line-height:1.1;font-weight:700;letter-spacing:-.02em}
.lh .lh-hero p{font-size:clamp(20px,2.6vw,28px);line-height:1.5;color:var(--sub);margin:16px 0 36px}
.lh-hero div{display:flex;flex-wrap:wrap;justify-content:center;align-items:center;gap:28px;font-size:17px}
.lh .lh-pill{background:#0071e3;color:#fff;border-radius:980px;padding:11px 24px}
.lh .lh-more{color:var(--blue)}
.lh-more:hover{text-decoration:underline}
.lh-band{background:var(--soft)}
.lh-wrap{max-width:980px;margin:0 auto;padding:96px 24px}
.lh h2{font-size:clamp(28px,4vw,40px);line-height:1.3;font-weight:600;text-align:center;margin-bottom:48px}
.lh-narrow{max-width:820px}
.lh-row{display:flex;justify-content:space-between;gap:24px;padding:22px 0;border-bottom:1px solid var(--line);font-size:17px}
.lh-row em{font-style:normal;color:var(--blue);white-space:nowrap}
.lh-row:hover em{text-decoration:underline}
.lh .lh-note{margin-top:40px;font-size:12px;line-height:1.9;color:var(--sub);text-align:center}
@media(max-width:700px){.lh-hero{padding:72px 24px 64px}.lh-wrap{padding:64px 16px}.lh-grid{grid-template-columns:1fr}.lh-grid section{padding:28px}.lh-row{flex-direction:column;gap:6px}}
.lh-grid{display:grid;grid-template-columns:1fr 1fr;gap:20px;align-items:start}
.lh-col{display:grid;gap:20px}
.lh-grid section{background:var(--card);border-radius:22px;padding:28px 16px 12px}
.lh-head{display:flex;align-items:center;gap:14px;padding:0 12px 16px}
.lh-head i{flex:none;width:44px;height:44px;border-radius:12px;display:grid;place-items:center;color:#fff;font:600 18px ui-monospace,Menlo,Consolas,monospace}
.lh .lh-grid h3{margin:0;font-size:21px;line-height:1.4;font-weight:600}
.lh .lh-grid p{margin:0;font-size:13px;line-height:1.6;color:var(--sub)}
.lh .lh-grid ul{list-style:none}
.lh .lh-grid li{margin:0;border-top:1px solid color-mix(in srgb,var(--line) 55%,transparent)}
.lh .lh-grid li a{display:flex;justify-content:space-between;align-items:center;gap:12px;min-height:48px;padding:8px 12px;font-size:15px;line-height:1.5;border-radius:10px;transition:background-color .15s}
.lh-grid li a::after{content:"›";font-size:20px;color:var(--sub);opacity:.6}
.lh .lh-grid li a:hover{background:var(--soft)}
.lh-grid li a:hover::after{color:var(--blue);opacity:1}
@media(max-width:700px){.lh-grid{grid-template-columns:1fr}}
.lh .lh-grid{grid-auto-flow:column;grid-template-rows:auto auto;align-items:stretch}
.lh-grid .lh-col{display:contents}
@media(max-width:700px){.lh .lh-grid{grid-auto-flow:row;grid-template-rows:none}}
.lh-lessons{max-width:980px;margin:auto;padding:40px 24px 0;display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px 28px}
.lh .lh-lessons a{color:var(--blue);padding:10px 0;font-size:16px;border-bottom:1px solid var(--line)}
.lh-lessons a:hover{text-decoration:underline}
@media(max-width:700px){.lh-lessons{grid-template-columns:1fr;padding:20px 16px 0}}
</style>
