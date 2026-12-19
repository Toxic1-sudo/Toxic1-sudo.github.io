---
title: "PHP 面向对象基础：类与对象、实例化、三大访问修饰符、继承与 private 属性坑（10 图）"
date: 2026-12-18 18:00:00 +0800
categories: [学习资料]
tags: [PHP, 面向对象, OOP, 继承, 访问修饰符, private, 反序列化, 学习资料]
---

{% raw %}
PHP 面向对象（OOP）的零基础章节，用 10 张实操截图把类、对象、修饰符和继承讲到底，是读反序列化 POP 链之前必须补的一课。开篇对比面向对象和面向过程两种编程思想，讲清对象「行为 / 形态 / 表示」三个特征和类的定义——类是抽象特点，对象是类的实例，内部由成员变量（属性）和成员函数（方法）构成。随后用一整段可运行代码带读者逐行拆解类的定义、实例化和赋值，按「类定义部分 / 实例化操作部分 / 运行流程与输出 / 补充知识点」四块拆开，连代码执行顺序和控制台最终输出都单独讲。最大的篇幅留给三大访问修饰符：public 全开放、protected 本类 + 子类、private 仅本类内部，用一个父类 hero 和子类 hero2 extends hero 的报错现场，解释「父类 private 属性对子类完全隔离、子类用 $this 直接访问会报错」这个高频坑，并给出两种修复方案（把 $sex 改成 protected，或父类提供 public 的 getSex() 方法间接读取）。文末点出修饰符在序列化串里的写法（protected / private 要带空字节前缀）与后面反序列化专题的衔接。无冗余，代码 + 报错截图 + 逐段解释，适合 PHP 语法入门和准备啃反序列化的人。

## 程序开发：面向对象 vs 面向过程
### 面向对象
面向对象是一种以"对象"为中心的编程思想，把要解决的问题分解
成各个“对象”
对象是一个由信息及对信息进行处理的描述所组成的整体，是对现
实世界的抽象。
对象的三个特征：对象的行为，对象的形态，对象的表示
### 面向过程
面向过程是一种以“整体事件"为中心的编程思想，编程的时候把解决问题的步骤分析出来，然后用函数把这些步骤实现，在一步一步的具体步骤中再按顺序调用函数。
## 类的定义
类是定义了一件事物的抽象特点，它将数据的形式以及这些数据上的操作封装在一起。
对象是具有类类型的变量，是对类的实例。
内部构成：成员变量（属性）+ 成员函数（方法）
成员变量（属性）：定义在类内部的变量。该变量的值对外是不可见的，但是可以通过成员函数访问，在类被实例化为对象后，该变量即可成为对象的属性。
成员函数（方法）：定义在类的内部，可用于访问对象的数据。
继承:继承性是子类自动共享父类数据结构和方法的机制，是类之间
的一种关系。
在定义和实现一个类的时候，可以在一个已经存在的类的基础之上来进行，把一个已经存在的类所定义的内容作为自己的内容，并加入若干新的内容。
父类:一个类被其它类继承，可将该类成为父类，或基类，超类。
子类:一个类继承其他类称为子类，也可称为派生类。
## 类的结构
类：定义类名、定义成员变量（属性）、定义成员函数（方法）
![image-20260717102355-kdcawzr](https://toxic1-sudo.github.io/assets/posts/php-oop-basics-inheritance-visibility/image-20260717102355-kdcawzr.png)
## 类的内容
创建一个类
![image-20260717102534-ulgc13x](https://toxic1-sudo.github.io/assets/posts/php-oop-basics-inheritance-visibility/image-20260717102534-ulgc13x.png)
## 实例化和赋值
![image-20260717102949-td4upzv](https://toxic1-sudo.github.io/assets/posts/php-oop-basics-inheritance-visibility/image-20260717102949-td4upzv.png)
### 完整代码先整理
运行
```
<?php
// 第2行：定义一个类 hero（英雄类）
class hero{
    // 第3行：定义公有成员属性 $name，默认值 benben
    var $name = 'benben';
    // 第4行：定义公有成员属性 $sex，无默认值
    var $sex;
    // 第5行：定义类的方法 jineng（技能函数），接收参数 $var1
    function jineng($var1) {
        // 第6行：输出当前对象的 name 属性
        echo $this->name;
        // 第7行：拼接字符串，输出技能描述和传入的参数
        echo '释放了技能：' . $var1;
    }
}

// 第11行：实例化 hero 类，创建对象 $cyj
$cyj = new hero();
// 第12行：修改对象 $cyj 的 name 属性值为 程咬金
$cyj->name = '程咬金';
// 第13行：给对象 $cyj 的 sex 属性赋值 男
$cyj->sex = '男';
// 第14行：调用对象的 jineng 方法，传入实参 "跳跳台哦"
$cyj->jineng(var1:'跳跳台哦');
?>
```
### 逐块、逐行拆解解释
#### 一、类定义部分（第 2~9 行）
运行
```
class hero{
    var $name = 'benben';
    var $sex;
    function jineng($var1) {
        echo $this->name;
        echo '释放了技能：' . $var1;
    }
}
```
- `class hero``class` 是 PHP 关键字，作用：声明一个类；`hero` 是类名（自定义，代表 “英雄” 模板）。类相当于模板 / 图纸，用来批量生成拥有相同属性、功能的对象。
  - `class` 是 PHP 关键字，作用：声明一个类；`hero` 是类名（自定义，代表 “英雄” 模板）。
  - 类相当于模板 / 图纸，用来批量生成拥有相同属性、功能的对象。
- `var $name = 'benben';``var`：老式写法，等价于 `public`，代表公有属性，外部可以直接读写；`$name`：对象的属性（特征），代表英雄名字；`= 'benben'`：给这个属性设置默认初始值，刚创建对象时名字默认是 benben。
  - `var`：老式写法，等价于 `public`，代表公有属性，外部可以直接读写；
  - `$name`：对象的属性（特征），代表英雄名字；
  - `= 'benben'`：给这个属性设置默认初始值，刚创建对象时名字默认是 benben。
- `var $sex;`定义第二个公有属性 `$sex`（英雄性别）；没有赋值，默认值为 `null`，创建对象后必须手动赋值才能使用。
  - 定义第二个公有属性 `$sex`（英雄性别）；
  - 没有赋值，默认值为 `null`，创建对象后必须手动赋值才能使用。
- `function jineng($var1)`在类内部的函数叫做方法，代表这个类的行为 / 功能；`jineng` 方法名（技能），括号内 `$var1` 是形参，调用方法时必须传入一个数据，方法内部用 `$var1` 接收。
  - 在类内部的函数叫做方法，代表这个类的行为 / 功能；
  - `jineng` 方法名（技能），括号内 `$var1` 是形参，调用方法时必须传入一个数据，方法内部用 `$var1` 接收。
- `echo $this->name;``$this` 是类内部专用关键字：代表当前正在操作的对象本身；`->` 是对象访问符号，用来读取 / 修改对象的属性、调用对象的方法；`$this->name` = 读取当前这个英雄对象的 `name` 名字属性，`echo` 直接打印输出。
  - `$this` 是类内部专用关键字：代表当前正在操作的对象本身；
  - `->` 是对象访问符号，用来读取 / 修改对象的属性、调用对象的方法；
  - `$this->name` = 读取当前这个英雄对象的 `name` 名字属性，`echo` 直接打印输出。
- `echo '释放了技能：' . $var1;``.` 是 PHP字符串拼接运算符，把固定文字和传入的参数拼在一起输出；`$var1` 就是调用方法时传进来的技能名字。
  - `.` 是 PHP字符串拼接运算符，把固定文字和传入的参数拼在一起输出；
  - `$var1` 就是调用方法时传进来的技能名字。
#### 二、实例化 & 操作对象部分（第 11~14 行）
php
运行
```
$cyj = new hero();
$cyj->name = '程咬金';
$cyj->sex = '男';
$cyj->jineng(var1:'跳跳台哦');
```
- `$cyj = new hero();``new` 关键字：根据上面的 `hero` 类模板，创建一个实例对象；`$cyj` 是变量，用来存放刚创建出来的英雄对象；执行这一行后，`$cyj` 自带默认属性：`$name="benben"`、`$sex=null`。
  - `new` 关键字：根据上面的 `hero` 类模板，创建一个实例对象；
  - `$cyj` 是变量，用来存放刚创建出来的英雄对象；
  - 执行这一行后，`$cyj` 自带默认属性：`$name="benben"`、`$sex=null`。
- `$cyj->name = '程咬金';``$cyj->name`：访问对象`$cyj`的`name`属性；`=` 赋值：覆盖掉原来默认的`benben`，现在这个英雄名字变成`程咬金`。
  - `$cyj->name`：访问对象`$cyj`的`name`属性；
  - `=` 赋值：覆盖掉原来默认的`benben`，现在这个英雄名字变成`程咬金`。
- `$cyj->sex = '男';`给原本为空的`$sex`属性赋值，补充英雄性别。
  - 给原本为空的`$sex`属性赋值，补充英雄性别。
- `$cyj->jineng(var1:'跳跳台哦');``$cyj->jineng()`：调用`$cyj`对象里的`jineng`技能方法；`var1:'跳跳台哦'`：命名传参，直接指定给形参`$var1`传入字符串`跳跳台哦`；执行方法内部两行 echo，拼接输出内容。
  - `$cyj->jineng()`：调用`$cyj`对象里的`jineng`技能方法；
  - `var1:'跳跳台哦'`：命名传参，直接指定给形参`$var1`传入字符串`跳跳台哦`；
  - 执行方法内部两行 echo，拼接输出内容。
### 三、运行流程 & 控制台输出解释
#### 代码执行顺序
- 读取 `class hero`，加载类模板到内存；
- `new hero()` 创建空白英雄对象，默认 name=benben；
- 修改对象 name 为程咬金、sex 赋值男；
- 调用 jineng 方法，传入参数 “跳跳台哦”；
- 进入 jineng 方法：
第一步：`echo $this->name` → 输出 `程咬金`第二步：拼接字符串输出 → `释放了技能：跳跳台哦`
#### 最终完整输出
```plaintext
程咬金释放了技能：跳跳台哦
```
和你截图下方控制台打印内容完全对应。
### 四、补充关键知识点
- `$this` 只能写在类内部的方法里，在类外面不能使用；
- `->` 专门用于访问对象属性 / 方法，和数组`[]`区分开；
- 命名传参 `jineng(var1:'xxx')` 是 PHP8 新特性，不用按顺序传参，可读性更强；
- `var` 是旧版 PHP 兼容写法，现代标准推荐使用 `public $name` 替代；
- 属性默认值只在`new`创建对象时生效，外部赋值会直接覆盖。
## 类的修饰符介绍
![image-20260717131511-8vxtaug](https://toxic1-sudo.github.io/assets/posts/php-oop-basics-inheritance-visibility/image-20260717131511-8vxtaug.png)
![image-20260717131546-kyvpxxm](https://toxic1-sudo.github.io/assets/posts/php-oop-basics-inheritance-visibility/image-20260717131546-kyvpxxm.png)
![image-20260717131647-9fceqz1](https://toxic1-sudo.github.io/assets/posts/php-oop-basics-inheritance-visibility/image-20260717131647-9fceqz1.png)
![image-20260717132356-tlflagm](https://toxic1-sudo.github.io/assets/posts/php-oop-basics-inheritance-visibility/image-20260717132356-tlflagm.png)
## 一、完整代码整理
```
<?php
highlight_file(__FILE__);
// 父类 hero
class hero{
    public    $name='chengyaojin';
    private   $sex='man';
    protected $shengao='165';
    function jineng($var1) {
        echo $this->name;
        echo $var1;
    }
}
// 子类 hero2 继承 hero
class hero2 extends hero{
    function test(){
        echo $this->name."
";
        echo $this->sex."
";
        echo $this->shengao."
";
    }
}

$cyj= new hero();
$cyj2=new hero2();
echo $cyj2->name."
";
echo $cyj2->test();
?>
```
## 二、三大访问修饰符核心规则（报错根源）
表格
| 修饰符 | 访问范围 | 子类能否继承访问 |
| --- | --- | --- |
| `public`公有 | 类内、子类、外部实例都能直接读写 | ✅ 子类可直接`$this->name` |
| `protected`保护 | 仅当前类、子类内部访问；外部实例不可访问 | ✅ 子类可直接`$this->shengao` |
| `private`私有 | 仅当前父类内部能访问，子类、外部完全不可见 | ❌ 子类无法读取`$this->sex` |
## 三、逐段代码拆解
### 1. `highlight_file(__FILE__);`
- `__FILE__`：PHP 魔术常量，代表当前 php 文件完整路径
- `highlight_file()`：高亮打印当前文件全部源码，页面顶部会输出带颜色的代码文本。
### 2. 父类 `hero`
php
运行
```
class hero{
    public    $name='chengyaojin';   // 公有
    private   $sex='man';            // 私有
    protected $shengao='165';        // 保护
    function jineng($var1) {
        echo $this->name;
        echo $var1;
    }
}
```
- `public $name`：所有人都能访问，子类、外部实例随便读；
- `private $sex`：锁死在`hero`类内部，哪怕子类继承了`hero`，也看不见这个属性；
- `protected $shengao`：只有`hero`和它的子类能内部读取，页面外部实例访问会报错；
- `jineng()`：普通公有方法，内部可以正常读取本类所有属性（包括 private）。
### 3. 子类 `hero2 extends hero`
`extends hero` 代表 `hero2` 继承父类`hero`，自动拥有父类全部`public/protected`属性与方法，唯独 private 属性无法继承访问。
php
运行
```
class hero2 extends hero{
    function test(){
        echo $this->name."
";    // public 正常输出 chengyaojin
        echo $this->sex."
";     // ❌ 报错：父类private，子类无权访问
        echo $this->shengao."
"; // protected 正常输出 165
    }
}
```
报错语句就是第二行 `$this->sex`，子类内部试图读取父类私有属性，PHP 直接抛出通知：`通知: 未定义财产: hero2::$sex`
### 4. 实例化与调用
php
运行
```
$cyj= new hero();
$cyj2=new hero2();
echo $cyj2->name."
"; // public属性，外部实例直接访问，输出chengyaojin
echo $cyj2->test();        // 执行test()方法，走到$this->sex时报错终止该行
```
## 四、页面输出与报错完整解释
- 第一行输出：`程耀金`（`echo $cyj2->name` 正常执行）
- 执行 `$cyj2->test()` 进入子类 test 方法：先打印 `chengyaojin `（`$this->name` 正常）读取 `$this->sex` 时触发报错：`未定义财产: hero2::$sex`后面 `$this->shengao` 代码不会执行（报错中断）
  - 先打印 `chengyaojin `（`$this->name` 正常）
  - 读取 `$this->sex` 时触发报错：`未定义财产: hero2::$sex`
  - 后面 `$this->shengao` 代码不会执行（报错中断）
## 五、两种修复方案
### 方案 1：把父类`$sex`改为 protected（推荐，子类可访问）
```
protected $sex='man';
```
修改后 test 方法三行全部正常输出：
```
chengyaojin
man
165
```
### 方案 2：父类提供 public 方法读取私有 sex（封装思想，推荐企业规范）
父 hero 中新增读取私有属性的接口：
```
public function getSex(){
    return $this->sex;
}
```
子类 test 里替换写法：
```
echo $this->getSex()."
";
```
原理：父类 public 方法属于父类内部环境，可以读取自身 private 属性，子类调用该方法间接获取值。
## 六、核心总结
报错本质：父类private私有属性对子类完全隔离，子类无法通过$this直接访问；
- `public`：全开放
- `protected`：本类 + 子类开放
- `private`：仅本类内部开放，子类、外部一律不可访问
![image-20260717132419-gs8kyv9](https://toxic1-sudo.github.io/assets/posts/php-oop-basics-inheritance-visibility/image-20260717132419-gs8kyv9.png)
补充：修饰符在序列化串里的写法（protected 与 private 要带空字节前缀、`s:n` 里的长度公式、PHP 7.2 前后的行为差异），另见 02 漏洞专题/序列化/自定义类的反序列化 的「属性修饰符决定键名字节」一节。
## 类的成员方法
![image-20260717133302-js2261p](https://toxic1-sudo.github.io/assets/posts/php-oop-basics-inheritance-visibility/image-20260717133302-js2261p.png)
![image-20260717134029-gfqw8rz](https://toxic1-sudo.github.io/assets/posts/php-oop-basics-inheritance-visibility/image-20260717134029-gfqw8rz.png)
2.
3.
4.POP 链的构造思路知识
5.反序列化逃逸
6.session 反序列化漏洞
7.phar 反序列化
{% endraw %}
