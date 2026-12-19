---
title: "[广东强网杯 2021 个人组] 安全编码1.0：Java 代码审计定位逻辑反转 + 路径穿越，按大括号行号算 md5 拿 flag"
date: 2026-12-10 14:31:43 +0800
categories: [CTF竞赛]
tags: [代码审计, Java, 路径穿越, 逻辑漏洞, 任意文件下载, md5, 强网杯]
---
{% raw %}


一道不靠 payload 打点、纯考代码审计定位能力的安全开发题。规则很特别：要找出源码里的漏洞代码，取「包含漏洞代码最近的一对大括号」的起止行号，按 md5(文件名(起始行-结束行)) 大写算 flag，多文件还要分别算 md5 排序拼接再 md5。审计 AttachmentController.java 的 downloadAttachment 方法抓到两个洞：一是第 18 行 if (StringUtils.isEmpty(fileName)) 把本意「非空才下载」的逻辑写反了，fileName 为空反而进入下载分支，攻击者不给 affixalName 就能绕过校验；二是第 20 行 String downPath = path + "/" + reportCheckFileId + "/" + fileName 直接拼接外部可控的 uuid 参数，没有任何 ../ 过滤或路径规范化，造成路径穿越 + 任意文件下载。确定大括号范围时，从漏洞输入源（第 16 行方法签名）到逻辑判断（第 18 行）再到敏感操作（第 20-21 行），最小的成对大括号就是方法体 16-25 行，于是明文是 AttachmentController.java(16-25)。文章给出源码逐行标注、大括号行号的判定依据、以及自动算 md5 大写拼 flag 的 Python EXP，最后配一张截图。考点总结也很清楚：控制流反转（漏写 !）和目录遍历（直接拼外部参数）两类安全开发通病，适合当 Java 代码审计的定位练习。
题目描述
```
请找出以下代码中存在安全漏洞的地方
flag格式为flag{xxxx}
其中xxx的获得方法为：
md5(/path/to/file.java(起始行号1-结束行号1|起始行号2-结束行号2))
注意：md5的结果长度为32，使用大写英文字母，起始行号和结束行号为包含漏洞代码所在位置最近的一对“{”和“}”所在行号。
一个题目的漏洞可能包含在不同的文件中，此时对不同文件使用上述方法计算md5值后，将多个md5按字典序排序后拼接并生成一个md5，如
xxx = md5(/path/to/file1.java(起始行号1-结束行号1|起始行号2-结束行号2))
yyy = md5(/path/to/path/file2.java(起始行号1-结束行号1|起始行号2-结束行号2))
zzz = md5(xxxyyy)
flag为flag{zzz}
```
`md5(AttachmentController.java(起始行号1-结束行号1|起始行号2-结束行号2))  “{”和“}”必须是成对的`
### 源码分析
1. 逻辑控制漏洞
在 `AttachmentController.java` 的 `downloadAttachment` 方法中，存在一个明显的逻辑判断错误。代码第 18 行如下：
`if (StringUtils.isEmpty(fileName)){`
该判断会在 `fileName` 为空（或为 `null`/空字符串）时进入 `if` 分支，从而执行后面的文件拼接与下载操作；而在 `fileName` 不为空时，则进入 `else` 分支直接返回。这显然将本意为“非空时下载”的逻辑写反了，导致攻击者在不提供 `affixalName` 参数或传入空值时可以绕过本应存在的校验。
2. 路径穿越与任意文件下载漏洞
在 `downloadAttachment` 方法中，用户可以通过 `@RequestParam("uuid")` 控制 `reportCheckFileId` 参数。代码第 20 行直接将该参数拼接到了下载路径中：
`String downPath = path + "/"+ reportCheckFileId+"/"+fileName;`
随后直接调用了 `downLoad(downPath, response)`。由于程序没有对 `reportCheckFileId`（以及转换后的 `fileName`）进行任何如限制路径、过滤目录遍历字符（例如 `../`）的安全校验，攻击者可以通过传入包含路径穿越字符的 `uuid`（如 `../../../../etc/passwd`）实现任意文件下载。
### 确定漏洞代码的大括号范围
根据题目规则，需要找出“包含漏洞代码所在位置最近的一对 `{` 和 `}` 所在行号”。
- 漏洞的核心输入源为方法签名的参数接收处（第 16 行：`public void downloadAttachment(...)`），逻辑判断位于第 18 行，拼接与下载位于第 20-21 行。
- 包含上述漏洞相关代码（从输入源到逻辑错误以及敏感操作触发）的最小成对大括号为 `downloadAttachment` 方法体的大括号。
- 方法体 `{` 位于第 16 行末尾，方法体 `}` 位于第 25 行。
- 因此，包含该漏洞最近的大括号行号区间为 `16-25`。
- 对应的格式化字符串为：`AttachmentController.java(16-25)`。
## EXP
- 具体攻击代码
```
import hashlib

def get_flag(plaintext):
    # 计算MD5并转换为大写
    md5_val = hashlib.md5(plaintext.encode('utf-8')).hexdigest().upper()
    return f"flag{{{md5_val}}}"

if __name__ == "__main__":
    plaintext = "AttachmentController.java(16-25)"
    flag = get_flag(plaintext)
    print("Plaintext:", plaintext)
    print("Flag:", flag)
```
## 总结
本题主要考察了以下两个安全开发 and 漏洞审计的考点：
- 逻辑安全（控制流反转）：开发中由于疏忽将 `!StringUtils.isEmpty` 写成 `StringUtils.isEmpty`，导致了控制流与预期相反，使得攻击者可以利用空参数绕过正常逻辑。
- 目录遍历与任意文件下载漏洞（Path Traversal）：在实现文件下载功能时，直接拼接了外部可控的参数（`uuid`）作为文件路径，且未对路径穿越字符（如 `..`）进行有效的安全过滤或规范化路径校验，导致系统内的敏感文件面临被任意读取和下载的风险。
![image-20261123101634-oj4ju1p](https://toxic1-sudo.github.io/assets/posts/guangdongqiangwangbei2021-safe-coding-audit/image-20261123101634-oj4ju1p.png)

{% endraw %}
