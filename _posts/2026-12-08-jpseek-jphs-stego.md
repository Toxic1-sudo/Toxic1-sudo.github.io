---
title: "jpseek（JPHide & JPSeek）隐写速查：参数、密码交互、报错对照与版本坑"
date: 2026-12-08 21:01:00 +0800
categories: [MISC]
tags: [JPHS, jphide, jpseek, JPEG隐写, 工具速查]
---

jphs 是 1998 年的 JPEG 隐写套件，jphide 往 DCT 系数塞文件、jpseek 取回。这篇把两个程序的参数、密码怎么输、怎么判断有没有取对、以及“Linux 0.3 读不懂 Windows v5 容器”“网上 -k 参数是串台了”这些实测坑一次列清。
## 一句话定位
jphs 是 Allan Latham 1998 年写的 JPEG 隐写套件，全名 JPHide and JPSeek。`jphide` 往 JPEG 的 DCT 系数里塞文件，`jpseek` 把文件取回来。塞哪个系数由 Blowfish 伪随机流决定，所以视觉和统计痕迹都比纯 LSB 干净。
CTF 里遇到它的信号：`stegdetect -t p pic.jpg` 把图标成 jphide，或者题目正文直接写了 JPHS / jphide。
## 三个程序
| 程序 | 平台 | 干什么 |
| --- | --- | --- |
| `jphide` | Win / Linux | 把文件藏进 JPEG |
| `jpseek` | Win / Linux | 从 JPEG 里取出文件 |
| `JPHSWIN.EXE` | 仅 Windows | 图形界面，Hide 和 Seek 都在里面 |
Windows 版叫 JPHS for Windows 0.5（压缩包名 jphs05），解压后这几个 exe 在同一层目录。
## 参数
两个程序都只接受位置参数，没有任何选项开关。
### jpseek
```
Usage:

jpseek input-file seek-file
```
- `input-file` 带隐写数据的 jpg
- `seek-file` 输出文件，扩展名随便写，它不关心内容格式
参数个数必须正好 2 个，多一个少一个都直接打 usage 退出。
### jphide
```
Usage:

jphide input-jpg-file output-jpg-file hide-file
```
- `input-jpg-file` 干净的载体图
- `output-jpg-file` 输出图
- `hide-file` 要被藏进去的文件，文本和压缩包都行
参数个数必须正好 3 个。
## 密码怎么给
没有密码参数，全靠运行时手敲。
| 程序 | 提示语 | 说明 |
| --- | --- | --- |
| `jpseek` | `Passphrase:` | 只问一次，输入不回显 |
| `jphide` | `Passphrase:` 再 `Re-enter  :` | 两次必须一致，不一致打 `Passphrases are different - try again` 重来 |
直接回车（空口令）会打印 `Nothing done` 退出，不写任何文件。
口令超过 120 字符会被截断，同时打一行 `Truncated to 120 characters`。
## 怎么判断取没取对
Linux 0.3 版的行为，从源码看很清楚：
| 输出 | 含义 |
| --- | --- |
| 什么都不打印，进程正常结束 | 取完了，直接去打开输出文件看 |
| `File not completely recovered` | 图里数据长度不够，输出是半截（退出码 1） |
| 有输出文件但内容是乱码 | 口令错，或者这图根本不是 jphide 藏的 |
最容易卡住的就是这条：jpseek 不告诉你口令错了。拿错口令它照样写文件，写出来的是从随机位置抽的垃圾。判断标准是打开输出看内容，不是看它有没有报错。
## 几个实测会踩的坑
### 1. -p / -k 这些参数不存在
网上不少博客写 `jpseek -k "ctf123" target.jpg flag.txt`，这是把 outguess 的参数记串了。jpseek 收到第 4 个参数会立刻打 Usage 退出。看到这种写法别照抄。
### 2. Kali 上 jpseek 空手，换 Windows 的 jpseek.exe 就成了
Linux 版 jphs 是 0.3，Windows 的 jphs05 写出的是 v5 容器格式，0.3 读不懂 v5 的头部——校验过不了，取出来全是垃圾。所以：
- 题目由 Windows 环境生成，就用 Windows 的 `jpseek.exe`，或者在 Kali 上 Wine 跑它
- 自己用 jphide 0.3 生成的图，0.3 自己能读
### 3. 塞太多会被拒
jphide 按图像体积限流。200KB 左右的图大约能塞 20KB，塞到 35KB 肉眼就能看出来。超限是直接拒绝，不是静默截断。
## 完整走一遍（Windows cmd）
先切到工具目录。藏：
```
jphide cover.jpg stego.jpg secret.txt
```
运行后按提示输两次口令。取的时候换个输出目录，确保拿到的不是原文残留：
```
jpseek stego.jpg out.bin
```
口令输对后 Linux 版没有提示，Windows 版可能打印 recovered 字样，以输出文件内容为准。`out.bin` 丢进 010 Editor 看开头，是不是原文件的文件头。
## 不确定是不是 jphide 藏的先扫
```
stegdetect -t p target.jpg
```
`-t p` 只测 jphide，比默认的 jopi 快。不带参数就是 jsteg / outguess / jphide / invisible secrets 全测一遍。
命中 jphide 但口令未知，走字典：
```
stegbreak -t p -f rockyou.txt target.jpg
```
