---
title: "[鹤城杯 2021] Middle magic：preg_replace 换行绕过 + sha1 数组 + json_decode 弱比较"
date: 2026-12-10 14:32:00 +0800
categories: [CTF竞赛]
tags: [PHP弱比较, preg_replace, sha1绕过, json_decode, 数组绕过, 鹤城杯]
---

三关过滤层层递进的 PHP 弱比较题，每一关考一个不同的“比较不严格”。第一关用 preg_replace 把 aaa 里的 level 替换成注释，再用 preg_match 找 pass_the_level_1#；因为正则带了 ^ 和 $、只匹配单行，用换行符 %0a 开头即可绕过（# 要 URL 编码成 %23）：?aaa=%0apass_the_level_1%23。第二关要求 admin != root_pwd 却 sha1 严格相等，传数组 admin[]=1&root_pwd[]=2，两个数组不同满足 !=，而旧版 PHP 的 sha1 收到数组都返回 NULL，NULL === NULL 过。第三关把 level_3 做 json_decode 后比较 result 与题目变量，传 level_3={"result":0}，让对象属性和数值 0 在弱比较下相等。最终 GET 加 POST 合起来就能拿到 flag。文章逐行拆了源码：为什么 preg_replace 用 ${1}/${2} 引用捕获组、^ 与 $ 的边界含义、strlen<20 的长度限制、以及每一关 payload 为什么成立，属于 PHP 弱比较入门到实战的一份完整样本。
```
 <?php
highlight_file(__FILE__);
include "./flag.php";
include "./result.php";
if(isset($_GET['aaa']) && strlen($_GET['aaa']) < 20){

    $aaa = preg_replace('/^(.*)level(.*)$/', '${1}<!-- filtered -->${2}', $_GET['aaa']);

    if(preg_match('/pass_the_level_1#/', $aaa)){
        echo "here is level 2";

        if (isset($_POST['admin']) and isset($_POST['root_pwd'])) {
            if ($_POST['admin'] == $_POST['root_pwd'])
                echo '<p>The level 2 can not pass!</p>';
        // START FORM PROCESSING
            else if (sha1($_POST['admin']) === sha1($_POST['root_pwd'])){
                echo "here is level 3,do you kown how to overcome it?";
                if (isset($_POST['level_3'])) {
                    $level_3 = json_decode($_POST['level_3']);

                    if ($level_3->result == $result) {

                        echo "success:".$flag;
                    }
                    else {
                        echo "you never beat me!";
                    }
                }
                else{
                    echo "out";
                }
            }
            else{

                die("no");
            }
        // perform validations on the form data
        }
        else{
            echo '<p>out!</p>';
        }

    }

    else{
        echo 'nonono!';
    }

    echo '<hr>';
}

?>
```
思路
- 第一关
存在`^`和`$`，匹配了开始和结尾位置，只能匹配一行的数据，所以使用换行符绕过：
```
?a=%0apass_the_level_1%23
```
此处的`#`号要转换成url编码
- 第二关
sha1()函数弱比较，使用数组绕过
```
admin[]=1&root_pwd[]=2
```
- 第三关
json_decode()函数弱比较，给result传入数字0，当我们传入json字符时，它会转化为同一类型进行比较，这里字符被转为0，我们传入的参数为0。
```
level_3={"result":0}
```
exp
- 具体攻击代码
```
?aaa=%0apass_the_level_1%23
```
POST传入：
```
admin[]=1&root_pwd[]=2&level_3={"result":0}
```
## 分析
```
include "./flag.php";
include "./result.php";
```
包含当前工作目录下的 flag.php 和 result.php 两个文件，并执行里面的 PHP 代码。
```
if(isset($_GET['aaa']) && strlen($_GET['aaa']) < 20)
```
参数值的字节数小于 20，也就是最多 19 字节。
```
$aaa = preg_replace('/^(.*)level(.*)$/', '${1}<!-- filtered -->${2}', $_GET['aaa']);
```
先拆正则`/^(.*)level(.*)$/`：
| 部分 | 意思 |
| --- | --- |
| `^` | 从字符串开头匹配 |
| 第一个`(.*)` | 匹配并记住`level`前面的内容，叫第 1 组 |
| `level` | 匹配字面上的小写`level` |
| 第二个`(.*)` | 匹配并记住`level`后面的内容，叫第 2 组 |
| `$` | 匹配到字符串末尾，或最终换行之前 |
`.*` 中，`.` 默认匹配换行以外的字符，`*` 表示零个或多个。
第二个参数：
```
'${1}<!-- filtered -->${2}'
```
意思是：第 1 组 + 固定文字 <!-- filtered --> + 第 2 组。这里 `${1}`、`${2}` 是替换时引用捕获组，不是普通 PHP 变量。
最后的 `$_GET['aaa']` 就是要处理的原始输入。例如：
```
输入：abclevelxyz
第1组：abc
第2组：xyz

结果：abc<!-- filtered -->xyz
```
```
    if(preg_match('/pass_the_level_1#/', $aaa)){
        echo "here is level 2";
```
正则匹配到这个`pass_the_level_1#`就输出打印`here is level 2`
![image-20261210143249-wjv01ql](https://toxic1-sudo.github.io/assets/posts/hechengbei2021-middle-magic/image-20261210143249-wjv01ql.png)
