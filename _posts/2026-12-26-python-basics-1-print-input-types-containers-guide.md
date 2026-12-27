---
title: "Python 基础（一）：print/input、数字运算、字符串、list/tuple/set/dict、类型转换与变量赋值（9 节可运行示例）"
date: 2026-12-26 11:16:00 +0800
categories: [Web]
tags: [Python, 零基础, print, input, list, tuple, set, dict, 类型转换, 学习资料]
---

{% raw %}
12-26 新增的 Python 入门整理，参考 TKar0 的 CSDN 原文重写示例，9 节代码都用本机 Python 跑过并附真实输出。从 `print()`/`input()` 输入返回字符串讲起，接着是 int/float/bool/complex 与 `/`、`//`、`%`、`**` 的运算差别，字符串的引号、下标与 `-1`、三引号多行，list 的切片与 append/改值，tuple 不可变与单元素逗号，set 自动去重与交并差对称差，dict 按键取值、`get()`、更新与插入顺序，`int()`/`float()`/`str()`/`encode()`/`decode()`/`{:.2f}` 类型转换，最后到 `=` 绑定、链式赋值、解包与大小写敏感。每节都是一段可直接复制运行的短代码加对应输出，适合零基础边敲边对照。

每节放一段 Python 示例，下面附运行输出。
参考：TKar0 的 CSDN 原文。示例为学习笔记重写，输出已用本机 Python 验证。
## 1．`print()` 和 `input()`
`print()` 显示内容。`input()` 等待输入，返回字符串。运行时输入 `12` 并回车。
```
value = input("请输入数字：")
print(value)
print(type(value).__name__)
print(int(value) + 1)
```
运行输出
```
请输入数字：12
12
str
13
```
## 2．数字与运算
用 `type()` 看类型。`/` 做真除法，`//` 向下取整，`%` 取余，`**` 求幂。布尔值的类型是 `bool`。
```
print(type(8).__name__, type(2.5).__name__)
print(type(False).__name__, type(2 + 3j).__name__)
print(8 + 2, 8 - 2, 8 * 2)
print(7 / 2, 7 // 2, 7 % 2, 2 ** 3)
print(-7 // 2)
```
运行输出
```
int float
bool complex
10 6 16
3.5 3 1 8
-4
```
## 3．字符串
用成对的引号写字符串。`\n` 表示换行。下标从 `0` 开始，`-1` 取最后一项。三引号还可以直接写多行。
```
name = "Python"
print(name[0], name[-1])
print("It's ready")
print("开始\n结束")
print(len("你好"))
```
运行输出
```
P n
It's ready
开始
结束
2
```
## 4．列表 `list`
列表按位置取值，也可以追加或修改。`[1:3]` 从下标 `1` 开始，取到下标 `3` 前。
```
items = ["A", "B", "C"]
print(items[0], items[1:3])
items.append("D")
items[0] = "X"
print(items)
```
运行输出
```
A ['B', 'C']
['X', 'B', 'C', 'D']
```
## 5．元组 `tuple`
元组也能按下标取值和切片，建好后不能替换某个位置。只有一个元素时，逗号决定它是元组。
```
point = (10, 20, 30)
print(point[-1], point[:2])
print(point + (40,))
print((10,) * 3)
print(type((10,)).__name__, type((10)).__name__)
```
运行输出
```
30 (10, 20)
(10, 20, 30, 40)
(10, 10, 10)
tuple int
```
## 6．集合 `set`
集合会去重，也能判断成员是否存在。集合本身不保证迭代顺序，这里用 `sorted()` 让输出固定。空集合写 `set()`，`{}` 是空字典。
```
a = {1, 2, 2, 3}
b = {3, 4}
print(sorted(a))
print(2 in a)
print(sorted(a - b), sorted(a | b))
print(sorted(a & b), sorted(a ^ b))
```
运行输出
```
[1, 2, 3]
True
[1, 2] [1, 2, 3, 4]
[3] [1, 2, 4]
```
## 7．字典 `dict`
按键取值。键得可哈希，例如字符串；同一个键再次赋值会更新原值。现代 Python 的字典保留插入顺序。
```
data = {"name": "Alice", "score": 80}
print(data["name"])
print(data.get("level", 0))
data["score"] = 90
print(list(data.keys()))
print(list(data.values()))
```
运行输出
```
Alice
0
['name', 'score']
['Alice', 90]
```
## 8．类型转换
`int()` 转整数，`float()` 转浮点数；浮点数转整数会向零截断。`str()` 得到文本形式。字节表示编码后的文本时，用 `decode()` 按编码解码。需要固定两位小数时，使用 `:.2f`。
```
print(int(" 12 "), int(-3.9), int(b"15"))
print(float("2.50"), float(b"1e2"))
print(repr(str(2.50)), f"{2.50:.2f}")
raw = "你好".encode("utf-8")
print(raw.decode("utf-8"))
print(str([1, 2]), "-".join(["A", "B"]))
```
运行输出
```
12 -3 15
2.5 100.0
'2.5' 2.50
你好
[1, 2] A-B
```
## 9．变量和赋值
`=` 把名字绑定到右边的值。名字区分大小写。多个名字可以依次接住多个值，普通变量名可以用小写加下划线。
```
score = 5
Score = 8
print(score, Score)
a = b = 0
print(a, b)
before, after = 5, 8
print(after - before)
```
运行输出
```
5 8
0 0
3
```
{% endraw %}
