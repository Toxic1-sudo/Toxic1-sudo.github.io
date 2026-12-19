---
title: "[GCCCTF 2025] PHP签到：magic hash + HMAC 伪造，key 从 Cookie 来就能自己算"
date: 2026-12-03 14:17:00 +0800
categories: [CTF竞赛]
tags: [GCCCTF, Web, PHP, magic hash, HMAC, 签名伪造]
---

源码审计 + 参数伪造的签到题。flag 先放这：`GCCCTF{8c8499c6-9f76-4e4f-b15b-12f71210c602}`。
![image-20261202221420-gtc4kst](https://toxic1-sudo.github.io/assets/posts/gccctf-2025-php-signin/image-20261202221420-gtc4kst.png)
前端什么也没有，源码里面只是一些前端的渲染
![image-20261202221622-h032y2g](https://toxic1-sudo.github.io/assets/posts/gccctf-2025-php-signin/image-20261202221622-h032y2g.png)
提示页面有一个机器人的，然后扫目录得到一个文件
```
/robots.txt
```
![image-20261202221708-81eqkrl](https://toxic1-sudo.github.io/assets/posts/gccctf-2025-php-signin/image-20261202221708-81eqkrl.png)
又得到一个php的文件，得到源码
```
<?php

header('Content-Type: text/plain; charset=UTF-8');

if (!isset($_GET['user'], $_GET['token'], $_GET['sig'], $_GET['ts'], $_GET['nonce'])) {
    readfile(__FILE__);
    exit;
}

$user   = (string)$_GET['user'];
$token  = (string)$_GET['token'];
$sig    = (string)$_GET['sig'];
$ts     = (int)$_GET['ts'];
$nonce  = (string)$_GET['nonce'];

$xff = $_SERVER['HTTP_X_FORWARDED_FOR'] ?? '';
if (strpos($xff, '127.0.0.1') === false && strpos($xff, '::1') === false) {
    exit('hacker!');
}

if (base64_decode($nonce) === false || !preg_match('/^[A-Za-z0-9+\/=]+$/', $nonce)) {
    exit('hacker!!');
}

if (time() - $ts <= 60) {
    // ok
} else {
    exit('expired!');
}

if (strpos($user, 'admin') == false) {
//所以“有 admin”的结果是一个数字，“没有”才是 false
    $key = $_COOKIE['authkey'] ?? 'NULL';  //??判断变量是否存在
    $mac = hash_hmac('md5', $user . $token . $ts, $key);

    if (substr($mac, 0, 6) == substr($sig, 0, 6)) {

        $stored_hash = '0e830400451993494058024219903391';
        if (md5($token) == $stored_hash) {
            @readfile('/flag');
        } else {
            exit('hacker!!!');
        }

    } else {
        exit('hacker!!!!');
    }

} else {
    exit('blocked user');
}
```
`strpos`查找字符串首次出现的位置 `strpos(字符串, 要找的内容)`
例子
```
strpos("admin",  "admin")   →  int(0)     在第 0 个字符就找到了
strpos("xadmin", "admin")   →  int(1)     在第 1 个字符找到
strpos("guest",  "admin")   →  bool(false) 完全没有
```
```
$xff = $_SERVER['HTTP_X_FORWARDED_FOR'] ?? '';
if (strpos($xff, '127.0.0.1') === false && strpos($xff, '::1') === false) {
    exit('hacker!');
}
```
//`'::1'` 是 IPv6 版的 127.0.0.1，也就是 IPv6 的本地回环地址
```
if (base64_decode($nonce) === false || !preg_match('/^[A-Za-z0-9+\/=]+$/', $nonce)) {
    exit('hacker!!');
}
```
两个检查里只要有一个不通过，就拦下。它不会在“成功”时结束；只有两个都通过，才会继续往下执行。
```
if (time() - $ts <= 60) {
    // ok
} else {
    exit('expired!');
}
```
这个请求如果是在60秒内发出去的就放行，超过就`expired`
```
if (strpos($user, 'admin') == false)
```
检测在`$user`里面`admin`的位置
例子
| user | `strpos` 返回 | 转成布尔 | `== false` | 结果 |
| --- | --- | --- | --- | --- |
| `admin` | `0` | false | true | 进入下一关 |
| `admin123` | `0` | false | true | 进入下一关 |
| `guest` | `false` | false | true | 进入下一关 |
| `xadmin` | `1` | true | false | blocked user |
| `superadmin` | `5` | true | false | blocked user |
```
$key = $_COOKIE['authkey'] ?? 'NULL';
```
从 cookie 里取 `authkey`，取不到就用字符串 `'NULL'`
```
 $mac = hash_hmac('md5', $user . $token . $ts, $key);
```
`hash_hmac` 的三个参数：
| 位置 | 是什么 | 这里的值 |
| --- | --- | --- |
| 第一个 | 用哪种算法 | `'md5'` |
| 第二个 | 要盖的内容 | `$user . $token . $ts` 拼成一串 |
| 第三个 | 印章（密钥） | `$key` |
所以 HMAC 的作用是：证明“这三个参数确实是我发的，中途没被人改过”，而且证明“我知道那个 key”。
但是我们可以修改这个`key`，这个我们是知道的，所以就能直接算出正确的章，服务器校验的时候当然也就对应的上
```
 if (substr($mac, 0, 6) == substr($sig, 0, 6))
```
从`$mac的开头取6个和$sig做比对，必须要一致`
```
$stored_hash = '0e830400451993494058024219903391';
        if (md5($token) == $stored_hash) {
            @readfile('/flag');
```
最后这个是md5的弱比较
![image-20261203135452-6wx9ht0](https://toxic1-sudo.github.io/assets/posts/gccctf-2025-php-signin/image-20261203135452-6wx9ht0.png)
这里应该是时间戳的原因
![image-20261203135554-6ercdir](https://toxic1-sudo.github.io/assets/posts/gccctf-2025-php-signin/image-20261203135554-6ercdir.png)
得到flag
```
GCCCTF{8c8499c6-9f76-4e4f-b15b-12f71210c602}
```
## ts 的来源
`ts` 是我自己编出来的，代码并不会生成它，只负责验证它。
```bash
date +%s
```
这条命令输出当前 Unix 时间戳（从 1970 年到现在过了多少秒），比如 `1796277328`。我再把它 `+3600`，就得到 `1796280928`，也就是当前时间往后推一小时。
为什么要往后推？因为代码只判断 `time() - $ts <= 60`，当 ts 位于未来时，算出来是负数，负数也 `<= 60`，同样能通过。这样我这一组参数就有 1 小时的可用时间，不用赶在 60 秒内。
## sig 的来源
`sig` 是我用代码里那一行公式算出来的：
```php
$mac = hash_hmac('md5', $user . $token . $ts, $key);
```
公式里有四个输入，而这四个输入我全知道：
| 输入 | 值 | 谁定的 |
| --- | --- | --- |
| `$user` | `admin` | 我填的 |
| `$token` | `QNKCDZO` | 我填的（md5 是 0e 魔术哈希） |
| `$ts` | `1796280928` | 我填的 |
| `$key` | `abc` | 我填的（`Cookie: authkey=abc`） |
代入后：
```plaintext
hash_hmac("md5", "admin" . "QNKCDZO" . "1796280928", "abc")
= 668dc9f9034c3de169797564f4d53d36
```
`sig` 我就填这串。服务器收到后会拿同样的四个值再算一遍，算出来一样，就放行。
## 关键点
这道题之所以能自己算，就一句话：key 从 cookie 来，是我给的。
正常情况下 key 应该写在服务器代码里，客户端永远看不到。那样的话，我虽然知道 user、token、ts，但不知道 key，就算不出 mac，签名才真正起到防护作用。
这道题把 key 放在 `$_COOKIE['authkey']` 里，等于把印章交到我手上。所以我从“伪造不出来”变成“想算什么算什么”。
## 你自己复现
把下面整段存成 `s.php`，运行 `php s.php`：
```php
<?php
$user  = "admin";
$token = "QNKCDZO";
$ts    = time() + 3600;
$key   = "abc";

echo "ts=" . $ts . "\n";
echo "sig=" . hash_hmac("md5", $user . $token . $ts, $key) . "\n";
```
它会直接打印出 `ts` 和 `sig` 两行，复制到 Burp 里就行。
如果你要改 key，比如换成 `xyz`，就只改 `$key` 那一行，`sig` 会自动跟着变；改完记得 cookie 里的 `authkey` 也要跟着改成 `xyz`，两边必须一致。
