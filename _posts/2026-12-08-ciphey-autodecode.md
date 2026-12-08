---
title: "Ciphey 自动解码速查：不用猜编码，一串乱码丢进去自动试出明文"
date: 2026-12-08 14:06:00 +0800
categories: [MISC]
tags: [Ciphey, 自动解码, 工具速查, 知识点]
---

Base64、hex、ROT13、凯撒、摩斯一层层自动试，不用告诉它用了什么编码。重点是把 Python 老版和 Rust 新版的参数分清楚，照抄网上的命令经常报错就是因为版本不对。
把一串看不懂的乱码丢给它，Ciphey 自己一层层试 Base64、hex、ROT13、凯撒、摩斯等几十种算法，最后把明文交出来。不用告诉它用了什么编码，也不用给密钥。
## 先分清版本（最重要）
Ciphey 现在有两条完全不同的产品线，参数不通用，照抄网上的命令会报错：
| 版本 | 怎么来的 | 特征 |
| --- | --- | --- |
| Python 版 5.14 | Kali 仓库 `python3-ciphey`、pip 装 | 老版，参数少，没有正则限定 |
| Rust 新版 | GitHub Releases 下的 exe、`remnux/ciphey` 镜像 | 重写过，多了 `-r` 正则和 `-c 秒数` |
装完先跑一句确认：
```
ciphey --help
```
判断方法：
- 输出里有 `-g, --greppable`，没有 `-r, --regex` → Python 版（Kali apt 装的就是这个）
- 输出里有 `-r, --regex` → Rust 新版
## 安装
Kali 上别用 pip。老的 Python 版官方只支持 3.7/3.8 的 64 位，现在系统是 3.13/3.14，pip 装上去也起不来。
| 方式 | 做法 | 装出来是 |
| --- | --- | --- |
| Kali apt（推荐） | `sudo apt install python3-ciphey` | Python 5.14 |
| Docker | `docker run -it --rm remnux/ciphey -t "密文"` | Rust 新版 |
| Windows 二进制 | GitHub Releases 下 x86_64 包，解压得 `ciphey.exe` | Rust 新版 |
| pip（只在 Kali 里可行） | `python3 -m pip install ciphey --upgrade` | Python 5.14 |
Kali apt 装完验证命令本体在不在（依赖里那个单独的 `ciphey` 包才提供 `/usr/bin/ciphey`）：
```
which ciphey && ciphey --help
```
## A. Kali apt 版（Python 5.14）
### 参数
| 参数 | 作用 |
| --- | --- |
| `-t "密文"` | 直接给密文 |
| `-f 文件` | 从文件读 |
| `-g` | 只输出答案，方便接管道和 grep |
| `-q` | 减少输出噪音 |
| `-v` | 详细输出 |
| `-c 路径` | 配置文件路径，不是秒数 |
| `-C checker` | 指定语言检测器 |
| `-w 字典` | 额外用字典命中 |
| `-b` | 强制二进制模式 |
| `-A` | 打印配置文件应该放在哪 |
### CTF 里怎么用
这版没有 -r，想限定结果格式只能靠 `-g` 出干净输出再 grep：
```
ciphey -g -t "9V8ZvR0Xwgmen52bo9Vdwk3xr5WyoR3X5B0U7ZEVdN1R"
```
```
ciphey -g -t "你的密文" | grep -oE 'flag\{[^}]*\}'
```
```
ciphey -g -t "你的密文" | grep -oE 'NSSCTF\{[^}]*\}'
```
管道输入：
```
echo '你的密文' | ciphey -g
```
必须加超时，原因见下面第一个坑：
```
timeout 30 ciphey -g -t "你的密文"
```
## B. Rust 新版
### 参数
| 参数 | 作用 |
| --- | --- |
| `-t "密文"` | 直接给密文 |
| `-f 文件` | 从文件读 |
| `-q` | 安静模式，只给结论 |
| `-g` | 只输出结果 |
| `-d` | 不问 Y/N，直接接受第一个结果（写脚本用） |
| `-c 15` | 最多搜索 15 秒（默认 5 秒） |
| `-r 'flag\{'` | 只接受匹配这个正则的明文 |
| `--wordlist 字典` | 额外用字典命中 |
### CTF 里怎么用
这版直接用 `-r` 锁死结果格式，比 grep 更彻底（不匹配就继续往下找）：
```
ciphey -r 'flag\{' -t "你的密文"
```
```
ciphey -r 'NSSCTF\{' -t "你的密文"
```
```
ciphey -r '[A-Za-z0-9_]+\{[^}]{4,}\}' -t "你的密文"
```
多层嵌套容易超时，加时间：
```
ciphey -r 'flag\{' -c 30 -t "你的密文"
```
## 两版参数对照
| 功能 | Kali apt（Python 5.14） | Rust 新版 |
| --- | --- | --- |
| 给密文 | `-t` | `-t` |
| 从文件读 | `-f` | `-f` |
| 只输出答案 | `-g` | `-g` |
| 减少噪音 | `-q` | `-q` |
| 限定搜索时间 | 无，用 `timeout 30` 命令 | `-c 30` |
| 正则限定结果 | 无，用 `grep -oE` | `-r 'flag\{'` |
| 自动接受结果 | 无 | `-d` |
| `-c` 的含义 | 配置文件路径 | 搜索秒数 |
## 和 CyberChef 的分工
|  | CyberChef | Ciphey |
| --- | --- | --- |
| 谁决定算法 | 自己拖、自己试 | 工具自己搜索算法链 |
| 多层嵌套 | 手动一层层加 | 自动串（ROT13 → hex → Base64） |
| 判断「是不是人话」 | 靠眼睛 | 内置模型自动评分 |
| 适合 | 已知大概是什么编码 | 完全不知道是什么 |
## 三个坑
1. 会卡在哈希上。 碰到 `e10adc3949ba59abbe56e057f20f883e` 这种像 MD5 的串，它当成哈希去爆破，CPU 直接 100%，几分钟不出来。一律加 `timeout 30`。
2. 短字符串容易误判。 判断依据是「像不像自然语言」，四五个字符的密文经常给个错误答案，别盲信第一个结果。
3. 它不做自定义变换。 搜索空间是「标准编码 + 古典密码」的组合，出题人自己加的操作（比如字符串整体逆序再 Base64）它试不出来，还得手动。
另外 Kali 装完会提示 `libpython3.13-*` 不再需要，别顺手 apt autoremove，容易连带删掉别的工具依赖，忽略即可。
