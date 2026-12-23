---
title: "Python dict 与 set 零基础教程：键值对增删查改、自动去重与交集并集"
date: 2026-12-20 21:43:00 +0800
categories: [Web]
tags: [Python, dict, set, 零基础, 学习资料]
---

{% raw %}
接着 PHP 关联数组对照讲 Python 的 dict（字典）和 set（集合）。dict 解决「按名字取值」，用 {'Bob': 75} 这样的键值对保存对应关系，和 PHP 的 ['Bob' => 75] 对照着看更容易上手；覆盖按 key 赋值实现新增与修改、查找不存在的键抛 KeyError、in 判断键是否存在、get() 带默认值，以及 pop() 删除并返回被删的值。set 只保存元素并自动去重，重复元素只留一份，不保证顺序也不能用下标取元素；特别区分 {} 是空字典、空集合必须写 set()，再讲 add()、remove() 与不报错的 discard()，以及 & 求交集、| 求并集。文末用一张表把 list / dict / set 的使用场景摆在一起，说明字典的键和集合的元素必须可哈希（字符串、整数可以，列表不行），最后留了一道只考字典的练习题。

这一章是 Python 的 dict（字典）和 set（集合）。先记住它们各自解决什么问题：
- dict：保存对应关系，比如“姓名 → 成绩”。
- set：保存不重复的元素，比如“有哪些人来过”。
我用你已经接触过的 PHP 数组来对照讲，再给你一道题确认理解。
### 一、`dict`：通过“名字”找到对应的值
你之前学的列表，是通过下标取值：
```
scores = [95, 75, 85]

print(scores[0])  # 95
```
但是，只看这个列表，不知道谁考了 95 分。
字典可以把姓名和成绩放在一起：
```
scores = {
    'Michael': 95,
    'Bob': 75,
    'Tracy': 85
}

print(scores['Bob'])  # 75
```
这里：
```
'Bob': 75
```
就是一组 键值对：
| 部分 | 名称 | 含义 |
| --- | --- | --- |
| `'Bob'` | 键，key | 通过它查找 |
| `75` | 值，value | 找到的结果 |
scores['Bob'] 的意思是：到 scores 字典里，取出键 'Bob' 对应的值。
它和 PHP 的关联数组很像：
```
// PHP
$scores = [
    "Michael" => 95,
    "Bob" => 75
];

echo $scores["Bob"];
```
```
# Python
scores = {
    'Michael': 95,
    'Bob': 75
}

print(scores['Bob'])
```
注意语法差异：Python 字典用 {}，键和值之间用 :。
### 二、字典的添加和修改，都是通过键赋值
```
scores = {'Bob': 75}

scores['Alice'] = 90
print(scores)
```
现在字典是：
```
{'Bob': 75, 'Alice': 90}
```
因为原来没有 `'Alice'`，所以这次是添加。
接着：
```
scores['Bob'] = 80
print(scores)
```
结果：
```
{'Bob': 80, 'Alice': 90}
```
因为原来已经有 `'Bob'`，所以这次是修改。
同一个字典中，键不能重复。给同一个键重新赋值，会替换它原来的值。
但不同的键可以对应相同的值：
```
scores = {
    'Bob': 80,
    'Alice': 80
}
```
这是合法的，两个人都可以考 80 分。
### 三、查找不存在的键，要留意报错
```
scores = {'Bob': 75}

print(scores['Jack'])
```
字典没有 `'Jack'`，会抛出：
```
KeyError: 'Jack'
```
有两种常用处理方式。
先判断键是否存在：
```
if 'Jack' in scores:
    print(scores['Jack'])
else:
    print('没有这个人')
```
这里的：
```
'Jack' in scores
```
检查的是 键里面有没有 'Jack'，不是检查成绩。
或者使用 get()：
```
print(scores.get('Bob'))        # 75
print(scores.get('Jack'))       # None
print(scores.get('Jack', -1))   # -1
```
`get('Jack', -1)` 的意思是：
找得到就返回对应的值；找不到就返回我指定的默认值 `-1`。
这里的 `None` 表示没有值，现阶段可以类比 PHP 的 `null`。
### 四、删除字典中的一项
```
scores = {'Bob': 75, 'Alice': 90}

removed = scores.pop('Bob')

print(removed)  # 75
print(scores)   # {'Alice': 90}
```
`pop('Bob')` 做了两件事：
- 删除 `'Bob'` 这一组键值对。
- 返回被删除的值 `75`。
注意：这里删除的是键 'Bob' 及其对应值，不是只把成绩清空。
### 五、`set`：只保存元素，自动去重
字典保存“键 → 值”，而集合直接保存元素：
```
numbers = {1, 2, 3}
```
集合最明显的特点是：重复元素只保留一份。
```
numbers = set([1, 1, 2, 2, 3])

print(numbers)
```
集合中只会有：
```
1、2、3
```
集合不保证显示顺序，所以不要依赖打印时的排列，也不能使用 numbers[0] 取第一个元素。
你可以把它理解成一个“登记是否存在”的名单：
```
visitors = {'Alice', 'Bob', 'Alice'}

print(len(visitors))      # 2
print('Alice' in visitors)  # True
print('Jack' in visitors)   # False
```
Alice 出现了两次，但集合只登记一次。
另外，这个地方容易混：
```
data = {}       # 空字典
items = set()   # 空集合
```
{} 是空字典，创建空集合必须用 set()。
### 六、集合的添加和删除
```
names = {'Alice', 'Bob'}

names.add('Tracy')  # 添加 Tracy
names.add('Bob')    # Bob 已存在，集合不会多出一个 Bob

names.remove('Alice')  # 删除 Alice
```
执行后，集合里剩下 Bob 和 Tracy。
`remove()` 删除不存在的元素会报 `KeyError`。如果希望不存在时也不报错，可以用：
```
names.discard('Jack')
```
### 七、集合可以找“共同的”和“全部的”
```
a = {1, 2, 3}
b = {2, 3, 4}
```
交集：两边都有的元素。
```
print(a & b)
```
得到包含 `2、3` 的集合。
并集：两边所有元素放在一起，并去重。
```
print(a | b)
```
得到包含 `1、2、3、4` 的集合。
这里的 `&` 和 `|` 用在集合上，分别表示交集、并集。
### 八、先记住这些使用区别
| 你要做什么 | 使用什么 | 示例 |
| --- | --- | --- |
| 按位置保存、读取，可以重复 | `list` | `['Bob', 'Bob', 'Alice']` |
| 按姓名查成绩 | `dict` | `{'Bob': 75, 'Alice': 90}` |
| 去重、判断是否出现过 | `set` | `{'Bob', 'Alice'}` |
字典的键和集合的元素还有一个限制：需要是可哈希的值。现阶段先记住：字符串、整数可以；列表不可以。
```
data = {'Bob': 75}  # 可以，键是字符串

# data = {[1, 2]: 75}
# 不可以，列表不能作为字典的键
```
至于截图里讲的查找速度，你先理解为：字典通过键定位数据，平均查找效率高，不需要像列表按值查找那样逐项比较。 不用现在深究内部实现。
先做一道，只考字典，暂时不混集合：
```
scores = {'Bob': 75, 'Alice': 90}

scores['Bob'] = 80
scores['Tracy'] = 85

print(scores['Bob'])
print('Alice' in scores)
print(scores.get('Jack', 0))
```
这三个 print() 分别输出什么？
{% endraw %}
