---
title: "CTF Misc 文件头速查手册：从 magic number 识别到文件修复"
date: 2026-12-11 00:01:00 +0800
categories: [MISC]
tags: [文件头, magic number, 文件修复, binwalk, foremost, PNG, CRC, 伪加密, CTF]
---

Misc 里识别与修复类题的第一份底稿。核心一句话：文件类型不由后缀决定，而由开头几个字节写死的签名（magic number）决定。全文按“先认类型→再定位被动过哪里→按字节结构修”三步展开：给出 file/xxd/Format-Hex/010 Editor 等查看工具对照表，图片/压缩/文档/音视频/可执行文件/取证镜像/字体七大类共 60+ 种格式的十六进制文件头速查表，常见文件尾（JPEG FF D9、PNG IEND、ZIP EOCD）——用它判断尾部有没有被追加文件。最后落到六种典型情形：后缀被改/头被删、PNG 宽高与 CRC、ZIP 伪加密与包里包、图种内嵌分离、拼接与分卷、流量包字节序，每种都给可复制命令（printf 拼签名、tweakpng 重算 CRC、dd 按偏移切、binwalk/foremost 雕刻）。文末附五个“自己造题”练习。
文件头速查手册
CTF Misc 入门讲义 · 2026 年 12 月
## 一、为什么要先看文件头
文件是什么类型，不由后缀名决定。操作系统、压缩软件和看图工具看的都是文件开头几个字节里写死的签名，也就是常说的 magic number。把 .zip 改成 .png，名字变了、字节没变，工具照样认得出它是 ZIP 包；反过来，一张图片的文件头被删掉或改了几个字节，后缀再对也打不开。Misc 里给新手准备的第一类题——识别与修复——考的就是这件事。
处理顺序是固定的三步：先确认它到底是什么文件，再确认它在哪里被动过（头被删、头被改、尾部被追加），最后按这个格式的字节结构去修。下面的内容就按这个顺序展开：第二部分讲怎么看，第三、四部分给出常见的头和尾，第五部分讲几种典型情形具体怎么做。
## 二、怎么快速看到前几十个字节
有四种常用方式，前两种不用装任何软件。
### （一）命令行最省事
Linux 和 macOS 自带 file 与 xxd。file 直接给出类型、编码和尺寸；xxd 打印十六进制，-l 限制只看前多少字节。
```
# Linux / macOS
file unknown.bin
xxd -l 32 unknown.bin
```
### （二）Windows 上不装软件也能看
PowerShell 自带 Format-Hex，加 -Count 就只看开头若干字节，足够判断类型。
```
# Windows 自带，不用装
Format-Hex .\unknown.bin -Count 32
```
要改字节就得用十六进制编辑器。010 Editor 可以加载格式模板，打开 PNG、ZIP 会直接把签名、长度、CRC 标出来，改完还能用模板校验；WinHex 轻一些，适合快速修补和手工分离。动刀之前先复制一份，所有修复都在副本上做，原件留着对照。
表1 常用工具与适用场景
| 工具 | 平台 | 常用写法 | 用途 |
| --- | --- | --- | --- |
| file | Linux / macOS | file 未知文件 | 直接给出类型、编码与尺寸 |
| xxd | Linux / macOS | xxd -l 32 未知文件 | 十六进制查看前 32 字节 |
| Format-Hex | Windows PowerShell | Format-Hex .\未知文件 -Count 32 | 系统自带，无需安装 |
| 010 Editor | Windows | 打开文件即显示十六进制 | 配合模板改字节、补文件头 |
| WinHex | Windows | 打开文件即显示十六进制 | 快速修补与手工分离 |
| binwalk | Linux | binwalk -e 文件 | 扫描并提取内嵌文件 |
| foremost | Linux | foremost -i 文件 -o 输出目录 | 按文件头尾雕刻 |
| pngcheck | Linux / macOS | pngcheck -v 图片 | 检查 PNG 块结构与 CRC |
拿到的字节和第三部分对照：能对上，说明只是改了名字，改回后缀就能打开；对不上、但文件长度和尾部结构都正常，多半是文件头被删或被改过，按第五部分的办法补。
## 三、常见文件头
下面按类别列出。表中 ?? 表示该位置的字节随文件变化，不能死记。另外提醒一句：网上不少“文件头大全”把签名后面的字节也算了进去，例如把 BMP 写成 42 4D C0 01，其实只有前两个字节是标识；对照时以本表为准。
### （一）图片与图形
图片是 Misc 出现最多的一类。PNG 的 8 字节签名后面紧跟 IHDR 块，改过尺寸的题基本都从这里下手。JPEG 的第 4 个字节常见 E0（JFIF）、E1（Exif）和 DB（量化表），三种都算正常，看到 FF D8 FF 就够了。
表2 常见图片格式的文件头
| 格式 | 扩展名 | 文件头（十六进制） | 说明 |
| --- | --- | --- | --- |
| PNG | .png | 89 50 4E 47 0D 0A 1A 0A | 8 字节签名，后接 IHDR 块 |
| JPEG | .jpg .jpeg | FF D8 FF | 第 4 字节常为 E0、E1 或 DB |
| GIF | .gif | 47 49 46 38 39 61 或 47 49 46 38 37 61 | 即 GIF89a 与 GIF87a |
| BMP | .bmp | 42 4D | 即 BM，无压缩标记 |
| TIFF | .tif .tiff | 49 49 2A 00 / 4D 4D 00 2A | 前一种小端，后一种大端 |
| WebP | .webp | 52 49 46 46 ?? ?? ?? ?? 57 45 42 50 | 中间 4 字节为文件长度 |
| ICO | .ico | 00 00 01 00 | 光标文件为 00 00 02 00 |
| Photoshop | .psd | 38 42 50 53 | 即 8BPS |
| JPEG 2000 | .jp2 | 00 00 00 0C 6A 50 20 20 | 后接 ftyp 段 |
| HEIC / AVIF | .heic .avif | ?? ?? ?? ?? 66 74 79 70 68 65 69 63 | 偏移 4 处为 ftyp |
| TGA | .tga | 00 00 02 00（未压缩） | 偏移 2 处为图像类型 |
| PPM | .ppm | 50 36 | 即 P6，ASCII 版为 P3 |
### （二）压缩与归档
ZIP 一家通吃：docx、xlsx、apk、jar、epub 全是它的容器，看到 50 4B 03 04 就先按 ZIP 处理。RAR 两个版本的头只差最后一个字节，4.x 是 52 61 72 21 1A 07 00，5.x 末尾多一个 01。
表3 常见压缩与归档格式的文件头
| 格式 | 扩展名 | 文件头（十六进制） | 说明 |
| --- | --- | --- | --- |
| ZIP | .zip | 50 4B 03 04 | 空包为 50 4B 05 06，分卷为 50 4B 07 08 |
| RAR 4.x | .rar | 52 61 72 21 1A 07 00 | ASCII 部分为 Rar! |
| RAR 5.x | .rar | 52 61 72 21 1A 07 01 00 | 比 4.x 多 1 字节 |
| 7-Zip | .7z | 37 7A BC AF 27 1C | 前两字节即 ASCII 的 7z |
| GZIP | .gz | 1F 8B 08 | 压缩方法固定为 08 |
| BZIP2 | .bz2 | 42 5A 68 | 即 BZh |
| XZ | .xz | FD 37 7A 58 5A 00 | ASCII 部分为 7zXZ |
| TAR | .tar | 偏移 257 处 75 73 74 61 72 | 即 ustar，开头无魔数 |
| CAB | .cab | 4D 53 43 46 | 即 MSCF |
| RPM | .rpm | ED AB EE DB | 包管理器格式 |
| DEB | .deb | 21 3C 61 72 63 68 3E | 即 !<arch> |
| ISO 9660 | .iso | 偏移 0x8001 处 43 44 30 30 31 | 即 CD001 |
| JAR / APK / DOCX | .jar .apk .docx | 50 4B 03 04 | 本质都是 ZIP 容器 |
### （三）文档与电子书
Office 两代格式要分清：97-2003 的 doc、xls、ppt 是 OLE2 复合文档，头为 D0 CF 11 E0 A1 B1 1A E1；2007 之后换成 ZIP 容器。看到 D0 CF 11 E0 却挂着 .docx 后缀，说明有人把旧文件改了名，或者做了文件伪装。
表4 常见文档与电子书格式的文件头
| 格式 | 扩展名 | 文件头（十六进制） | 说明 |
| --- | --- | --- | --- |
| PDF | .pdf | 25 50 44 46 2D | 即 %PDF- |
| Word / Excel / PPT | .doc .xls .ppt | D0 CF 11 E0 A1 B1 1A E1 | OLE2 复合文档 |
| Word / Excel / PPT | .docx .xlsx .pptx | 50 4B 03 04 | ZIP 容器 |
| RTF | .rtf | 7B 5C 72 74 66 | 即 {\rtf |
| XML | .xml | 3C 3F 78 6D 6C | 即 <?xml |
| HTML | .html .htm | 3C 21 44 4F 43 54 59 50 45 | 即 <!DOCTYPE，也可能以 3C 68 74 6D 6C 开头 |
| EPUB | .epub | 50 4B 03 04 | ZIP，首个条目为 mimetype |
| MOBI | .mobi | 偏移 60 处 42 4F 4F 4B 4D 4F 42 49 | 即 BOOKMOBI |
| CHM | .chm | 49 54 53 46 | 即 ITSF |
| 纯文本 | .txt | EF BB BF / FF FE / FE FF | 分别对应 UTF-8、UTF-16LE、UTF-16BE 的 BOM |
### （四）音视频
RIFF 系列（WAV、AVI，以及前面的 WebP）前四字节都是 RIFF，真正的类型在偏移 8 处；MP4 系列则是偏移 4 处的 ftyp，具体是哪种格式要看后面跟着的 brand。两条规律记住，这一类的头基本不用背。
表5 常见音视频格式的文件头
| 格式 | 扩展名 | 文件头（十六进制） | 说明 |
| --- | --- | --- | --- |
| WAV | .wav | 52 49 46 46 ?? ?? ?? ?? 57 41 56 45 | RIFF 后接 WAVE |
| AVI | .avi | 52 49 46 46 ?? ?? ?? ?? 41 56 49 20 | RIFF 后接 AVI |
| MP3 | .mp3 | 49 44 33 或 FF FB / FF F3 / FF F2 | 带标签时以 ID3 开头 |
| FLAC | .flac | 66 4C 61 43 | 即 fLaC |
| OGG | .ogg | 4F 67 67 53 | 即 OggS |
| MIDI | .mid .midi | 4D 54 68 64 | 即 MThd |
| AU | .au | 2E 73 6E 64 | 即 .snd |
| AAC | .aac | FF F1 / FF F9 | ADTS 帧同步 |
| MP4 / M4A | .mp4 .m4a | ?? ?? ?? ?? 66 74 79 70 | 偏移 4 处为 ftyp |
| MOV | .mov | ?? ?? ?? ?? 66 74 79 70 71 74 20 20 | brand 常见为 qt |
| MKV / WebM | .mkv .webm | 1A 45 DF A3 | EBML 头 |
| FLV | .flv | 46 4C 56 01 | 即 FLV |
| WMV / ASF | .wmv .asf | 30 26 B2 75 8E 66 CF 11 | 微软媒体容器 |
| RM / RMVB | .rm .rmvb | 2E 52 4D 46 | 即 .RMF |
| MPEG | .mpg .mpeg | 00 00 01 BA / 00 00 01 B3 | 分别对应 PS 与 ES |
### （五）可执行文件与程序
三个平台三种头：Windows 的 PE 以 MZ 开头，Linux 的 ELF 以 7F 45 4C 46 开头，macOS 的 Mach-O 是 FE ED FA CE 这一族，按位数与端序共四种写法。逆向题和取证题第一眼就看这几位。
表6 常见可执行文件与程序格式的文件头
| 格式 | 扩展名 | 文件头（十六进制） | 说明 |
| --- | --- | --- | --- |
| PE（EXE / DLL / SYS） | .exe .dll .sys | 4D 5A | 即 MZ |
| ELF | Linux 无后缀 | 7F 45 4C 46 | 即 \x7fELF |
| Mach-O | macOS 可执行 | FE ED FA CE 等 4 种 | 32/64 位与大小端各一种 |
| Java 类 | .class | CA FE BA BE | 与 Mach-O 胖二进制同值 |
| WebAssembly | .wasm | 00 61 73 6D | 即 \0asm |
| Python 字节码 | .pyc | 前 2 字节随版本，末 3 字节 0D 0D 0A | 魔数按 Python 版本变化 |
| 快捷方式 | .lnk | 4C 00 00 00 01 14 02 00 | Windows Shell Link |
| 安装包 | .msi | D0 CF 11 E0 A1 B1 1A E1 | OLE2 结构 |
### （六）取证、镜像与数据
流量包、磁盘镜像、数据库这一类，认头之外还要注意字节序：PCAP 的两个头正好互为镜像，一个是小端一个是大端，看到 A1 B2 C3 D4 不要误判成另一种格式。
表7 取证、镜像与其他数据格式的文件头
| 格式 | 扩展名 | 文件头（十六进制） | 说明 |
| --- | --- | --- | --- |
| PCAP | .pcap | D4 C3 B2 A1 / A1 B2 C3 D4 | 前者小端，后者大端 |
| PCAPNG | .pcapng | 0A 0D 0D 0A | 新版抓包格式 |
| SQLite | .db .sqlite | 53 51 4C 69 74 65 20 66 6F 72 6D 61 74 20 33 00 | 即 SQLite format 3 |
| NTFS 分区 | 磁盘镜像 | EB 52 90 4E 54 46 53 20 20 20 | 即 NTFS |
| FAT 分区 | 磁盘镜像 | EB 3C 90 或 EB ?? 90 | boot 扇区跳转指令 |
| 注册表配置单元 | .dat | 72 65 67 66 | 即 regf |
| 事件日志 | .evtx | 45 6C 66 46 69 6C 65 | 即 ElfFile |
| 虚拟磁盘 | .vhd | 63 6F 6E 65 63 74 69 78 | 即 conectix |
| QCOW2 镜像 | .qcow2 | 51 46 49 FB | QEMU 镜像 |
| WIM 镜像 | .wim | 4D 53 57 49 4D | 即 MSWIM |
| Outlook 数据 | .pst | 21 42 44 4E | 即 !BDN |
| Access 数据库 | .mdb | 00 01 00 00 53 74 61 6E 64 61 72 64 20 4A 65 74 20 44 42 | 即 Standard Jet DB |
| BT 种子 | .torrent | 64 38 3A 61 6E 6E 6F 75 6E 63 65 | 即 d8:announce |
### （七）字体
字体文件相对少见，但 Misc 偶尔会拿它藏数据，例如把内容写进字形轮廓或名称表。辨识不难，头都是固定的四字节。
表8 常见字体格式的文件头
| 格式 | 扩展名 | 文件头（十六进制） | 说明 |
| --- | --- | --- | --- |
| TrueType | .ttf | 00 01 00 00 00 | 最常见的桌面字体 |
| OpenType | .otf | 4F 54 54 4F | 即 OTTO，CFF 轮廓 |
| 字体集合 | .ttc | 74 74 63 66 | 即 ttcf |
| WOFF | .woff | 77 4F 46 46 | 即 wOFF，网页字体 |
| WOFF2 | .woff2 | 77 4F 46 32 | 即 wOF2 |
## 四、文件尾：判断后面还藏没藏东西
文件头告诉你从哪里开始，文件尾告诉你在哪里结束。正常文件两个标记之间的距离是合理的；如果文件尾出现在中间、后面还剩一大段，那一段就是被追加进来的另一个文件，这也是 binwalk 能扫出东西的原因。只有一部分格式有固定尾。
表9 常见格式的文件尾
| 格式 | 文件尾（十六进制） | 说明 |
| --- | --- | --- |
| JPEG | FF D9 | 图像数据结束 |
| PNG | 49 45 4E 44 AE 42 60 82 | IEND 块，类型加 4 字节 CRC |
| GIF | 3B | 文件结束符 |
| ZIP | 50 4B 05 06 | 中央目录结束记录，其后可跟注释 |
| RAR 4.x | C4 3D 7B 00 40 07 00 | 结束块；RAR 5.x 无此标记 |
| PDF | 25 25 45 4F 46 | 即 %%EOF，可在其后继续追加内容 |
| BMP / ELF / 7z 等 | 无固定结尾 | 按结构长度字段或数据流结束判断 |
尾部不是万能的。BMP、ELF、7z 这类格式没有固定的结束标记，只能靠结构里的长度字段推算。实际做题先用 binwalk 扫一遍，比手工一段段算快得多。
## 五、几种典型情形怎么做
### （一）后缀被改、文件头被删
先备份，再用 file 或 Format-Hex 看前 32 字节。能认出类型就改回后缀；认不出、但文件长度与尾部都正常，说明头被删了，把缺的字节补回去。头被改过的，在 010 Editor 里选中前几个字节直接覆盖成正确值，保存后用 file 复核。
```
# Linux：把签名拼回去
(printf '\x89\x50\x4E\x47\x0D\x0A\x1A\x0A'; cat body.bin) > fixed.png
# Windows：同样的事
python -c "open('fixed.png','wb').write(bytes.fromhex('89504E470D0A1A0A')+open('body.bin','rb').read())"
```
两条命令是同一个意思：把正确的签名拼到被删了头的文件体前面。换成别的格式，把十六进制部分和扩展名换掉，思路不变。
### （二）图片能打开但显示不全、尺寸离谱
PNG 的宽高写在 IHDR 里。8 字节签名之后依次是 4 字节块长度、4 字节类型 IHDR、13 字节数据（宽 4 字节、高 4 字节、位深 1、颜色类型 1、压缩方法 1、滤波方法 1、隔行 1），最后 4 字节是 CRC。换算成偏移：宽在 16，高在 20。只改宽高不重算 CRC，解码器就会报错，或者只画出没被裁掉的那一截。
查结构用 pngcheck -v x.png，它会指出 CRC 错误和异常块。改宽高用 tweakpng，保存时会自动重算 CRC；写脚本也行，按 zlib.crc32(块类型 + 块数据) 算出 4 字节写回去。不少题把真正的画面藏在被裁掉的部分，宽高改回原值就看见了。
### （三）压缩包：伪加密、包里包、注释
ZIP 的加密标志位在本地文件头偏移 6、中央目录的对应字段，值为 01 00 表示已加密。伪加密的套路是只改其中一处，压缩数据其实没加密；把两处都改成 00 00 就能正常解压，不需要密码。
另外三种常见情况：解出来还是压缩包，说明是包里包，继续解；密码写在注释里，用 zipinfo -v 看，或在 010 Editor 里翻到中央目录结束记录之后的注释段；文件名乱码，是用了老编码，换 7z 或指定 GBK 解压通常能解决。真加密只有爆破和已知明文两条路。
### （四）一个文件里藏着另一个文件
先用 binwalk 扫描，记下可疑段的十进制偏移；能自动提取就 binwalk -e，不能就用 foremost -i 文件 -o 输出目录 按头尾雕刻。还不行就手工切：dd if=pic.jpg bs=1 skip=偏移 of=out.zip。判断依据仍然是文件尾——正常 JPEG 在 FF D9 就结束，后面还跟着 50 4B 03 04，那显然是拼上去的 ZIP。
### （五）拼接与分段
出题人可以把一个文件拆成几段，也可以把几个文件按顺序拼成一个。Windows 上用 copy /b a+b+c out 合并，Linux 上用 cat a b c > out。顺序错了文件就废，先看每段开头是不是完整的头，再按提示或文件大小排序。ZIP 分卷（.z01、.z02）要先合并再解，RAR 分卷保持同名同目录即可自动接上。
### （六）流量包
pcap 的第 1 个字节就能判断字节序，读出来是乱码就说明端序不对。Wireshark 里先用“统计 → 协议分级”看有没有 HTTP、FTP 这类明文协议，再从“文件 → 导出对象”把传输的文件捞出来；加密流量只能靠题目给出的密钥或证书。
## 六、上手练：自己造五道题
光看表记不住，动手造几道题最快。下面五个练习只需要系统自带工具，加一张图片、一个压缩包。
练习 1：把一张 png 改名成 .txt，用 file 和 Format-Hex 验证它仍然是 PNG，体会“后缀不等于类型”。
练习 2：dd if=a.png of=body.bin bs=1 skip=8 删掉前 8 字节，再用前面的命令把签名补回去，打开确认图片完好。
练习 3：copy /b a.jpg+b.zip out.jpg，binwalk 应该能扫出末尾的 ZIP，再用 dd 按偏移切回来。
练习 4：在 010 Editor 里把 IHDR 的宽改成两倍，看 pngcheck 报 CRC 错误，再用 tweakpng 改回去。
练习 5：把一个 zip 切成两半，cat 合并后对比 md5，理解分卷与拼接的关系。
## 七、参考资料
文中字节值按公开的文件签名资料核对，想继续深入的可以看下面三份。
① picoCTF Solutions：File Carving and Magic Bytes for CTF（英文，讲头尾识别与修复思路）
② Valen 的博客：CTF 比赛中常见的文件头（中文汇总，可作对照）
③ 腾讯云开发者社区：CTF 解题技能之 MISC 基础（含 binwalk、foremost、dd 的用法）
