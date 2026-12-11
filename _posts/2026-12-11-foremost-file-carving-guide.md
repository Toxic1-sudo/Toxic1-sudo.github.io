---
title: "Foremost 文件雕刻完全指南：不靠索引，按签名从原始字节里挖文件"
date: 2026-12-11 09:28:00 +0800
categories: [MISC]
tags: [foremost, 文件雕刻, 数据恢复, binwalk, dd, CTF, MISC]
---

一句话记住 foremost：不依赖文件系统索引，只按“文件签名表”从一堆原始字节里挖出所有能认出的文件，适合磁盘镜像被删文件、内存镜像、多个文件糊成一坨的场景。和 binwalk 的分工——binwalk 擅长一层层嵌套拆，foremost 擅长一次平铺挖全部。本文给出最基本两条命令、完整参数表（重点提醒 -T 先查支持类型、默认只挖少数几种、-t 别忘）、audit.txt 起始偏移配合 dd 精确切的思路，图种/磁盘镜像/内存镜像三个手把手场景，与 binwalk/scalpel/photorec/strings 的选型对比，Windows 上无 foremost 时用 Python 按签名批量挖的替代脚本，六个常见踩坑，以及 apt 安装方式。
一句话：不依赖文件系统索引，只按"文件签名表"从一堆原始字节里挖出所有能认出的文件。适合"磁盘镜像被删除的文件""内存镜像""多个文件糊成一坨"。
平台：🐉 Kali 有（自带）；❌ Windows 没有
和 binwalk 的区别：binwalk 擅长"嵌套"（一层层剥），foremost 擅长"平铺一堆"（一次挖出所有）。
## 1. 最基本的两条命令
```
# ① 先用 -T 看它支持哪些文件类型（很重要，默认只挖少数几种！）
foremost -T

# ② 挖文件
foremost -i 输入文件 -o 输出目录
```
-T 输出示例：
```
File Formats:
...
       jpg:  jpeg
       png:  png
       gif:  gif
       bmp:  bmp
       zip:  zip
       rar:  rar
       htm:  html
       pdf:  pdf
       exe:  exe
       doc:  doc
       ...
```
注意：默认（不加 `-t`）只挖 jpg/gif/png/bmp/avi/exe/pdf/zip/rar/htm 这些。要挖别的（比如 `wav`、`mp4`、`docx`）必须显式 -t。
挖完的结果：
```
$ foremost -i dump.bin -o /tmp/out
Processing: dump.bin
|*|
$ ls /tmp/out/
audit.txt  jpg/  png/  zip/  rar/          ← 按类型分目录放
$ cat /tmp/out/audit.txt                    ← ★ 审计报告，列出每个文件的偏移和大小
Num	File Name	Size (bytes)	Start Byte
1	00001234.png	24969	150
2	00025119.zip	1024	25119
```
🎯 audit.txt 是重点：它给你起始偏移，配合 `dd` 能回到原文精确取（笔记 11）。
## 2. 参数表
| 参数 | 含义 | 备注 |
| --- | --- | --- |
| `-i <文件>` | 输入文件/设备 | 可以 `-i /dev/sdb` |
| `-o <目录>` | 输出目录（必须不存在或为空） | 已存在会报错 |
| -t <类型> | 指定要挖的类型 | ⭐ `-t all` 挖全部；`-t png,zip` 只挖这两种 |
| -T | 列出所有支持的类型 | 忘了类型名就查这个 |
| `-c <配置文件>` | 用自定义签名配置 | 高级用法 |
| `-q` | 快速模式（按对齐扫描，快但可能漏） | 默认是慢速全扫 |
| `-Q` | 安静，不显示进度条 | 脚本用 |
| `-a` | 写入所有 header（含错误/边界模糊的） | 挖得更多也更脏 |
| `-w` | 只写 audit.txt，不写文件 | 只想看清单时 |
| `-v` | 详细输出 |  |
| `-s <N>` | 跳过前 N 块（每块 512 字节） | 分段扫描 |
关键：-t 永远别忘！
```
foremost -i disk.img -o out -t all        # 挖全部类型（慢，但最全）
foremost -i disk.img -o out -t png,zip    # 只挖 PNG 和 ZIP
foremost -i dump.bin -o out -t wav,mp4    # 音频视频
```
## 3. 手把手：三个典型场景
### 场景 A · 图种 / 内嵌文件（和 binwalk 对照做）
```
foremost -i zhong.png -o out -t png,zip
cat out/audit.txt
ls -R out/
# 会得到 out/png/ 和 out/zip/，各自里面是挖出来的文件
```
### 场景 B · 磁盘镜像里"被删除"的文件
```
foremost -i disk.img -o recovered -t all
ls recovered/jpg | head          # 恢复出来的 JPG
cat recovered/audit.txt
```
优势：即使文件系统表被破坏、文件被标记删除，只要数据块还在，就能按签名挖出来。
### 场景 C · 内存镜像里挖文件
```
foremost -i memory.raw -o mem_out -t png,jpg,zip,pdf
```
## 4. 和其他工具对比（选哪个）
| 工具 | 强项 | 弱项 |
| --- | --- | --- |
| binwalk | 嵌套识别 + 一键递归拆（`-e -M`） | 依赖外部 extractor；Windows 难用 |
| foremost | 平铺批量挖；不依赖索引；有 report | 默认只认少数类型（要 `-t`）；不做递归 |
| `scalpel` | foremost 的加强版，配置文件更灵活 | 更小众 |
| `photorec` (testdisk) | GUI 强，支持几百种格式，手动挑 | 交互式，脚本化差 |
| `strings` + `grep` | 找文本最快 | 不还原文件 |
| 手工 `dd` + 魔数搜索 | 最可控，Windows 也能做 | 文件多了累 |
🎯 实战组合：`binwalk -e` 先看结构 → 不确定就用 `foremost -t all` 全挖一遍 → 挖到了用 `audit.txt` 的偏移回 `dd` 精确切。
## 5. Windows 上的替代方案
- Python 按签名批量挖（最实用）：
```
"C:/Users/LEVONO/.workbuddy/binaries/python/versions/3.13.12/python.exe" -c "
import os
d=open('dump.bin','rb').read()
os.makedirs('out',exist_ok=True)
sigs=[(b'\x89PNG\r\n\x1a\n',b'IEND'+b'\xae\x42\x60\x82','png'),
      (b'\xff\xd8\xff',b'\xff\xd9','jpg'),
      (b'GIF8',b'\x3b','gif'),
      (b'%PDF',b'%%EOF','pdf')]
for head,tail,name in sigs:
    i=0; n=0
    while True:
        i=d.find(head,i)
        if i<0: break
        j=d.find(tail,i)
        if j<0: break
        j+=len(tail)
        open(f'out/{n:03d}.{name}','wb').write(d[i:j])
        print(f'{name}  offset={i} (0x{i:x})  size={j-i}')
        n+=1; i=j
"
```
- 用 EBCTF 编码工具箱：有内嵌文件分离功能。
- 用 7-Zip / 压缩软件直接打开可疑文件（对 ZIP 追加型图种往往有效）。
- testdisk/photorec 有 Windows 版（GUI）。
## 6. 踩坑
| 坑 | 现象 | 解法 |
| --- | --- | --- |
| -o 目录已存在 | 报错退出 | 先 `rm -rf out` 或换个新名字 |
| 忘了 -t | "什么都没挖到"——其实是你想要的类型不在默认列表里 | 先 `foremost -T` 查，再 `-t 类型` |
| 挖出来全是碎片 | 满目录小文件 | 说明该数据不是完整文件；用 audit.txt 看偏移，回原文件 `dd` |
| 大镜像太慢 | 跑几小时 | 加 `-q`（快速模式，按对齐扫）；或先 `dd` 定位可疑段 |
| 输出是"挖到的所有"，但顺序乱 | 分不出哪个是哪个 | 看 `audit.txt` 的 Start Byte |
| 以为它也能递归拆嵌套 | 只能挖"一层平铺" | 嵌套用 `binwalk -e -M` |
## 7. 安装（如果 Kali 上没有）
```
sudo apt update && sudo apt install foremost -y
```
Windows 想用只能走 WSL，或直接用第 5 节的 Python 替代。
