---
title: "PHP 文件包含零基础四讲：从 include 执行、file_get_contents 读源码到 php://filter 与配置判断"
date: 2026-12-25 13:49:00 +0800
categories: [Web]
tags: [PHP, 文件包含, LFI, include, php://filter, php://input, allow_url_include, 零基础, 学习资料]
---

{% raw %}
把 12-25 新增的四讲按顺序合成一篇，专门解决「看到 include 就分不清是在执行还是在读源码」。第一讲用 `sample.php` 与 `demo.php` 两个文件对照：`include $path` 会执行 PHP 标签里的 `echo "hello"` 并把 `return 42` 交给 `$result`，换成 `file_get_contents($path)` 拿到的则是包含 `<?php`、`echo` 的原始文字，据此区分本地文件包含 LFI、远程文件包含 RFI 和单纯文件读取。第二讲只用 `hello` 五个字节讲透 `php://filter/read=string.toupper/resource=` 的包装器、过滤器与资源三段结构，换成 `convert.base64-encode` 结果变成 `aGVsbG8=`，并列表对照 `file://`、`php://input`、`data://`、`zip://`、`phar://` 各自的数据来源。第三讲直接在本机 phpEnv 8.2 上跑 `php.exe -v` 与 `--ini` 找实际加载的 `php.ini`，再用 `ini_get()` 和 `stream_get_wrappers()` 核对 `allow_url_fopen`、`allow_url_include`、`open_basedir` 与 `php` 包装器注册情况，解释为什么 CLI 能跑不代表 Web 进程能跑。第四讲用一个模板路由 `$views[$page]` 练读源码，给出闭卷题与三条速查记录：输入是什么、实际打开哪个资源、打开后是读还是解析，并附上 PHP 手册、HEUCTF、php-src 的查证路径。每讲都带可复制的示例代码、输出对照表和小练习答案。

同一个 `sample.php`，用 `include` 会看到 `hello`，用 `file_get_contents()` 会拿到 PHP 源码。先用两个文件跑一遍。
## 1. 逐行看懂 `include`
把下面两个文件放在同一个目录。
sample.php
```
<?php
echo "hello", PHP_EOL;
return 42;
```
demo.php
```
<?php
$path = __DIR__ . '/sample.php';
$result = include $path;
var_dump($result);
```
| 写法 | 这次执行时的含义 |
| --- | --- |
| `__DIR__` | `demo.php` 所在的目录。 |
| `.` | 把目录和 `/sample.php` 拼成完整路径。 |
| `include $path` | 打开该文件，执行 PHP 标签里的代码。 |
| `$result` | 接住 `sample.php` 里的 `return 42`。 |
进到这两个文件所在的目录，运行 `php demo.php`：
```
hello
int(42)
```
- PHP 先算出 `$path`，例如 `D:/php-demo/sample.php`。
- 执行 `include`。`sample.php` 先 `echo`，所以第一行是 `hello`。
- `return 42` 结束这次包含。整数 `42` 交给 `demo.php`，由 `var_dump()` 打印。
## 2. 只换一行：读取文件
把 `demo.php` 的 `$result = include $path;` 换成下面这行，保留 `var_dump($result);`。
```
$result = file_get_contents($path);
```
再次运行，会看到 `string(文件字节数)`，里面包含 `<?php`、`echo` 和 `return 42;`。PHP 这次拿到的是文件里的文字。上次输出的 `hello` 则来自模板的 `echo`。
## 3. 小练习
把原来的 `include` 改回来，再把 `sample.php` 的 `return 42;` 改成 `return '42';`。先猜两行输出。
答案：第一行仍是 `hello`。第二行变成 `string(2) "42"`。引号改变了返回值的类型。
读题时先圈出打开文件的那一行。`include` 的资源在本地叫本地文件包含（LFI），资源来自远程叫远程文件包含（RFI）。若程序只用了 `file_get_contents()`，先按文件读取判断。
参考：PHP 手册 · include · HEUCTF · 文件包含

这一篇只用 `hello` 五个字节。先直接读，再用 `php://filter` 读，看看同一个文件的结果为什么会变。
## 1. 逐行看懂 `php://filter`
在练习目录新建 `sample.txt`，只写 `hello`，末尾别加换行。把下面代码存为同目录下的 `filter-demo.php`。
```
<?php
$path = __DIR__ . '/sample.txt';
$uri = 'php://filter/read=string.toupper/resource=' . $path;
echo file_get_contents($path), PHP_EOL;
echo file_get_contents($uri), PHP_EOL;
```
| 写法 | 含义 |
| --- | --- |
| `php://filter` | 选用 PHP 的过滤包装器。 |
| `read=` | 读取时应用后面的过滤器。 |
| `string.toupper` | 把样例里的英文字母转成大写。 |
| `resource=` | 最后写底层资源。本例是固定的 `sample.txt`。 |
运行 `php filter-demo.php`：
```
hello
HELLO
```
第一行直接读文件。第二行通过包装器打开同一个文件，字节先经过大写转换，再交给 `file_get_contents()`。重新打开 `sample.txt`，内容依旧是 `hello`。
## 2. 只换过滤器
把 `string.toupper` 改成 `convert.base64-encode`。第二行会变成 `aGVsbG8=`。这里做的是字节编码，之前做的是大小写转换。文件末尾如果有换行，编码结果也会变。
## 3. 看见别的包装器时查什么
| 写法 | 数据从哪来 |
| --- | --- |
| `file://` | 本地文件系统。 |
| `php://input` | Web 请求的原始请求体，例如 JSON。 |
| `data://` | 地址里自带的数据。 |
| `zip://`、`phar://` | 归档文件中的条目。 |
小练习：删掉第二个 `echo` 里的 `$uri`，换回 `$path`。两行会打印什么？答案：都是 `hello`。判断一段代码先找资源，再找经过的转换，最后看数据交给读取函数还是包含语句。
参考：PHP 手册 · php:// · PHP 手册 · 包装器

遇到「同一段代码在别人电脑能跑，我这里不行」，先对照 PHP 版本和加载的配置。这里直接用你本机 phpEnv 的 8.2 做一次。
## 1. 先看 PHP 到底加载了什么
```
& 'D:\phpEnv-all\phpEnv\php\php-8.2\php.exe' -v
& 'D:\phpEnv-all\phpEnv\php\php-8.2\php.exe' --ini
```
第一条看版本和运行方式，本机返回 `PHP 8.2.0 (cli)`。第二条看 `Loaded Configuration File`，这一项才是这次 CLI 实际加载的主配置文件。 这次实际加载的是 `D:\phpEnv-all\phpEnv\php\php-8.2\php.ini`。
## 2. 再看三个配置值
把这些语句放到 `env-demo.php`，用上面同一个 PHP 运行。
```
<?php
echo PHP_SAPI, PHP_EOL;
var_dump(ini_get('allow_url_fopen'));
var_dump(ini_get('allow_url_include'));
var_dump(ini_get('open_basedir'));
var_dump(in_array('php', stream_get_wrappers(), true));
```
```
cli
string(1) "1"
string(0) ""
string(0) ""
bool(true)
```
| 这一行 | 怎么读 |
| --- | --- |
| `allow_url_fopen` | 影响文件函数使用相关 URL 包装器。这次 CLI 为开启。 |
| `allow_url_include` | 影响包含语句使用受约束的 URL 包装器。这次 CLI 为关闭。 |
| `open_basedir` | PHP 的目录访问限制。这次 CLI 未配置。 |
| `in_array('php', stream_get_wrappers(), true)` | `true` 表示 `php` 包装器已注册。打开具体资源仍要看权限与配置。 |
## 3. 小练习
先猜：上面 `allow_url_include` 是关闭的，第 01 篇的 `include __DIR__ . '/sample.php'` 还能跑吗？
答案：能。固定样例在本地。若问题只在浏览器里出现，先核对 Web 进程的 PHP 版本、SAPI 和配置，CLI 的结果只代表本次命令行运行。
参考：PHP 手册 · 文件系统配置

这篇用一个很短的模板路由练读源码。先自己写下执行到 `require` 时的路径，再看解释。
## 1. 逐行跟一遍 `about`
```
<?php
$views = [
    'home' => __DIR__ . '/sample.php',
    'about' => __DIR__ . '/about.php',
];
$page = 'about';
if (!isset($views[$page])) {
    echo '找不到页面', PHP_EOL;
    return;
}
require $views[$page];
```
第 01 篇的 `sample.php` 可以复用。再建一个 `about.php`，写 `<?php echo 'about', PHP_EOL;`。把上面的主程序放在同一个目录运行，输出 `about`。
- `$views` 先建好两项对应关系。
- `$page` 等于 `about`，所以查的是 `$views['about']`。
- 这个键存在，`!isset($views[$page])` 为假。跳过大括号里的两行。
- `require` 打开由数组指定的 `about.php`，它的 `echo` 打印 `about`。
## 2. 一次只改一个值
| 把 `$page` 改成 | 先猜，再核对 |
| --- | --- |
| `'home'` | 选择 `sample.php`，输出 `hello`。 |
| `'missing'` | 输出「找不到页面」，提前 `return`。 |
| `''` | 同样找不到键，也不会走到 `require`。 |
闭卷题：如果 `$page` 在真实代码里来自 URL，哪一行决定它到底是「选页面」还是「选文件路径」？
答案：看 `require` 的参数。本例的最终路径来自 `$views[$page]`，而 `$views` 是服务端写死的映射。读题时记三项就够：输入是什么 → 实际打开哪个资源 → 打开后是读、输出还是解析。
## 资料
- HEUCTF · 文件包含：先看「文件读取有什么区别」「漏洞成因」「常见误区」。
- PHP 手册 · 流包装器：按包装器名字查资源和配置条件。
- php-src：遇到版本差异，按自己的版本查源码和测试。
{% endraw %}
