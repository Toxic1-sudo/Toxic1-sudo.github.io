---
title: "[HCTF 2018] Warmup：checkFile 三轮校验与 urldecode 二次截断绕过，文件包含读 flag（4 图）"
date: 2026-12-17 21:43:00 +0800
categories: [CTF竞赛]
tags: [HCTF 2018, PHP, 文件包含, mb_substr, urldecode, NSSCTF, Writeup]
---

{% raw %}
第一周合集中的 HCTF 2018 Warmup，源码里 `emmm::checkFile` 对 `$page` 做三轮白名单判断：直接命中 `source.php`/`hint.php`，按 `?` 截断后再判，以及先 `urldecode` 再按 `?` 截断。因为最终 `include $_REQUEST['file']` 用的是未解码的原始值，而第三轮会替你把 `%3f` 解成 `?` 再截断，只要把 `?` 编码进白名单路径后面就能让校验通过、包含到上层文件。笔记保留完整 `checkFile` 源码、`static` 与 `&$page` 引用传参的说明、从 `hint.php` 试起的三张截图和 `NSSCTF{2a9402b7-eb82-4148-b784-dd3e6ed42722}`。

## [HCTF 2018]Warmup
![image-20261217212415-v1wottr](https://toxic1-sudo.github.io/assets/posts/hctf2018-warmup-checkfile-include/image-20261217212415-v1wottr.png)
源码里面有一个php文件
```
<?php
    highlight_file(__FILE__);
    class emmm
    {
        public static function checkFile(&$page)
        {
            $whitelist = ["source"=>"source.php","hint"=>"hint.php"];
            if (! isset($page) || !is_string($page)) {  //通过引用接受参数
                echo "you can't see it";
                return false;
            }

            if (in_array($page, $whitelist)) { //  第一轮
                return true;
            }

            $_page = mb_substr(   //第二轮
                $page,
                0,
                mb_strpos($page . '?', '?')
            );
            if (in_array($_page, $whitelist)) {
                return true;
            }

            $_page = urldecode($page);
            $_page = mb_substr(
                $_page,
                0,
                mb_strpos($_page . '?', '?')
            );
            if (in_array($_page, $whitelist)) {
                return true;
            }
            echo "you can't see it";
            return false;
        }
    }

    if (! empty($_REQUEST['file'])
        && is_string($_REQUEST['file'])
        && emmm::checkFile($_REQUEST['file'])
    ) {
        include $_REQUEST['file'];
        exit;
    } else {
        echo "<br><img src=\"https://i.loli.net/2018/11/01/5bdb0d93dc794.jpg\" />";
    }
?>
```
```
public static function checkFile(&$page)
```
`static`-静态方法，不需要创建对象就能调用
&$page
引用传参
```
$page   // 接收到的原始值
$_page  // 另外创建的临时变量
```
尝试传一个hint.php
![image-20261217214226-lkf4pnr](https://toxic1-sudo.github.io/assets/posts/hctf2018-warmup-checkfile-include/image-20261217214226-lkf4pnr.png)
![image-20261217214247-3ncbo2a](https://toxic1-sudo.github.io/assets/posts/hctf2018-warmup-checkfile-include/image-20261217214247-3ncbo2a.png)
![image-20261217214328-jx5wcy4](https://toxic1-sudo.github.io/assets/posts/hctf2018-warmup-checkfile-include/image-20261217214328-jx5wcy4.png)
```
NSSCTF{2a9402b7-eb82-4148-b784-dd3e6ed42722}
```
{% endraw %}
