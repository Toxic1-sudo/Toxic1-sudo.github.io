---
title: "[FSCTF 2023] 巴巴托斯！：伪造 FSCTF Browser 与 Referer + php://filter 读源码解 base64 flag（3 图）"
date: 2026-12-18 14:27:00 +0800
categories: [CTF竞赛]
tags: [FSCTF 2023, PHP, 文件包含, php://filter, User-Agent, Referer, base64, NSSCTF]
---

{% raw %}
用 `php://filter` 把 `index.php` 整段带出来再 base64 解码，看清包含逻辑：`$in_name === 'show_image.php'` 时直接 `include($in_name)`；否则要同时满足 `HTTP_USER_AGENT` 严格等于 `FSCTF Browser`、`HTTP_REFERER` 严格等于 `127.0.0.1`，才会对任意 `$in_name` 执行 `include($in_name)`，否则回显 `Access Denied! Are you local man?` 或 `Access Denied! I love FSCTF Browser`。按提示绕过限制后读出 flag 文件的 base64 串 `PD9waHANCiRmbGFnPSJOU1NDVEZ7MTI3Y2VhNjUtMGEyNy00NTVmLWJhYTgtMWI4MjUwMGFhMDc1fSI7DQo/Pg==`，解出 `NSSCTF{127cea65-0a27-455f-baa8-1b82500aa075}`。文中给出完整源码与两次 base64 结果，3 张截图对应提示、绕过与解 flag。

## [FSCTF 2023]巴巴托斯！
![image-20261218141705-t2vi9wn](https://toxic1-sudo.github.io/assets/posts/fsctf2023-babatosi-user-agent-referer-filter/image-20261218141705-t2vi9wn.png)
![image-20261218142449-rwmuyto](https://toxic1-sudo.github.io/assets/posts/fsctf2023-babatosi-user-agent-referer-filter/image-20261218142449-rwmuyto.png)
根据提示显示
![image-20261218142758-xq0dcgw](https://toxic1-sudo.github.io/assets/posts/fsctf2023-babatosi-user-agent-referer-filter/image-20261218142758-xq0dcgw.png)
绕过限制
伪协议带出index.php
```
PD9waHANCg0KJGluX25hbWUgPSAkX0dFVFsnZmlsZSddOw0KDQppZiAoaXNzZXQoJGluX25hbWUpKSB7DQogICAgaWYgKCRpbl9uYW1lID09PSAnc2hvd19pbWFnZS5waHAnKSB7DQogICAgCS8vIOebtOaOpeWMheWQq+aWh+S7tg0KICAgIAlpbmNsdWRlKCRpbl9uYW1lKTsNCiAgICB9DQogICAgLy8g5qOA5p+l54m55a6a55qEIFVzZXItQWdlbnQg5ZKMIFJlZmVyZXIg5aS0DQogICAgJHVzZXJfYWdlbnQgPSAkX1NFUlZFUlsnSFRUUF9VU0VSX0FHRU5UJ107DQoNCiAgICAvLyDmo4Dmn6XmnaXmupDlnLDlnYDmmK/lkKbkuLogMTI3LjAuMC4xDQogICAgJGlwX2FkZHJlc3MgPSAkX1NFUlZFUlsnUkVNT1RFX0FERFInXTsNCg0KICAgIGlmICgkdXNlcl9hZ2VudCA9PT0gJ0ZTQ1RGIEJyb3dzZXInKSB7DQogICAgICAgIGlmIChpc3NldCgkX1NFUlZFUlsnSFRUUF9SRUZFUkVSJ10pICYmICRfU0VSVkVSWydIVFRQX1JFRkVSRVInXSA9PT0gJzEyNy4wLjAuMScpIHsNCg0KICAgICAgICAgICAgLy8g5qOA5p+l5paH5Lu25piv5ZCm5a2Y5Zyo5ZKM5Y+v6K+7DQogICAgICAgICAgICBpZiAoaXNzZXQoJGluX25hbWUpKSB7DQogIAkJaW5jbHVkZSgkaW5fbmFtZSk7DQogICAgICAgICAgICB9IGVsc2Ugew0KICAgICAgICAgICAgICAgIGVjaG8gIkludmFsaWQgZmlsZSEiOw0KICAgICAgICAgICAgfQ0KDQogICAgICAgIH0gZWxzZSB7DQogICAgICAgICAgICBlY2hvICJBY2Nlc3MgRGVuaWVkISBBcmUgeW91IGxvY2FsIG1hbj8iOw0KICAgICAgICB9DQogICAgfSBlbHNlIHsNCiAgICAgICAgZWNobyAiQWNjZXNzIERlbmllZCEgSSBsb3ZlIEZTQ1RGIEJyb3dzZXIiOw0KICAgIH0NCn0gZWxzZSB7DQogICAgaGVhZGVyKCdMb2NhdGlvbjogaW5kZXgucGhwP2ZpbGU9c2hvd19pbWFnZS5waHAnKTsNCn0NCj8+
```
```
<?php

$in_name = $_GET['file'];

if (isset($in_name)) {
    if ($in_name === 'show_image.php') {
        // 直接包含文件
        include($in_name);
    }
    // 检查特定的 User-Agent 和 Referer 头
    $user_agent = $_SERVER['HTTP_USER_AGENT'];

    // 检查来源地址是否为 127.0.0.1
    $ip_address = $_SERVER['REMOTE_ADDR'];

    if ($user_agent === 'FSCTF Browser') {
        if (isset($_SERVER['HTTP_REFERER']) && $_SERVER['HTTP_REFERER'] === '127.0.0.1') {

            // 检查文件是否存在和可读
            if (isset($in_name)) {
                include($in_name);
            } else {
                echo "Invalid file!";
            }

        } else {
            echo "Access Denied! Are you local man?";
        }
    } else {
        echo "Access Denied! I love FSCTF Browser";
    }
} else {
    header('Location: index.php?file=show_image.php');
}
?>
```
解出flag
```
PD9waHANCiRmbGFnPSJOU1NDVEZ7MTI3Y2VhNjUtMGEyNy00NTVmLWJhYTgtMWI4MjUwMGFhMDc1fSI7DQo/Pg==
```
```
NSSCTF{127cea65-0a27-455f-baa8-1b82500aa075}
```
{% endraw %}
