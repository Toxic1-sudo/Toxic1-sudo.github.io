---
title: "PHP 函数零基础教程：19 节讲透定义调用 / 参数传递 / return / 作用域 / 类型声明 / 内置函数"
date: 2026-12-18 09:41:00 +0800
categories: [学习资料]
tags: [PHP, 函数, 零基础, 参数传递, return, 作用域, 内置函数, 学习资料]
---

{% raw %}
PHP 函数的零基础完整章节，19 个小节每节都配一段能独立运行的代码和输出对照，适合从没写过函数的人打底。从 function sayHello() 的定义和调用讲起，逐块拆开 function 关键字、函数名、() 里的参数、{} 函数体各自是什么，强调「函数只有被调用后函数体才执行」这个新手最容易卡的点。接着依次覆盖：函数重复调用、带参数、多个参数、用 return 返回结果（以及 return 会立即结束函数、return 和 echo 的区别）、默认参数、参数类型声明、返回值类型声明，再到变量作用域的局部变量 / 全局变量、按值传递与引用传递（&）的区别、数组作为函数参数和函数返回数组、可变数量的参数。最后收在十几个常用内置函数（strlen / count / in_array / isset 等）和函数命名注意事项上，核心总结把函数骨架和局部变量、引用传递等要点再拎一遍。和博客里那篇《PHP CTF 函数速查手册》不同，这篇讲的是函数本身的语法和原理，是读 CMS 源码、写反序列化 POP 链之前该补的地基。无配图，纯代码 + 讲解。

函数是把一段代码封装起来，在需要时通过函数名重复调用。
PHP 函数主要分为：
- 内置函数：PHP 已经提供，例如 `count()`、`strlen()`。
- 自定义函数：程序员使用 `function` 自己编写。
下面每段 PHP 代码都可以独立运行。
## 1. 定义和调用函数
使用 `function` 定义函数：
```
<?php

function sayHello()
{
    echo "你好，欢迎学习 PHP！";
}

sayHello();

?>
```
各部分含义：
```
function sayHello()
```
- `function`：声明函数
- `sayHello`：函数名
- `()`：存放函数参数
- `{}`：函数体，存放需要执行的代码
调用函数：
```
sayHello();
```
函数只有被调用后，函数体中的代码才会执行。
## 2. 函数可以重复调用
定义一次函数，可以调用多次：
```
<?php

function sayHello()
{
    echo "你好！
";
}

sayHello();
sayHello();
sayHello();

?>
```
输出：
```
你好！
你好！
你好！
```
这可以减少重复代码。
## 3. 带参数的函数
参数用于把外部数据传入函数。
```
<?php

function sayHello($name)
{
    echo "你好，" . $name . "！
";
}

sayHello("小明");
sayHello("小红");

?>
```
第一次调用：
```
sayHello("小明");
```
字符串 `"小明"` 会传给 $name，相当于函数内部暂时执行：
```
$name = "小明";
```
这里要区分两个概念：
- 形式参数：定义函数时的 $name
- 实际参数：调用函数时的 `"小明"`
## 4. 多个参数
多个参数之间使用逗号分隔：
```
<?php

function introduce($name, $age)
{
    echo "我叫" . $name . "，今年" . $age . "岁。
";
}

introduce("小明", 18);
introduce("小红", 20);

?>
```
参数按照位置传递：
```
introduce("小明", 18);
```
对应关系是：
```
$name = "小明"
$age = 18
```
如果顺序写反，数据对应关系也会改变。
## 5. 使用 `return` 返回结果
`return` 可以把函数的计算结果返回给调用位置。
```
<?php

function add($a, $b)
{
    return $a + $b;
}

$result = add(10, 20);

echo "计算结果：" . $result;

?>
```
执行过程：
- 把 `10` 传给 $a
- 把 `20` 传给 $b
- 计算 `$a + $b`
- `return` 返回 `30`
- $result 得到 `30`
也可以直接使用返回值：
```
<?php

function add($a, $b)
{
    return $a + $b;
}

echo add(10, 20);

?>
```
## 6. `return` 会立即结束函数
函数执行到 `return` 后，后面的代码不会继续执行。
```
<?php

function checkAge($age)
{
    if ($age < 18) {
        return "未成年";
    }

    return "已成年";
}

echo checkAge(20);

?>
```
当 $age 是 `20` 时：
```
20 < 18
```
条件为 `false`，所以返回：
```
已成年
```
如果调用：
```
checkAge(16)
```
会执行：
```
return "未成年";
```
函数立即结束，不会继续执行后面的：
```
return "已成年";
```
## 7. `return` 和 `echo` 的区别
`echo` 是直接输出内容：
```
<?php

function add($a, $b)
{
    echo $a + $b;
}

add(10, 20);

?>
```
`return` 是把结果交给函数外部：
```
<?php

function add($a, $b)
{
    return $a + $b;
}

$result = add(10, 20);

echo $result * 2;

?>
```
输出：
```
60
```
简单理解：
| 语句 | 作用 |
| --- | --- |
| `echo` | 把内容显示出来 |
| `return` | 返回结果并结束函数 |
负责计算的函数通常使用 `return`，这样返回值还可以继续参与其他计算。
## 8. 默认参数
可以给参数设置默认值：
```
<?php

function sayHello($name = "游客")
{
    echo "你好，" . $name . "！
";
}

sayHello("小明");
sayHello();

?>
```
输出：
```
你好，小明！
你好，游客！
```
调用：
```
sayHello();
```
没有传入参数，因此 $name 使用默认值 `"游客"`。
有默认值的参数通常放在没有默认值的参数后面：
```
<?php

function introduce($name, $age = 18)
{
    echo "姓名：" . $name . "
";
    echo "年龄：" . $age . "
";
}

introduce("小明");
introduce("小红", 20);

?>
```
输出
```

姓名：小明
年龄：18
姓名：小红
年龄：20
```
## 9. 参数类型声明
可以规定参数必须是什么数据类型：
```
<?php

function add(int $a, int $b)
{
    return $a + $b;
}

echo add(10, 20);

?>
```
这里：
```
int $a
```
表示 $a 应该是整数。
常见类型：
| 类型 | 含义 |
| --- | --- |
| `int` | 整数 |
| `float` | 浮点数 |
| `string` | 字符串 |
| `bool` | 布尔值 |
| `array` | 数组 |
| `object` | 对象 |
字符串参数示例：
```
<?php

function welcome(string $name)
{
    echo "欢迎你，" . $name;
}

welcome("小明");

?>
```
## 10. 返回值类型声明
可以规定函数返回什么数据类型：
```
<?php

function add(int $a, int $b): int
{
    return $a + $b;
}

$result = add(10, 20);

echo $result;

?>
```
这里：
```
): int
```
表示函数必须返回整数。
返回字符串：
```
<?php

function getName(): string
{
    return "小明";
}

echo getName();

?>
```
不返回结果时，可以使用 `void`：
`void`：这个函数不返回结果，只负责执行操作
```
<?php

function sayHello(): void
{
    echo "你好！";
}

sayHello();

?>
```
## 11. 局部变量
在函数内部定义的变量叫作局部变量，只能在函数内部使用。
```
<?php

function test()
{
    $message = "函数内部的变量";

    echo $message;
}

test();

?>
```
下面这样通常不可以：
```
<?php

function test()
{
    $message = "函数内部的变量";
}

test();

echo $message;

?>
```
因为 $message 只属于 `test()` 函数内部，函数外部无法直接使用。
## 12. 全局变量
在函数外部定义的变量叫作全局变量。
```
<?php

$name = "小明";

function showName()
{
    global $name;

    echo $name;
}

showName();

?>
```
函数内部默认不能直接使用外部变量：
```
$name = "小明";
```
需要使用：
```
global $name;
```
作用：
在函数内部，创建一个指向全局作用域同名变量的引用，让函数内的 `$name` 和外面全局的 `$name` 变成同一个变量。
不过实际开发中，更推荐通过参数传入：
```
<?php

$name = "小明";

function showName($userName)
{
    echo $userName;
}

showName($name);

?>
```
这种写法的数据来源更加清晰。
## 13. 按值传递参数
PHP 默认使用按值传递。修改函数参数，不会影响外部变量。
```
<?php

function changeNumber($number)
{
    $number = 100;

    echo "函数内部：" . $number . "
";
}

$num = 10;

changeNumber($num);

echo "函数外部：" . $num;

?>
```
输出：
```
函数内部：100
函数外部：10
```
函数中的 $number 可以理解为 $num 的一份副本。
## 14. 引用传递参数
在参数前添加 `&`，函数内部的修改会影响外部变量。
```
<?php

function changeNumber(&$number)
{
    $number = 100;
}

$num = 10;

changeNumber($num);

echo $num;

?>
```
输出：
```
100
```
这里：
```
&$number
```
表示 $number 和外部的 $num 指向同一份数据。
普通情况下建议使用按值传递，只有明确需要修改外部变量时才使用引用传递。
## 15. 数组作为函数参数
数组也可以传入函数：
```
<?php

function showNames(array $names): void
{
    foreach ($names as $name) {
        echo $name . "
";
    }
}

$users = ["小明", "小红", "小刚"];

showNames($users);

?>
```
这里：
```
array $names
```
表示 $names 参数应该接收一个数组。
## 16. 函数返回数组
函数也可以返回数组：
```
<?php

function getUser(): array
{
    return [
        "name" => "小明",
        "age" => 18
    ];
}

$user = getUser();

echo "姓名：" . $user["name"] . "
";
echo "年龄：" . $user["age"] . "
";

?>
```
函数返回整个数组，然后赋给 $user。
## 17. 可变数量的参数
如果不确定调用函数时会传入多少个参数，可以使用 `...`：
```
<?php

function addAll(...$numbers)
{
    $total = 0;

    foreach ($numbers as $number) {
        $total += $number;
    }

    return $total;
}

echo addAll(10, 20, 30, 40);

?>
```
输出：
```
100
```
这里：
```
...$numbers
```
会把传入的所有参数收集到 $numbers 数组中。
拿示例调用 `addAll(10,20,30,40)` 走一遍流程：
- `$total = 0`
- 遇到 10 → `$total = 0 + 10 = 10`
- 遇到 20 → `$total = 10 + 20 = 30`
- 遇到 30 → `$total = 30 + 30 = 60`
- 遇到 40 → `$total = 60 + 40 = 100`
- 返回 `$total`，结果就是 100
简单一句话：\$total 就是用来存放所有数字累加之后总和的变量。
## 18. 常见 PHP 内置函数
PHP 本身提供了大量内置函数。
### `strlen()` 获取字符串长度
```
<?php

$text = "hello";

$length = strlen($text);

echo "字符串长度：" . $length;

?>
```
输出
```
字符串长度：5
```
### `count()` 获取数组元素数量
```
<?php

$names = ["小明", "小红", "小刚"];

echo "数组长度：" . count($names);

?>
```
输出：
```
数组长度：3
```
### `in_array()` 查找数组值
```
<?php

$names = ["小明", "小红", "小刚"];

if (in_array("小红", $names, true)) {
    echo "找到了小红";
} else {
    echo "没有找到小红";
}

?>
```
### `isset()` 判断变量是否存在且不为 `null`
```
<?php

$name = "小明";

if (isset($name)) {
    echo "变量存在";
} else {
    echo "变量不存在";
}

?>
```
## 19. 函数命名注意事项
函数名应该能够说明函数的用途：
```
<?php

function calculateTotal($price, $number)
{
    return $price * $number;
}

$total = calculateTotal(10, 5);

echo "总价：" . $total;

?>
```
推荐使用：
```
calculateTotal()
checkAge()
getUserName()
showMessage()
```
不要使用含义不清楚的名称：
```
a()
test1()
abc()
```
函数名不能以数字开头：
```
// 错误
function 1test()
{
}
```
可以使用字母或下划线开头：
```
<?php

function test1()
{
    echo "正确的函数名";
}

function _test()
{
    echo "也可以使用下划线开头";
}

test1();
echo "
";
_test();

?>
```
## 核心总结
最基本的无参数函数：
```
<?php

function sayHello()
{
    echo "你好！";
}

sayHello();

?>
```
带参数并返回结果的函数：
```
<?php

function add(int $a, int $b): int
{
    return $a + $b;
}

$result = add(10, 20);

echo $result;

?>
```
需要重点记住：
```
function 函数名(参数)
{
    return 返回值;
}

$result = 函数名(实际参数);
```
- `function` 用于定义函数。
- 参数用于接收外部数据。
- 调用函数时才会执行函数体。
- `return` 用于返回结果并结束函数。
- 函数内部的普通变量属于局部变量。
{% endraw %}
