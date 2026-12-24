---
title: "Python 定义函数零基础教程：def、形参、return、pass 与多返回值"
date: 2026-12-24 16:21:00 +0800
categories: [Web]
tags: [Python, def, 函数, return, pass, 零基础, 学习资料]
---

{% raw %}
从上一节调用内置 `abs(-20)` 过渡到自己写 `my_abs(x)`，按六个小节把 Python 函数拆开讲。先用 `def my_abs(x):` 逐行对照 `def`、函数名、形参、行末冒号和三层缩进，再跟踪 `my_abs(-99)` 的实参传递和 `return -x` 结束调用的完整过程；接着区分 `print()` 只在屏幕显示与 `return` 把值交回调用处，说明 `return` 之后函数立即结束，所以可以省掉 `else` 把最后一行与 `if` 对齐。还比较了在交互环境输入、从文件 import 时顶层代码会不会执行，用 `pass` 占位空函数体，以及用 `isinstance(x, (int, float))` 加参数类型检查后主动 `raise TypeError`。最后用 `return total, difference` 演示返回元组和按位置解包，并给出一元二次方程 `quadratic(a, b, c)` 的完整解析步骤与思考题。

上一节你调用了 Python 自带的 `abs(-20)`。这一节，你来写一个自己的 `my_abs(-20)`。写完之后，它也可以接收一个数字、算出结果，再把结果交给调用它的代码。(liaoxuefeng.com)
## 1. 逐行看懂 `my_abs`
绝对值的规则很简单：一个数如果大于或等于零，就保留原值。如果小于零，就把它取反。把这条规则写进函数里。(liaoxuefeng.com)
```
def my_abs(x):
    if x >= 0:
        return x
    else:
        return -x

result = my_abs(-99)
print(result)
```
先看第一行 `def my_abs(x):`。(docs.python.org)
| 写法 | 含义 |
| --- | --- |
| `def` | 开始定义一个函数 |
| `my_abs` | 函数名，之后用这个名字调用 |
| `x` | 形参，用来接收调用时传进来的值 |
| 行末的`:` | 后面开始写函数体，函数体要缩进 |
注意代码里的三层位置。`def` 和外面的 `result = my_abs(-99)` 都顶格写。`if` 和 `else` 在函数内部，所以缩进一层。两个 `return` 分别在各自的分支内部，所以再缩进一层。看缩进就能判断一行代码属于哪个块。 (liaoxuefeng.com)
现在像 Python 一样执行这段代码。(docs.python.org)
- 执行 `def` 时，Python 创建函数，并把它绑定到名字 `my_abs`。函数体等到调用时才执行。
- 执行 `result = my_abs(-99)` 时，先算等号右边。实参 `-99` 传给形参 `x`，这次调用里 `x` 就是 `-99`。
- 判断 `x >= 0`，也就是判断 `-99 >= 0`，结果为 `False`，所以进入 `else`。
- 执行 `return -x`。这里的 `-x` 是对 `x` 取反，算出来是 `-(-99)`，也就是 `99`。
- 这次调用结束，`my_abs(-99)` 得到 `99`，于是 `result` 接住这个值。最后 `print(result)` 显示 `99`。
再拿 `my_abs(7)` 和 `my_abs(0)` 走一遍。两次都会进入 `if`，分别返回 `7` 和 `0`。同一个函数，每次调用的 x 由这次传入的值决定。 (liaoxuefeng.com)
## 2. `return` 既交回结果，也结束这次调用
知道 `return` 会结束函数之后，可以把 `else` 省掉。这里把最后一行缩进到和 `if` 对齐，它仍然在函数体内。(docs.python.org)
```
def my_abs(x):
    if x >= 0:
        return x
    return -x
```
如果传入 `7`，执行到 `return x` 就已经离开函数，走不到最后一行。如果传入 `-7`，`if` 条件不成立，才会继续执行 `return -x`。一个函数可以写多条 return，这次调用执行到其中一条就结束。 (liaoxuefeng.com)
### `print()` 和 `return` 有什么区别？
先预测下面会出现几行、分别是什么。(docs.python.org)
```
def double(x):
    print(x * 2)

result = double(5)
print(result)
```
实际会显示两行。(docs.python.org)
```
10
None
```
第一行 `10` 是函数内部的 `print(x * 2)` 显示的。函数体执行完时没有遇到 `return`，所以这次调用返回 `None`。外面的 `result` 接到 `None`，第二个 `print` 就把它显示了出来。如果你想让调用者拿到 `10`，把函数体改成 `return x * 2`，这时 `result + 1` 就可以继续算出 `11`。(docs.python.org)
还有一种容易漏掉的情况：函数里写了 `return`，但只在某个分支里写了。(docs.python.org)
```
def my_abs(x):
    if x >= 0:
        return x

print(my_abs(4))    # 4
print(my_abs(-4))   # None
```
当 `x` 是 `-4` 时，条件不成立，函数直接走到末尾，默认返回 `None`。所以写完有条件判断的函数，要沿着每一条可能走到的路径检查返回值。单独写 `return` 则会立刻结束函数，返回值同样是 `None`。(liaoxuefeng.com)
## 3. 在交互环境输入，或者从文件导入
在截图的 Python 交互环境里，看到 `>>>` 时输入 `def` 那一行，接下来的续行提示表示 Python 还在等函数体。保留代码的缩进，最后输入一个空行，等回到 `>>>` 后再调用 `my_abs(-9)`。在 `.py` 文件里直接写代码即可，函数体后面回到顶格就表示这个代码块结束。(liaoxuefeng.com)
如果函数已经保存在 `abstest.py`，从该文件所在目录启动 Python，然后就能用 `from abstest import my_abs` 导入它。`abstest` 是模块名，省去 `.py`。`my_abs` 是文件里定义的函数名。(liaoxuefeng.com)
```
from abstest import my_abs

print(my_abs(-9))  # 9
```
第一次导入模块时，Python 会执行模块顶层的语句。如果 `abstest.py` 里还留着顶格写的 `print(my_abs(-99))`，导入时就会先看到 `99`。只在文件里放函数定义，导入时就只是把函数准备好，等你调用。(docs.python.org)
## 4. `pass` 占一个位置，参数检查决定接受什么
函数体需要至少一条语句。还没写好具体逻辑时，可以先用 `pass` 占位。`pass` 执行时什么都不做，所以调用下面的 `todo()` 会走到函数末尾，返回 `None`。如果在 `pass` 后面还有代码，Python 会继续往下执行。(liaoxuefeng.com)
```
def todo():
    pass
```
回到 `my_abs`。调用 `my_abs(1, 2)` 时，Python 发现函数只接收一个参数，会在进入函数体之前报 `TypeError`。调用 `my_abs("7")` 时，数量对了，字符串会传给 `x`，接着在 `x >= 0` 这一行报错，因为这里需要比较字符串和整数。看报错指向调用处还是函数体，就能知道程序执行到了哪里。 (liaoxuefeng.com)
如果你希望函数一收到不适用的值就给出明确提示，可以在计算前加一个检查。(liaoxuefeng.com)
```
def my_abs(x):
    if not isinstance(x, (int, float)):
        raise TypeError("x 必须是整数或浮点数")

    if x >= 0:
        return x
    return -x
```
`isinstance(x, (int, float))` 问的是「`x` 是否属于这些类型之一？」传入 `-3.5`，检查通过，继续计算并返回 `3.5`。传入 `"7"`，`isinstance` 得到 `False`，加上 `not` 后进入 `if`，`raise` 抛出你写的错误消息。(liaoxuefeng.com)
## 5. 一个函数怎么交回两个结果？
课文用移动后的横纵坐标做示例。先用一个不用三角函数的例子看清楚返回值。`sum_and_difference(8, 3)` 同时计算和与差。(liaoxuefeng.com)
```
def sum_and_difference(a, b):
    total = a + b
    difference = a - b
    return total, difference

result = sum_and_difference(8, 3)
print(result)       # (11, 5)

total, difference = result
print(total)        # 11
print(difference)   # 5
```
`return total, difference` 把两个结果放进一个元组 `(11, 5)`，然后返回这个元组。`total, difference = result` 再按位置把元组拆开，这叫解包。你也可以直接写 `total, difference = sum_and_difference(8, 3)`，右边仍然只调用一次。(liaoxuefeng.com)
## 6. 课后题｜把一元二次方程写成函数
课文要求写 `quadratic(a, b, c)`，接收方程  的三个系数，返回两个根。先拿  手算一遍，再写代码会容易很多。(liaoxuefeng.com)
- 算判别式 `b * b - 4 * a * c`，得到 `9 - 8 = 1`。
- 算判别式的平方根，得到 `1`。
- 两个分子分别是 `-3 + 1` 和 `-3 - 1`，都除以 `2 * 2`，得到 `-0.5` 和 `-1.0`。
- 用 `return x1, x2` 把两个根交回去。
{% endraw %}
