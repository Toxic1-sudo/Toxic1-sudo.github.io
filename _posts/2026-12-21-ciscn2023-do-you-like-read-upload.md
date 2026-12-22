---
title: "[CISCN 2023 西南] do_you_like_read：目录扫描 → 弱口令进后台 → admin_add.php 上传 getshell → 环境变量读 flag（8 图）"
date: 2026-12-21 21:49:00 +0800
categories: [CTF竞赛]
tags: [CTF, CISCN, 目录扫描, 弱口令, 文件上传, getshell, 环境变量, WP]
---

{% raw %}
CISCN 2023 西南赛区的 Web 题 do_you_like_read，8 张实操截图，一条「扫描 → 弱口令 → 上传 getshell」的直白链。先 dirsearch 扫 node4.anna.nssnode.cn:26318，扫出 /verify.php 等一堆路径，另有一个后台登录页。对后台用弱口令 admin / admin123 直接登录成功，后台有 admin_add.php 上传点，传一个 php webshell 拿到命令执行；最后发现 flag 不在文件里而在环境变量中，读环境变量解出 NSSCTF{e3cb7891-ace7-414b-8dc5-05f7d0175fe3}。文章按原笔记顺序保留每条 dirsearch 结果、登录过程和上传 payload、读环境变量的命令与最终 flag。

## [CISCN 2023 西南]do_you_like_read
```
┌──(root㉿kali)-[~/桌面]
└─# dirsearch -u http://node4.anna.nssnode.cn:26318
/usr/lib/python3/dist-packages/dirsearch/dirsearch.py:23: DeprecationWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html
  from pkg_resources import DistributionNotFound, VersionConflict

  _|. _ _  _  _  _ _|_    v0.4.3
 (_||| _) (/_(_|| (_| )

Extensions: php, aspx, jsp, html, js | HTTP method: GET | Threads: 25 | Wordlist size: 11460

Output File: /root/桌面/reports/http_node4.anna.nssnode.cn_26318/_26-12-21_08-35-16.txt

Target: http://node4.anna.nssnode.cn:26318/

[08:35:16] Starting:
[08:35:20] 301 -  337B  - /.git  ->  http://node4.anna.nssnode.cn:26318/.git/
[08:35:20] 200 -  272B  - /.git/config
[08:35:20] 200 -   23B  - /.git/HEAD
[08:35:20] 200 -  600B  - /.git/hooks/
[08:35:20] 200 -  416B  - /.git/branches/
[08:35:20] 200 -  603B  - /.git/
[08:35:20] 200 -   73B  - /.git/description
[08:35:21] 200 -  400B  - /.git/index
[08:35:21] 200 -  463B  - /.git/info/
[08:35:21] 200 -  240B  - /.git/info/exclude
[08:35:21] 200 -  191B  - /.git/logs/HEAD
[08:35:21] 301 -  347B  - /.git/logs/refs  ->  http://node4.anna.nssnode.cn:26318/.git/logs/refs/
[08:35:21] 301 -  353B  - /.git/logs/refs/heads  ->  http://node4.anna.nssnode.cn:26318/.git/logs/refs/heads/
[08:35:21] 200 -  485B  - /.git/logs/
[08:35:21] 301 -  355B  - /.git/logs/refs/remotes  ->  http://node4.anna.nssnode.cn:26318/.git/logs/refs/remotes/
[08:35:21] 301 -  362B  - /.git/logs/refs/remotes/origin  ->  http://node4.anna.nssnode.cn:26318/.git/logs/refs/remotes/origin/
[08:35:21] 200 -  191B  - /.git/logs/refs/heads/master
[08:35:21] 200 -  549B  - /.git/objects/
[08:35:21] 200 -  191B  - /.git/logs/refs/remotes/origin/HEAD
[08:35:21] 200 -  107B  - /.git/packed-refs
[08:35:21] 301 -  348B  - /.git/refs/heads  ->  http://node4.anna.nssnode.cn:26318/.git/refs/heads/
[08:35:21] 200 -  476B  - /.git/refs/
[08:35:21] 200 -   41B  - /.git/refs/heads/master
[08:35:21] 301 -  350B  - /.git/refs/remotes  ->  http://node4.anna.nssnode.cn:26318/.git/refs/remotes/
[08:35:21] 301 -  347B  - /.git/refs/tags  ->  http://node4.anna.nssnode.cn:26318/.git/refs/tags/
[08:35:21] 200 -   32B  - /.git/refs/remotes/origin/HEAD
[08:35:21] 301 -  357B  - /.git/refs/remotes/origin  ->  http://node4.anna.nssnode.cn:26318/.git/refs/remotes/origin/
[08:35:21] 200 -   66B  - /.gitattributes
[08:35:21] 403 -  302B  - /.ht_wsr.txt
[08:35:21] 403 -  305B  - /.htaccess.bak1
[08:35:21] 403 -  305B  - /.htaccess.orig
[08:35:21] 403 -  307B  - /.htaccess.sample
[08:35:21] 403 -  305B  - /.htaccess.save
[08:35:21] 403 -  306B  - /.htaccess_extra
[08:35:21] 403 -  305B  - /.htaccess_orig
[08:35:21] 403 -  303B  - /.htaccessBAK
[08:35:21] 403 -  296B  - /.html
[08:35:21] 403 -  303B  - /.htaccessOLD
[08:35:21] 403 -  295B  - /.htm
[08:35:21] 403 -  304B  - /.htaccessOLD2
[08:35:21] 403 -  303B  - /.htaccess_sc
[08:35:21] 403 -  305B  - /.htpasswd_test
[08:35:21] 403 -  301B  - /.htpasswds
[08:35:21] 403 -  302B  - /.httr-oauth
[08:35:22] 403 -  295B  - /.php
[08:35:22] 403 -  296B  - /.php3
[08:35:27] 200 -    1KB - /admin.php
[08:35:28] 302 -    2KB - /admin_edit.php  ->  admin.php
[08:35:34] 200 -    2KB - /books.php
[08:35:34] 200 -    1KB - /cart.php
[08:35:34] 403 -  299B  - /cgi-bin/
[08:35:34] 403 -  309B  - /cgi-bin/awstats.pl
[08:35:34] 403 -  317B  - /cgi-bin/a1stats/a1disp.cgi
[08:35:34] 403 -  307B  - /cgi-bin/awstats/
[08:35:34] 403 -  311B  - /cgi-bin/imagemap.exe?2,2
[08:35:34] 403 -  309B  - /cgi-bin/htmlscript
[08:35:34] 403 -  310B  - /cgi-bin/htimage.exe?2,2
[08:35:34] 403 -  308B  - /cgi-bin/login.cgi
[08:35:34] 403 -  309B  - /cgi-bin/index.html
[08:35:34] 403 -  304B  - /cgi-bin/login
[08:35:34] 403 -  315B  - /cgi-bin/mt/mt-xmlrpc.cgi
[08:35:34] 403 -  308B  - /cgi-bin/login.php
[08:35:34] 403 -  316B  - /cgi-bin/mt7/mt-xmlrpc.cgi
[08:35:34] 403 -  312B  - /cgi-bin/mt-xmlrpc.cgi
[08:35:34] 403 -  308B  - /cgi-bin/mt/mt.cgi
[08:35:34] 403 -  306B  - /cgi-bin/php.ini
[08:35:34] 403 -  305B  - /cgi-bin/mt.cgi
[08:35:34] 403 -  309B  - /cgi-bin/mt7/mt.cgi
[08:35:34] 403 -  307B  - /cgi-bin/printenv
[08:35:34] 403 -  307B  - /cgi-bin/test-cgi
[08:35:34] 403 -  310B  - /cgi-bin/printenv.pl
[08:35:34] 403 -  307B  - /cgi-bin/test.cgi
[08:35:34] 403 -  310B  - /cgi-bin/ViewLog.asp
[08:35:36] 200 -  463B  - /controllers/
[08:35:37] 301 -  341B  - /database  ->  http://node4.anna.nssnode.cn:26318/database/
[08:35:37] 200 -  465B  - /database/
[08:35:40] 200 -  527B  - /functions/
[08:35:40] 301 -  342B  - /functions  ->  http://node4.anna.nssnode.cn:26318/functions/
[08:35:42] 200 -   10KB - /LICENSE
[08:35:43] 200 -   14KB - /logo
[08:35:47] 200 -   18KB - /phpinfo.php
[08:35:49] 200 -   79B  - /README.md
[08:35:50] 403 -  305B  - /server-status/
[08:35:50] 403 -  304B  - /server-status
[08:35:52] 301 -  339B  - /static  ->  http://node4.anna.nssnode.cn:26318/static/
[08:35:53] 301 -  341B  - /template  ->  http://node4.anna.nssnode.cn:26318/template/
[08:35:53] 200 -  484B  - /template/
[08:35:55] 200 -    6B  - /verify.php?id=1&confirm_hash=
```
![image-20261221213213-6nhyf3z](https://toxic1-sudo.github.io/assets/posts/ciscn2023-do-you-like-read-upload/image-20261221213213-6nhyf3z.png)
弱口令
![image-20261221213451-bmoa7wb](https://toxic1-sudo.github.io/assets/posts/ciscn2023-do-you-like-read-upload/image-20261221213451-bmoa7wb.png)
用户名admin
密码admin123
![image-20261221214551-i71b2gg](https://toxic1-sudo.github.io/assets/posts/ciscn2023-do-you-like-read-upload/image-20261221214551-i71b2gg.png)
![image-20261221214635-7cu8s89](https://toxic1-sudo.github.io/assets/posts/ciscn2023-do-you-like-read-upload/image-20261221214635-7cu8s89.png)
![image-20261221214915-vxisys9](https://toxic1-sudo.github.io/assets/posts/ciscn2023-do-you-like-read-upload/image-20261221214915-vxisys9.png)
![image-20261221214929-9llf7z2](https://toxic1-sudo.github.io/assets/posts/ciscn2023-do-you-like-read-upload/image-20261221214929-9llf7z2.png)
上传文件
admin_add.php上传点
![image-20261221221733-vufvu6z](https://toxic1-sudo.github.io/assets/posts/ciscn2023-do-you-like-read-upload/image-20261221221733-vufvu6z.png)
![image-20261221221744-dee68g5](https://toxic1-sudo.github.io/assets/posts/ciscn2023-do-you-like-read-upload/image-20261221221744-dee68g5.png)
flag在环境变量里面
```
NSSCTF{e3cb7891-ace7-414b-8dc5-05f7d0175fe3}
```
{% endraw %}
