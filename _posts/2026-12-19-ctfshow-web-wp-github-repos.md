---
title: "CTFshow Web 题解 GitHub 仓库导航：6 个免注册全文仓库 + VIP 题号覆盖对照"
date: 2026-12-19 14:45:00 +0800
categories: [资源导航]
tags: [CTFshow, Web, 学习资料, GitHub, 题解仓库, 资源导航, 刷题路线]
---

{% raw %}
GitHub 上能直接看全文的 CTFshow Web 题解仓库清单，按「打开后从哪个文件开始看」排序，网页直接读、不用注册也不用搭环境。共列 6 个仓库：第一个 nihaodg/ctfshow--web-wp 分类最清楚，从上往下先读 ctfshow-web.md，再按命令执行 / 文件包含 / 文件上传 / php 特性逐个读，每道题都带源码和 payload、截图在同名 .assets 文件夹；第二个 freedom2599/CTF_Web_wp 按题号分册最全，入门 1-20、21-28，命令执行 29-77、php 特性 89-138 都是 PDF，根目录那份 md 空代码块多、要看完整过程优先点 PDF；第三个 cgyzfjm/Des-CTF-Knowledge 高阶分类最全，命令执行 / 文件上传 / php 特性 / SSTI / 反序列化都有，原仓库 Dest1ny-Sec 已把 WP 删掉只剩原理，这个 fork 还留着 WP汇总；第四个 Ayx03/Gmeek 的 Issues 逐题对应 web1 到 web32，适合卡在某题按题号翻；第五个 BiubiubiuD/CTF 覆盖 VIP 终极考核 web640-669 的 30 个 flag；第六个 Apursuit/ctfshow_web_FAQ 收集反弹 shell 监听不到、无回显 RCE 与 dnslog、XSS 拿不到 cookie 等新手高频坑。文中还有一张按题号段（1-150 信息收集爆破、151-253 上传与注入、254-300 反序列化与 Java、316-400 XSS/nodejs/jwt/ssrf/ssti/xxe、501-639 大综合、640-669 终极考核）标覆盖情况的表，并给出 site:github.com "web641" ctfshow 这类 Google 精确检索式。最后一句给结论：只先看第一个仓库的 ctfshow-web.md 和 ctfshow-php特性.md，这两类题最近做得最多、上手最快。

GitHub 上能直接看全文的 CTFshow Web 题解仓库，按"打开后从哪个文件开始看"排序。网页直接读，不用注册，也不用搭环境。
## 1. 分类最清楚，适合从头按模块刷
nihaodg/ctfshow--web-wp
| 项 | 说明 |
| --- | --- |
| 要不要注册/搭环境 | 不用，网页直接看 |
| 从哪开始 | 列表从上往下：先看 ctfshow-web.md，接着是 ctfshow-web(命令执行).md、ctfshow-web文件包含.md、ctfshow-web文件上传.md、ctfshow-php特性.md；最后一个文件是 ctfshow-爆破.md |
| 答案/源码 | 每道题都带题目源码和 payload；截图在同名 .assets 文件夹里 |
## 2. 按题号分册最全（PDF 版）
freedom2599/CTF_Web_wp
| 项 | 说明 |
| --- | --- |
| 要不要注册/搭环境 | 不用，打开后点进 CTFSHOW-WEB 文件夹 |
| 从哪开始 | CTFSHOW-WEB入门(1-20).pdf、入门(21-28).pdf、命令执行（类型一~六，29-77）、php特性（89-138 逐段 PDF） |
| 答案/源码 | 有 payload 和复现步骤；CTFSHOW题目类型索引.md 是整份题号对照表 |
根目录那份 CTFSHOW-WEB.md 有不少空代码块，像速查而非完整讲解；要看完整过程优先点 PDF。
## 3. 高阶分类最全（上传、php特性、SSTI、反序列化）
cgyzfjm/Des-CTF-Knowledge
| 项 | 说明 |
| --- | --- |
| 要不要注册/搭环境 | 不用，网页直接看 |
| 从哪开始 | WP汇总 里按需点：ctfshow-命令执行wp.md、ctfshow-文件上传wp.md、ctfshow-php特性.md、ctfshow-SSTI.md、CTfshow-反序序列化wp.md，还有文件包含目录 |
| 答案/源码 | 有源码和逐步 payload（文件上传那份写了 web151-170 左右，含 .htaccess、二次渲染、zip 包含） |
原仓库 Dest1ny-Sec/Des-CTF-Knowledge 已经把 WP 删掉只留原理节点了；这个 fork 还留着 WP汇总 文件。想读原文就点这个 fork。
## 4. 逐题查：GitHub Issues 版
Ayx03/Gmeek/issues
| 项 | 说明 |
| --- | --- |
| 要不要注册/搭环境 | 不用 |
| 从哪开始 | 点 Issues 标签，每条对应一道题：WriteUp_web1_Web入门_ctf.show 到 web32（2026 年还在更） |
| 答案/源码 | 每篇带源码、思路和实测 payload |
适合卡在某一题想看这一题时按题号翻。
## 5. VIP 里的终极考核（web640-669，30 个 flag）
BiubiubiuD/CTF
| 项 | 说明 |
| --- | --- |
| 要不要注册/搭环境 | 不用 |
| 从哪开始 | 从 web640 读起：信息收集 → 备份 → 命令执行 → 远程更新文件包含 → 数据库拿 flag |
| 答案/源码 | 有每一步的路径、payload 和 flag 位置；同仓库 Web/writeup 下还有 CTFShow 2021 月赛 |
## 6. 卡住时的新手 FAQ
Apursuit/ctfshow_web_FAQ
里面几篇正好是之前问过的类型：反弹 shell 监听不到、无回显 RCE 与 dnslog、XSS 拿不到 cookie、web50 重定向符与通配符一起用的问题。
## GitHub 上 VIP 题目的实际覆盖情况
| 题号段 | 考什么 | 覆盖情况 |
| --- | --- | --- |
| 1-150 | 信息收集、爆破、命令执行、文件包含、php特性 | 上面第 1、2 个仓库基本全 |
| 151-253 | 文件上传、SQL 注入 | 上传在 WP汇总 有；SQL 注入专题仓库少 |
| 254-300 | PHP 反序列化、Java | CTfshow-反序序列化wp.md |
| 316-400 | XSS、nodejs、jwt、ssrf、ssti、xxe | SSTI 那篇有；其他较零散 |
| 501-639 | 大综合 | GitHub 上最稀，只能按题号搜 |
| 640-669 | 终极考核 | BiubiubiuD/CTF 那篇够看 |
按题号精确找时，在 Google 搜：
```
site:github.com "web641" ctfshow
site:github.com ctfshow "web151"
```
## 如果只先看一个
打开 nihaodg/ctfshow--web-wp，先看 ctfshow-web.md 和 ctfshow-php特性.md，这两类题最近做得最多（信息收集、PHP 特性、文件上传、命令执行），上手最快。看完一个模块再去第 2 个仓库对题号补漏。
{% endraw %}
