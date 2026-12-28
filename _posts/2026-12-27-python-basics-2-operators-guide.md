---
title: "Python 基础（二）：算术、赋值、比较、逻辑、位、成员、身份运算符与优先级（9 节实测示例）"
date: 2026-12-27 21:29:00 +0800
categories: [Web]
tags: [Python, 零基础, 运算符, 位运算, 短路求值, 优先级, 学习资料]
---

{% raw %}
12-27 新增的 Python 基础第二讲，接着基础（一）把 9 类运算符一次走完，示例为重新编写的 Python 3 代码，输出在本机 Python 3.14.0 实测。算术部分讲 `/` 与 `//`、`%` 的差别和负数取模同号规律，配 `divmod` 四组正负样例；赋值部分看 `+=` 对列表等可变对象会原地改动以及同时交换；比较部分用 `90 <= highest < 100` 演示链式比较；逻辑部分看 `and`/`or` 短路返回值与 `available > 0 and 60 / available >= 10` 避开除零；位运算部分给 `& | ^ ~ << >>` 和 `number & -number` 取最低位 1；成员运算用拒绝名单与会员名单的先后决定价格；身份运算区分 `==` 与 `is`，顺带记录 CPython 整数对象复用在 256/257、-5/-6 上的本机表现；最后按优先级表验证括号、`**`、移位与 `not and or` 的结合方式。每节都是可直接复制运行的短代码加真实输出。

根据 TKar0 的《python基础-2》整理。示例为重新编写的 Python 3 代码，输出在本机 Python 3.14.0 中实测。CSDN 原文 · 原文许可 CC BY-SA 4.0 · Python 表达式参考
## 算术运算符
`+`、`-`、`*` 分别做加减乘，`**` 求幂。两个整数做 `/` 得到浮点数。除数为 `0` 时，`/`、`//` 和 `%` 都会抛出 `ZeroDivisionError`。`//` 将商向下取整，`%` 给出与该商对应的余数。对整数且 `b != 0`，有 `a == (a // b) * b + a % b`。非零余数与除数同号。
### 从标准输入读取两个整数
```
first = int(input())
second = int(input())

print("和", first + second)
print("差", first - second)
print("积", first * second)
print("商", first / second)
print("向下取整", first // second)
print("余数", first % second)
print("平方", first ** 2)
```
样例输入
```
18
4
```
实际输出
```
和 22
差 14
积 72
商 4.5
向下取整 4
余数 2
平方 324
```
### 验证负数取模和整除
```
for dividend, divisor in [(206, 13), (-19, 4), (19, -4), (-19, -4)]:
    quotient, remainder = divmod(dividend, divisor)
    print(f"{dividend} // {divisor} = {quotient}, {dividend} % {divisor} = {remainder}")
```
实际输出
```
206 // 13 = 15, 206 % 13 = 11
-19 // 4 = -5, -19 % 4 = 1
19 // -4 = -5, 19 % -4 = -1
-19 // -4 = 4, -19 % -4 = -3
```
## 赋值运算符
`=` 将右侧结果绑定给左侧的变量。`+=`、`-=`、`*=`、`/=`、`//=`、`%=`、`**=` 先运算再更新目标。对列表等可变对象，`+=` 还可能直接修改原对象。交换时先算完右侧，再给左侧赋值。
### 更新余额并交换两个变量
```
balance = 18
balance += 6
balance //= 5
print("余额", balance)

left, right = 12, 35
left, right = right, left
print(f"left={left}, right={right}")
```
实际输出
```
余额 4
left=35, right=12
```
## 比较运算符
`==` 和 `!=` 比较值是否相等，`<`、`<=`、`>`、`>=` 比较大小。对常见内置类型，比较结果是 `True` 或 `False`。`a <= b < c` 同时要求 `a <= b` 和 `b < c`。
### 找出最高分
```
scores = [67, 91, 84]
highest = scores[0]

for score in scores[1:]:
    if score > highest:
        highest = score

print("最高分", highest)
print("是否在 90 到 99 之间", 90 <= highest < 100)
print("是否满分", highest == 100)
```
实际输出
```
最高分 91
是否在 90 到 99 之间 True
是否满分 False
```
## 逻辑运算符
`and` 在左值为假时直接返回左值，否则求并返回右值。`or` 在左值为真时直接返回左值，否则求并返回右值。`not` 总是得到布尔值。示例用 `1` 和 `0` 表示真与假，通过字典将输入映射为布尔值。
### 读取开关值并观察短路
```
switches = {"0": False, "1": True}
online = switches[input().strip()]
has_ticket = switches[input().strip()]

print("and", online and has_ticket)
print("or", online or has_ticket)
print("not", not online, not has_ticket)

available = 0
print("有库存且均价至少为 10", available > 0 and 60 / available >= 10)
print("默认名称", "" or "guest")
```
样例输入
```
0
1
```
实际输出
```
and False
or True
not True False
有库存且均价至少为 10 False
默认名称 guest
```
## 位运算符
`&`、`|`、`^` 逐位执行与、或、异或。`~n` 等于 `-n - 1`。对整数，左移 `k` 位等于乘以 `2 ** k`，右移 `k` 位等于对 `2 ** k` 做向下取整除法。
### 查看二进制结果和移位
```
left, right = 0b1100, 0b1010
print(f"AND {left & right:04b}")
print(f"OR  {left | right:04b}")
print(f"XOR {left ^ right:04b}")
print("取反", ~left)
print("左移三位", left << 3)
print("右移两位", left >> 2)
```
实际输出
```
AND 1000
OR  1110
XOR 0110
取反 -13
左移三位 96
右移两位 3
```
### 只取最低位的 1
`number & -number` 保留最低位的 1，其余位清零。输入 `0` 时结果为 `0`。
```
number = int(input())
print("输入的二进制", bin(number))
lowest_bit = number & -number
print("保留后的二进制", bin(lowest_bit))
print("十进制", lowest_bit)
```
样例输入
```
40
```
实际输出
```
输入的二进制 0b101000
保留后的二进制 0b1000
十进制 8
```
## 成员运算符
`in` 检查成员，`not in` 检查缺失。对字典默认查键，对字符串查子串。这个计价例子先查拒绝名单，使同时出现在两份名单里的顾客得到 `-1`。
### 按名单决定价格
```
from decimal import Decimal

members = {"Lin", "Ming"}
blocked = {"Ming"}
price = Decimal("128.00")

for customer in ("Lin", "Ming", "Qiao"):
    if customer in blocked:
        print(customer, -1)
    elif customer in members:
        print(customer, f"{price * Decimal('0.70'):.2f}")
    else:
        print(customer, f"{price:.2f}")

print("Lin 可以购买", "Lin" not in blocked)
```
实际输出
```
Lin 89.60
Ming -1
Qiao 128.00
Lin 可以购买 True
```
## 身份运算符
`is` 检查两个变量是否引用同一个对象，`is not` 给出相反结果。检查值相等用 `==`，判断空值常用 `is None`。两个列表适合演示值相同但对象独立的情况。
### 区分相等的值和同一个对象
```
original = [2, 4]
alias = original
copy = original.copy()

print("与副本值相等", original == copy)
print("与别名是同一对象", original is alias)
print("与副本是不同对象", original is not copy)
print("值为空", original is None)
```
实际输出
```
与副本值相等 True
与别名是同一对象 True
与副本是不同对象 True
值为空 False
```
### 在本机观察整数对象复用
整数对象复用属于 CPython 的实现细节，下面是本机结果。两次调用 `int()`，逐项打印各自的结果。
```
for text in ("256", "257", "-5", "-6"):
    left = int(text)
    right = int(text)
    print(text, left == right, left is right)
```
实际输出
```
256 True True
257 True False
-5 True True
-6 True False
```
## 运算符优先级
常用运算从高到低依次为括号分组、`**`、一元 `+ - ~`、`* / // %`、`+ -`、`<< >>`、`&`、`^`、`|`、比较与成员及身份判断、`not`、`and`、`or`。`**` 从右向左结合，其右侧可直接接一元负号，如 `2 ** -2`。
### 验证括号、幂和移位的绑定方式
```
print(3 + 2 * 5 ** 2)
print((3 + 2) * 5 ** 2)
print(-3 ** 2, (-3) ** 2)
print(2 ** 3 ** 2, 2 ** -2)
print(1 << 2 + 1)
print(not 4 > 3 or True and False)
```
实际输出
```
53
125
-9 9
512 0.25
8
False
```
{% endraw %}
