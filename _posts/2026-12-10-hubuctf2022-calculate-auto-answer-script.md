---
title: "[HUBUCTF 2022 新生赛] Calculate：3 秒限时自动答题脚本（Session + eval + 卡时间）"
date: 2026-12-10 10:56:00 +0800
categories: [CTF竞赛]
tags: [CTF, 脚本, Python, requests, Session, 自动答题, HUBUCTF]
---

一道限时自动答题的脚本题，实测一次通关：20 题全对，每题约 1.66 秒，正好卡在「>1 秒且<3 秒」的窗口里。题目规则是连答 20 道算式、每题 3 秒内提交且不能快于 1 秒，数字被拆进一堆随机颜色的 div 里做反爬障眼法，去掉标签就是正常算式；难点有三个——会话绑定（必须 requests.Session() 保持 PHPSESSID，curl 每次独立请求会永远停在 0 题）、计时窗口（拿题后 sleep(1.5) 再提交最稳）、运算符优先级（a+b+c*d 这类要真算术求值，eval 带白名单校验）。文章按「题目机制→三个关键点→复现步骤→脚本核心 4 步逻辑→四个实测坑」展开，给出可直接运行的 solve_calculate.py（含正则去标签、eval 白名单 ^[0-9+\-*/() ]+$、sleep 卡时间、识别 NSSCTF 收工）和实测输出（含混合运算优先级、负数答案 -304 原样提交、最终 flag）。适合练 Python requests 会话保持和限时交互题的脚本编写。
![image-20261013105621-k10iq7i](https://toxic1-sudo.github.io/assets/posts/hubuctf2022-calculate-auto-answer-script/image-20261013105621-k10iq7i.png)
实测一次通关：20 题全对，每题约 1.66 秒（正好落在 `>1秒 且 <3秒` 的窗口里）。
## 一、题目到底是什么
打开 `http://node4.anna.nssctf.cn:25189/`，响应头暴露了环境：
```plaintext
Server: Apache/2.4.7 (Ubuntu)
X-Powered-By: PHP/5.5.9-1ubuntu4.29
Set-Cookie: PHPSESSID=88v2iob20nfvkppgtr8jkfior5; path=/
```
页面正文写着规则：
添加到对话
| 原文 | 含义 |
| --- | --- |
| `Answer the following methematics questions for 20 times` | 要连续答对 20 题 |
| `you have 3 seconds to solve each question` | 每题必须在 3 秒内提交 |
| `you can't ans one question in less than 1 second` | 但不能快于 1 秒（专门防脚本） |
| `You Have answered 0questions;` | 进度计数，挂在会话上 |
关键点：这不是 RCE 题，而是一道「限时自动答题」的脚本题。手点必死（20 题 × 每题都要卡在 1~3 秒，且心算大数乘法不现实），只能用脚本。
题面 HTML 长这样（数字和运算符被拆进一堆随机颜色的 `<div>` 里，是反爬障眼法，去掉标签就是正常算式）：
```html
<form action="" method="post">
<div style="display:inline;color:#BFBAB8">6</div>
<div style="display:inline;color:#15D5AB">5</div>
<div style="display:inline;color:#5DC3B2">1</div>
<div style="display:inline;color:#728DDF">*</div>
<div style="display:inline;color:#DDB971">4</div>
<div style="display:inline;color:#231EEC">0</div>
<div style="display:inline;color:#70245C">2</div>
<div style="display:inline;color:#FB9CF5">=</div>
<input type="text" name="ans">
<input type="submit" value="send!">
</form>
```
拆出来的算式有四种形态，运算符优先级必须算对：
添加到对话
| 形态 | 例子 |
| --- | --- |
| 两数相加 | `446+431=` |
| 两数相减（可能出负数） | `553-857=` → `-304` |
| 两数相乘（大数） | `647*179=` |
| 三项混合（含乘号，考优先级） | `597+232+597*232=` → `139333`，不是从左到右 |
## 二、三个必须抓住的机制
- 会话绑定：题目、进度、计时全挂在 `PHPSESSID` 上。所以脚本必须用  requests.Session()  保持 Cookie，用 curl 每次独立请求会一直停在「0 questions」。
- 计时窗口：从你 GET 到题目、到 POST 答案，服务端要求耗时 `1 < t < 3` 秒。所以拿到题后先  sleep(1.5)  再提交，落在中间最稳。
- 运算符优先级：`a+b+c*d` 这类必须真算术求值（`1+2*3=7`），老老实实用 Python 求值器，别自己写从左到右的解析。
## 三、复现步骤（照抄即可）
第 1 步：脚本已生成在 `solve_calculate.py`。
第 2 步：确认用带 `requests` 的那个 Python（你机器上托管版裸环境没有 requests，venv 里有 2.34.2）：
```bash
cd "C:\Users\LEVONO\WorkBuddy\2026-10-12-19-33-38"
"C:\Users\LEVONO\.workbuddy\binaries\python\envs\default\Scripts\python.exe" solve_calculate.py
```
第 3 步：看输出，20 题后直接出 flag。
实测运行结果（脚本第一遍就通）：
```plaintext
[ 1/20] 464+369           = 833        | 用时 1.64s | 进度 1
[ 3/20] 647*179           = 115813     | 用时 1.69s | 进度 3
[ 4/20] 179+368+179*368   = 66419      | 用时 1.65s | 进度 4   ← 混合运算优先级
[10/20] 553-857           = -304       | 用时 1.69s | 进度 10  ← 负数答案
...
[20/20] 191+642           = 833        | 用时 1.66s | 进度 None

[+] 服务器返回：
"NSSCTF{5a469d33-642a-46e0-a5c0-0821ed7150d5}"
```
## 四、脚本核心逻辑（4 步）
```python
import re, time, requests

s = requests.Session()                      # ① 会话保 Cookie
for i in range(1, 21):
    t0 = time.time()
    html = s.get(URL, timeout=10).text      # ② 取题

    text = re.sub(r"<[^>]*>", "", html)     #    去 HTML 标签
    expr = [l.strip()[:-1] for l in text.splitlines() if l.strip().endswith("=")][0]

    ans = int(eval(expr))                   # ③ 真算术求值（带优先级）

    el = time.time() - t0
    if el < 1.5: time.sleep(1.5 - el)       # ④ 卡在 1~3 秒窗口内
    html = s.post(URL, data={"ans": str(ans)}, timeout=10).text

    if "NSSCTF" in html:                    #  给 flag 了就收工
        print(re.sub(r"<[^>]*>", "", html)); break
```
脚本里加了一层白名单校验（`^[0-9+\-*/() ]+$`）才 `eval`，防止服务端返回意外内容被执行。
## 五、四个坑（都实测过）
添加到对话
| 坑 | 说明 |
| --- | --- |
| 不用 Session 就永远 0 题 | 每次新请求 = 新会话，进度清零。这是最容易翻车的一点。 |
| 提交太快被拒 | 小于 1 秒算作弊，服务端不计数（进度不变）。别把 `sleep` 去掉提速。 |
| 提交太慢超时 | 大于 3 秒作废。`sleep(1.5)` 是最稳区间，别设成 2.9。 |
| 负数答案要原样提交 | `553-857` 结果 `-304`，字符串 `"-304"` 直接 POST，别取绝对值。 |
solve_calculate.py
![image-20261013105844-mc40vok](https://toxic1-sudo.github.io/assets/posts/hubuctf2022-calculate-auto-answer-script/image-20261013105844-mc40vok.png)
