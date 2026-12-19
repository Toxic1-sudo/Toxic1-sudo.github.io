---
title: "SMB3 加密流量取证：从 NTLM 弱口令到解密 flag（Wireshark + tshark 完整复现）"
date: 2026-12-09 19:12:00 +0800
categories: [CTF竞赛]
tags: [流量分析, SMB3, NTLM, Wireshark, tshark, 取证WP]
---

一道 SMB3 加密流量题。抓包里文件传输是 AES-128-GCM 加密的，直接搜 flag 搜不到。主线只有一条：从 NTLM 登录握手验证出弱口令 haha，把它填进 Wireshark 的 NTLM 解密密钥，就能看到客户端读取 flag.txt 的明文，从第 183 帧取出 `flag{Ahisec_2026_Flag}`。附 tshark 一条命令复核。
这题的 flag 已经从流量里实际解出：
```
flag{Ahisec_2026_Flag}
```
它是一道 SMB3 加密文件传输取证题：有人通过 Windows 文件共享读取了 `flag.txt`，但传输内容经过加密。我们先从登录握手验证弱口令 `haha`，再让 Wireshark 解密，最后读取文件内容。
下面用你的原文件，按零基础的顺序做一遍。不需要超级取证大师，用 Wireshark 就够了。
第一步：打开文件，先认识界面
启动 Wireshark，按 Ctrl + O，打开：
```
C:\Users\LEVONO\Downloads\misc5.pcapng
```
界面通常分成三块：
| 区域 | 你可以把它理解成什么 |
| --- | --- |
| 上面的数据包列表 | 一条条通信记录 |
| 中间的分组详情 | 当前记录的各层协议说明，点小箭头展开 |
| 下面的十六进制数据 | 当前记录的实际字节，右侧是能显示出来的文字 |
数据包列表里的几个重要列：
| 列名 | 含义 |
| --- | --- |
| No. | 数据包编号，也叫帧号 |
| Source | 谁发出的 |
| Destination | 发给谁 |
| Protocol | 使用什么协议 |
| Info | Wireshark 对这条通信的简要解释 |
上方的过滤框只是隐藏不相关的数据，不会删除原始流量。 每次输入过滤条件后，都要按回车应用。
第二步：先看这份流量主要在干什么
不要一上来搜 `flag`。先点：
```
统计 → 协议分级
```
英文界面是：
```
Statistics → Protocol Hierarchy
```
这份文件总共 189 个数据包，其中主要内容是：
```
TCP
  └─ NBSS
      └─ SMB / SMB2
```
这里先记住三个概念：
- TCP：负责可靠传输数据。
- SMB：Windows 文件共享协议。访问另一台电脑的共享文件夹，就可能用它。
- SMB2：Wireshark 用这个协议名称处理 SMB2 和 SMB3，因此看到 SMB2 分类不代表一定是 SMB 2.x。
再点：
```
统计 → 会话 → TCP
```
英文是：
```
Statistics → Conversations → TCP
```
你会看到这条主要连接：
```
192.168.80.169:43970 ↔ 192.168.80.167:445
```
怎么理解：
```
192.168.80.169        客户端：发起访问的人
192.168.80.167        服务器：提供共享文件的人
445                  SMB 服务端口
43970                客户端临时使用的端口
```
到这里，我们确定了主线：分析客户端通过 SMB 访问了什么文件。
抓包里的这两个 IP 是历史通信记录。我们只分析附件，不需要连接或扫描它们。
第三步：过滤 SMB，发现内容被加密
在过滤框输入：
```
smb2
```
按回车。
你会先看到几条协商、登录记录，后面大量出现：
```
Encrypted SMB3
```
意思是：
```
这是 SMB3 数据，但内容加密了，Wireshark 当前无法直接展示。
```
你可以输入：
```
frame.number == 15
```
选中第 15 帧，在中间的 SMB2 协议详情里展开协商响应，会看到：
```
Dialect: SMB 3.1.1 (0x0311)
CipherId: AES-128-GCM (0x0002)
```
这两行告诉我们：
- 双方使用 SMB 3.1.1。
- 文件传输内容使用 AES-128-GCM 加密。
因此，直接追踪 TCP 流、在原始字节中搜索 flag，都不会直接得到明文答案。 先解决登录凭据这一层。
第四步：找登录握手，知道谁在登录
清空原过滤条件，输入：
```
ntlmssp
```
本题会筛出三个关键数据包：
| 帧号 | Info 中的内容 | 含义 |
| --- | --- | --- |
| 16 | `NTLMSSP_NEGOTIATE` | 客户端发起 NTLM 认证 |
| 17 | `NTLMSSP_CHALLENGE` | 服务器发送随机挑战 |
| 21 | `NTLMSSP_AUTH` | 客户端提交认证响应 |
可以把它理解成：
```
客户端：我要登录。
服务器：证明你知道密码，这是本次验证用的随机数。
客户端：这是我用密码和随机数算出来的结果。
服务器：验证通过，允许访问。
```
这里没有直接发送明文密码。 所以不能在第 21 帧里直接找到 `haha`。
选中 第 21 帧，在中间展开：
```
SMB2
  → Session Setup Request
    → Security Blob
      → NTLM Secure Service Provider
```
不同 Wireshark 版本的层级名称可能稍有不同。重点找：
```
User name: winuser
Domain name: LAB
Host name: KALI
```
得到：
```
登录账号：LAB\winuser
客户端提交的主机名：KALI
```
再选中 第 17 帧，展开 NTLM 挑战内容，找到：
```
NTLM Server Challenge: 94ceab5b24c05393
```
接着回到 第 21 帧，找到 NTLMv2 Response。它开头的 16 字节是：
```
b4c2d6ea28d4e9e077a8445e4ebb22ef
```
后面还有一长段响应数据，我们称为 blob。
目前掌握了四样东西：
```
用户名：winuser
域名：LAB
服务器挑战：94ceab5b24c05393
客户端认证响应：第 21 帧的 NTLMv2 Response
```
这些足够用来离线验证密码猜测。
第五步：口令 haha 是怎么得到的
这一步最容易被题解一句“爆破密码”带过去，我给你讲清楚。
不是把认证响应“直接解密成密码”，而是：
- 取一个候选密码，例如 `123456`。
- 根据 NTLMv2 的规则计算认证响应。
- 与抓包里的认证响应比较。
- 不一致就换下一个候选。
- 候选 `haha` 计算出的结果与抓包完全一致，因此确认密码。
本题实际验证出的密码是：
```
haha
```
密码计算细节暂时不需要背，但你要知道：它是通过认证响应验证出来的，不是从流量里直接看到的。
你也可以在本机复现这一小段验证。打开 PowerShell，整段复制运行。它直接读取你的抓包，依次尝试列出的几个候选密码，不会连接抓包里的机器，也不会写入文件：
```
@'
import subprocess
import hmac
import hashlib
from Crypto.Hash import MD4

tshark = "E:/hello/Wireshark/tshark.exe"
pcap = "C:/Users/LEVONO/Downloads/misc5.pcapng"

def field(frame, name):
    output = subprocess.check_output([
        tshark,
        "-r", pcap,
        "-Y", f"frame.number == {frame}",
        "-T", "fields",
        "-e", name
    ])
    return output.decode().strip()

username = field(21, "ntlmssp.auth.username")
domain = field(21, "ntlmssp.auth.domain")
challenge = bytes.fromhex(
    field(17, "ntlmssp.ntlmserverchallenge").replace(":", "")
)
response = bytes.fromhex(
    field(21, "ntlmssp.auth.ntresponse").replace(":", "")
)

captured_proof = response[:16]
blob = response[16:]

candidates = [
    "123456",
    "password",
    "admin",
    "winuser",
    "haha"
]

for password in candidates:
    nt_hash = MD4.new(password.encode("utf-16le")).digest()

    response_key = hmac.new(
        nt_hash,
        (username.upper() + domain).encode("utf-16le"),
        hashlib.md5
    ).digest()

    calculated_proof = hmac.new(
        response_key,
        challenge + blob,
        hashlib.md5
    ).digest()

    matched = hmac.compare_digest(calculated_proof, captured_proof)
    print(password, "匹配" if matched else "不匹配")

    if matched:
        print("确认账号：", domain + "\\" + username)
        print("确认密码：", password)
        break
else:
    print("候选列表中没有正确密码")
'@ | & 'C:/Users/LEVONO/AppData/Local/Programs/Python/Python314/python.exe' -X utf8 -
```
预期输出：
```
123456 不匹配
password 不匹配
admin 不匹配
winuser 不匹配
haha 匹配
确认账号： LAB\winuser
确认密码： haha
```
这里的候选列表是教学用的小列表。如果真实题目的密码不在候选列表中，这种方法就找不到，需要进一步寻找密码线索或使用合适的字典。
第六步：把密码告诉 Wireshark，让它解密
回到 Wireshark，打开：
```
编辑 → 首选项 → 高级
```
英文：
```
Edit → Preferences → Advanced
```
在高级设置的搜索框中输入：
```
ntlmssp.nt_password
```
找到对应项目，设置为：
```
haha
```
这个选项的意思是：
```
用于解密通信内容的 NTLM 明文密码
```
点 应用／确定。
如果列表没有立即变化，按 Ctrl + R 重新加载当前抓包，再输入：
```
smb2
```
成功的判断标准是：
修改前：
```
Encrypted SMB3
```
修改后：
```
Decrypted SMB3;Tree Connect Request
Decrypted SMB3;Create Request
Decrypted SMB3;Read Response
```
如果仍然是 `Encrypted SMB3`，先检查：
- 密码是否准确填写为小写 `haha`。
- 修改的是 ntlmssp.nt_password，而不是其他密码设置。
- 是否已重新加载包含第 16、17、21 帧登录握手的原始抓包。
第七步：沿着解密后的访问记录，找到 flag.txt
现在开始像看操作记录一样看通信。
先输入：
```
frame.number == 30
```
这一帧是：
```
Tree Connect Request Tree: \\PC-WIN11.lab.com\Users
```
表示客户端连接了服务器上的 Users 共享目录。
这里的 `Tree Connect` 可以理解成“接入共享文件夹”。
继续看关键帧：
| 帧号 | 发生了什么 |
| --- | --- |
| 30 | 连接`\\PC-WIN11.lab.com\Users` |
| 66 | 打开`winuser`目录 |
| 141 | 打开`winuser\Desktop`目录 |
| 152 | 列出桌面内容，出现`flag.txt` |
| 177 | 打开`winuser\Desktop\flag.txt` |
| 182 | 请求读取该文件的 22 字节 |
| 183 | 服务器返回这 22 字节文件内容 |
你可以先过滤：
```
smb2.filename contains "flag"
```
定位到文件名相关记录。
注意：读取响应本身不一定带文件名，因此这个过滤条件不一定把第 183 帧也显示出来。 找到文件后，直接按帧号定位读取过程：
```
frame.number >= 177 && frame.number <= 185
```
第 182 帧的 Info 是：
```
Decrypted SMB3;Read Request Len:22 Off:0 File: winuser\Desktop\flag.txt
```
逐项解释：
```
Read Request    请求读取文件
Len:22          要读取 22 字节
Off:0           从文件开头读取
File:           目标文件路径
```
第 183 帧：
```
Decrypted SMB3;Read Response
```
就是服务器返回的文件内容。
第八步：在第 183 帧中读出 flag
过滤：
```
frame.number == 183
```
在中间详情中展开解密后的 SMB2 内容，往下找：
```
Data (22 bytes)
```
实际数据为：
```
666c61677b4168697365635f323032365f466c61677d
```
这是一串 十六进制字节表示：
```
66 → f
6c → l
61 → a
67 → g
7b → {
```
完整转成文本就是：
```
flag{Ahisec_2026_Flag}
```
这里不用再尝试 Base64、凯撒或其他解码。 它就是 `flag.txt` 通过 SMB 返回的原始文件内容。
Wireshark 底部如果有多个数据源标签，选择 Decrypted SMB3 对应的数据源；原始 Frame 标签显示的仍可能是加密字节。
用一条命令核对最终答案
下面这条 PowerShell 命令与“设置密码 → 打开第 183 帧 → 查看 Data”做的是同一件事：
```
& 'E:/hello/Wireshark/tshark.exe' `
  -o 'ntlmssp.nt_password:haha' `
  -r 'C:/Users/LEVONO/Downloads/misc5.pcapng' `
  -Y 'frame.number == 183' `
  -V
```
输出末尾应出现：
```
Data (22 bytes)

0000  66 6c 61 67 7b 41 68 69 73 65 63 5f 32 30 32 36   flag{Ahisec_2026
0010  5f 46 6c 61 67 7d                                 _Flag}
```
这就是答案的直接证据。
这题需要掌握的主线只有一条：
```
识别 SMB 文件共享
    ↓
发现 SMB3 内容加密
    ↓
从 NTLM 登录握手验证弱口令 haha
    ↓
设置 Wireshark 的 NTLM 密码
    ↓
看到客户端打开并读取 flag.txt
    ↓
从第 183 帧取出 flag
```
拿到了什么：`flag{Ahisec_2026_Flag}`，以及账号 `LAB\winuser`、密码 `haha` 和完整文件访问过程。
卡在哪：已解出，未向平台提交验证。
下次第一步：你先在 Wireshark 打开文件，输入 `ntlmssp`，找到第 16、17、21 帧，亲手确认登录握手。
