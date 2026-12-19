---
title: "Python 模式匹配 match/case 零基础教程：从 if 过渡 / 通配符 / 守卫 / 复杂匹配"
date: 2026-12-17 19:18:00 +0800
categories: [学习资料]
tags: [Python, 模式匹配, match, case, 零基础, 学习资料, Python3.10]
---

{% raw %}
Python 3.10 才支持的 match/case 语法零基础章节，接着条件判断那一章往下讲，先把分支怎么选说透，再看复杂匹配。核心规则先记牢：拿一个值依次尝试各个 case，执行第一个匹配成功且附加条件成立的分支，然后离开整组 match。第一节用读者已经熟悉的 if/elif/else 做对照——同一段按成绩等级 A/B/C 输出评价的逻辑，先写 if 版再改写成 match 版，两段代码和输出贴在一起，让「elif 就是 case、else 就是 case _」的对应关系一眼对上。后面依次覆盖通配符 case _ 兜底、用 | 把多个值写进一个 case（如 case 'A' | 'B'）、加上 if 守卫做附加条件、以及复杂匹配，每节都是「能直接放进 Python 跑的代码 + 实际输出 + 逐行解释」。全章最大的篇幅花在纠正新手最常犯的错：以为 'B' 同时符合 case 'A' | 'B' 和 case 'B' 就会两个分支都执行，文中用一道留题点破——同一个 match 里命中第一个分支后就跳过后面所有 case，所以只输出「通过 / 结束」两行、不会出现「等级是B」。结尾提醒不必为了练 match 把每个 if 都改写一遍。无配图，纯代码 + 输出对照，适合补完条件判断后接着学分支语法。

这一章是 模式匹配，也就是 match / case。我们接着上一章的条件判断来学，先弄懂怎么选择分支，再看截图下方的“复杂匹配”。
先记一句核心规则：
拿一个值，依次尝试各个 case，执行第一个匹配成功且附加条件成立的分支，然后离开这组 match。 这套语法从 Python 3.10 开始支持。(docs.python.org)
① 先用你熟悉的 if 理解它
假设成绩等级是 `'B'`，我们要根据等级输出评价：
```
score = 'B'

if score == 'A':
    print('优秀')
elif score == 'B':
    print('良好')
elif score == 'C':
    print('及格')
else:
    print('未知等级')

print('判断结束')
```
对应的输出是：
```
良好
判断结束
```
同样的逻辑可以写成：
```
score = 'B'

match score:
    case 'A':
        print('优秀')
    case 'B':
        print('良好')
    case 'C':
        print('及格')
    case _:
        print('未知等级')

print('判断结束')
```
它会依次尝试 `'A'`、`'B'`、`'C'` 这些值，命中 `'B'` 后执行对应分支。末尾的 `_` 可以匹配任意值，用来处理前面没有覆盖到的情况。(docs.python.org)
你可以把这几行读成：
```
match score:       # 看看 score 能匹配哪种情况
    case 'A':      # 如果是字符串 'A'
        print('优秀')
```
② 先看懂缩进，别急着背语法
这段代码有三层：
```
match score:
    case 'A':
        print('优秀')
```
| 位置 | 作用 |
| --- | --- |
| `match score:` | 指定要匹配的值 |
| 缩进一层的`case 'A':` | 定义一种匹配情况 |
| 再缩进一层的`print()` | 匹配成功后执行的代码 |
`match` 和每个 `case` 后面都需要冒号，分支代码还要再缩进一层。(docs.python.org)
联系你上一章练习过的重点：
```
score = 'B'

match score:
    case 'A':
        print('优秀')
    case 'B':
        print('良好')

print('结束')
```
这里会输出：
```
良好
结束
```
最后的 `print('结束')` 已经回到最外层，它在这组匹配之后执行。
③ case _ 是兜底分支
下划线 `_` 在这里表示：
无论是什么值，都可以匹配。
因此，把不带附加条件的 `case _` 放在最后，处理剩下的所有情况。(docs.python.org)
```
score = 'D'

match score:
    case 'A':
        print('优秀')
    case 'B':
        print('良好')
    case 'C':
        print('及格')
    case _:
        print('未知等级')
```
对应输出：
```
未知等级
```
注意，下面两个写法不同：
```
case _:      # 通配符，匹配任意值
```
```
case '_':    # 只匹配字符串 '_'
```
有引号的 `'_'` 是字符串，没有引号的 `_` 才是这里的通配符。(docs.python.org)
`case _` 也可以省略。如果没有任何分支匹配，程序就跳过整组 `match`，继续往后执行。(docs.python.org)
```
score = 'D'

match score:
    case 'A':
        print('优秀')
    case 'B':
        print('良好')

print('结束')
```
这段只输出：
```
结束
```
④ 多个值执行同一段代码，用 |
假设等级为 `'A'` 或 `'B'` 都可以通过：
```
score = 'B'

match score:
    case 'A' | 'B':
        print('通过')
    case 'C':
        print('需要补考')
    case _:
        print('未知等级')
```
这里：
```
case 'A' | 'B':
```
表示匹配 `'A'` 或者 `'B'`，对应输出为“通过”。这种模式里的多个候选用 `|` 连接。(docs.python.org)
不要写成：
```
case 'A' or 'B':
```
这里应该使用的是竖线 `|`。
⑤ 截图下方的 case x if x < 10 怎么理解？
这是本章最需要慢慢拆的地方。
```
age = 15

match age:
    case x if x < 10:
        print('不满10岁')
    case 10:
        print('刚好10岁')
    case x if x < 18:
        print('未满18岁')
    case _:
        print('18岁及以上')
```
先看这一行：
```
case x if x < 10:
```
它可以拆成两步：
- `case x` 把匹配到的值绑定给名字 `x`。
- `if x < 10` 再检查附加条件，只有条件成立，才执行这个分支。
这种附加条件叫作 守卫条件。(docs.python.org)
代入 `age = 15`，执行过程如下：
| 尝试的分支 | 判断过程 | 是否执行 |
| --- | --- | --- |
| `case x if x < 10` | `x`为`15`，`15 < 10`不成立 | 否 |
| `case 10` | `15`不匹配`10` | 否 |
| `case x if x < 18` | `x`为`15`，`15 < 18`成立 | 是 |
| `case _` | 前面已经匹配成功 | 不再尝试 |
所以输出：
```
未满18岁
```
这里的 x 不是固定写法。 换成下面这样，含义一样：
```
case number if number < 10:
    print('不满10岁')
```
但同一行里要使用一致的变量名。
⑥ 特别注意：裸写变量名，会接收这个值
你可能会尝试这样写：
```
target = 'A'

match score:
    case target:
        print('匹配成功')
```
这里的 `case target` 不会检查 score 是否等于原先的 target。单独的变量名是“捕获模式”，它会接收匹配到的值，因此这个分支会匹配任意值。(docs.python.org)
对初学阶段，先把下面三种写法分清：
| 写法 | 含义 |
| --- | --- |
| `case 'A':` | 匹配字符串`'A'` |
| `case 10:` | 匹配数值`10` |
| `case x:` | 接收任意值，并绑定给`x` |
如果要判断成绩是不是字母 A，就写：
```
case 'A':
```
引号不能漏。
⑦ 为什么叫“模式匹配”？它还能看列表的结构
前面只是匹配一个具体值。`match` 还可以检查列表或元组的结构，并取出其中的元素。(docs.python.org)
联系你学过的列表：
```
student = ['小明', 18]

match student:
    case [name, age]:
        print(name)
        print(age)
    case _:
        print('数据格式不匹配')
```
对应输出：
```
小明
18
```
这一行：
```
case [name, age]:
```
表示尝试匹配一个恰好有两个元素的序列。匹配成功后：
```
第一个元素 → name
第二个元素 → age
```
因此，这里不仅检查了结构，还取出了数据。这个序列模式也能匹配两元素的元组，并非只限于列表。(docs.python.org)
如果数据是：
```
student = ['小明', 18, '一班']
```
它有三个元素，就无法匹配上面的 `[name, age]`，会走兜底分支。
⑧ 列表里也可以混合“固定值”和“变量”
看一个命令的例子：
```
command = ['move', 'left']

match command:
    case ['move', direction]:
        print('移动方向：', direction)
    case ['stop']:
        print('停止')
    case _:
        print('无法识别的命令')
```
对应输出：
```
移动方向： left
```
拆开这一行：
```
case ['move', direction]:
```
它要求：
- 序列恰好有两个元素。
- 第一个元素匹配字符串 `'move'`。
- 第二个元素绑定给变量 `direction`。
固定值用于检查内容，变量名用于接收内容。(docs.python.org)
还可以用 `*` 接收剩余元素：
```
command = ['delete', 'a.txt', 'b.txt']

match command:
    case ['delete', *files]:
        print(files)
```
对应输出：
```
['a.txt', 'b.txt']
```
这里的 `*files` 把 `'delete'` 后面的元素收集成一个列表，也可以接收零个元素。(docs.python.org)
这一部分先看懂就够了，优先掌握前面的固定值匹配、`|` 和守卫条件。
⑨ 写代码时怎么选 if 和 match？
我建议你目前这样选择：
| 你正在处理的任务 | 优先考虑 |
| --- | --- |
| 判断年龄、分数是否达到某个范围 | `if / elif / else` |
| 根据`'A'`、`'B'`、`'C'`等固定值选择操作 | `match / case` |
| 检查列表、元组的结构，并取出元素 | `match / case` |
比如只是判断是否成年，直接写这个就很清楚：
```
if age >= 18:
    print('成年')
else:
    print('未成年')
```
不用为了练习 `match`，把每个条件判断都改写一遍。
最后做一道短题。这次把具体输出内容写出来，不只数行数：
```
level = 'B'

match level:
    case 'A' | 'B':
        print('通过')
    case 'B':
        print('等级是B')
    case _:
        print('未通过')

print('结束')
```
会输出哪几行？等级是B 会不会出现？
这题输出 两行，`等级是B` 不会出现：
```
通过
结束
```
你判断三行，可能是觉得：`'B'` 既符合第一个 `case 'A' | 'B'`，又符合第二个 `case 'B'`，所以两个都执行。
同一个 match 中，命中第一个分支后，就跳过后面所有 case
{% endraw %}
