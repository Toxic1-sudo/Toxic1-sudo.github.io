---
title: "[LitCTF 2025] easy_file：Base64 弱口令登录 + 短标签上传 + file:// 读取拿 flag（8 图）"
date: 2026-12-20 22:12:00 +0800
categories: [CTF竞赛]
tags: [LitCTF 2025, 文件上传, 文件读取, Base64, 短标签, file://, NSSCTF]
---

{% raw %}
从 `dirsearch -u http://node1.anna.nssnode.cn:27555` 扫出 `/admin.php` 302 跳 `index.html`、`/login.php` 200、`/uploads` 403 开始，登录口抓包发现用户名密码走 Base64 且等号被 URL 编码成 `%3d`，用 `username=YWRtaW4%3D&password=cGFzc3dvcmQ%3d` 进后台拿到文件上传点。上传时短标签直接过过滤，题目源码里还提示了 `file:///` 读取；先试 GET 的 `http://node1.anna.nssnode.cn:27555/admin.php?file:///uploads/1.jpg` 没反应，改成 POST 并去掉 PHP 标签后成功读出 flag：`NSSCTF{d822b2d4-0529-47cc-830d-60aebc5ea7f6}`。笔记里那句「之前的那个 file 是读取文件的」正是本题转折点，8 张截图完整保留目录扫描、编码登录、上传与最终读 flag 的每一步。

## [LitCTF 2025]easy_file
![image-20261220214957-v83gmo1](https://toxic1-sudo.github.io/assets/posts/litctf2025-easy-file-base64-login-short-tag/image-20261220214957-v83gmo1.png)
一个登录的窗口
抓包，他会把名字改成base64编码
```
┌──(root㉿kali)-[/home/kali]
└─# dirsearch -u http://node1.anna.nssnode.cn:27555
/usr/lib/python3/dist-packages/dirsearch/dirsearch.py:23: DeprecationWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html
  from pkg_resources import DistributionNotFound, VersionConflict

  _|. _ _  _  _  _ _|_    v0.4.3
 (_||| _) (/_(_|| (_| )

Extensions: php, aspx, jsp, html, js | HTTP method: GET | Threads: 25 | Wordlist size: 11460

Output File: /home/kali/reports/http_node1.anna.nssnode.cn_27555/_26-12-20_08-51-48.txt

Target: http://node1.anna.nssnode.cn:27555/

[08:51:48] Starting:
[08:51:52] 302 -    0B  - /admin.php  ->  index.html
[08:52:00] 200 -   74B  - /login.php
[08:52:07] 301 -  169B  - /uploads  ->  http://node1.anna.nssnode.cn/uploads/
[08:52:07] 403 -  555B  - /uploads/
```
目录扫描发现需要登录进去有一个文件上传的
先弱口令爆破，发现进行了Base64编码，并将=进行了URL编码。
![image-20261220215828-g37i3uv](https://toxic1-sudo.github.io/assets/posts/litctf2025-easy-file-base64-login-short-tag/image-20261220215828-g37i3uv.png)
![image-20261220215906-j43bcki](https://toxic1-sudo.github.io/assets/posts/litctf2025-easy-file-base64-login-short-tag/image-20261220215906-j43bcki.png)
```
cGFzc3dvcmQ%3d
```
```
username=YWRtaW4%3D&password=cGFzc3dvcmQ%3d
```
![image-20261220220042-2jyv46c](https://toxic1-sudo.github.io/assets/posts/litctf2025-easy-file-base64-login-short-tag/image-20261220220042-2jyv46c.png)
![image-20261220220558-e42hoi8](https://toxic1-sudo.github.io/assets/posts/litctf2025-easy-file-base64-login-short-tag/image-20261220220558-e42hoi8.png)
短标签直接过，再使用前面给我的源码里面的提示`file:///`
```
http://node1.anna.nssnode.cn:27555/admin.php?file:///uploads/1.jpg
```
但是一直没反应
，换成POST
![image-20261220220949-iayfgn5](https://toxic1-sudo.github.io/assets/posts/litctf2025-easy-file-base64-login-short-tag/image-20261220220949-iayfgn5.png)
去掉php标签可以直接过
傻了，之前的那个file是读取文件的，傻了
![image-20261220221157-fl6xn9j](https://toxic1-sudo.github.io/assets/posts/litctf2025-easy-file-base64-login-short-tag/image-20261220221157-fl6xn9j.png)
![image-20261220221228-4uv70jb](https://toxic1-sudo.github.io/assets/posts/litctf2025-easy-file-base64-login-short-tag/image-20261220221228-4uv70jb.png)
得到flag
```
NSSCTF{d822b2d4-0529-47cc-830d-60aebc5ea7f6}
```
{% endraw %}
