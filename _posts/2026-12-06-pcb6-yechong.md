---
title: "鹏城杯 pcb6 夜充：从抓包里抠出 PSK，算一个 CMAC 交差"
date: 2026-12-06 11:30:00 +0800
categories: [CTF竞赛]
tags: [鹏城杯, MISC, 协议分析, CMAC, 工控安全]
---
{% raw %}


三样东西：一整晚的抓包、半页 PLT 协议手册、一次入网握手的 session.json。要交的是维护帧的 CMAC。

这题不难在密码学，难在**把协议切对、把 K 验对、把 seq 数对**。三个地方各错一格就全盘皆输，我最后一格踩了两回。

## 拆包：582 个包按魔数切帧

业务数据全挂在 scapy 的 Padding 层，不是标准端口，只能按魔数 `PLT1` 切帧。

```python
b = bytes(pkt)
i = b.find(b"PLT1")
```

帧头是 `PLT1` + type + flags + seq + len，尾部 CRC16-CCITT(帧头+payload)，初值 0xFFFF。582 帧 CRC 全对，切法没问题。

```text
0x01 PAIR_HELLO        station + nonceC
0x02 PAIR_LOG          明文日志
0x03 TELEMETRY         V/I/P（u16le ×3）
0x05 RATED_ANNOTATION  明文标注
0x07 PAIR_CHALLENGE    nonceS + counter
0x21~0x24              入网会话
0x31/0x32              维护指令 / 云端结果
0x7f FACTORY_DEBUG     工厂调试，明文
```

576 帧遥测，seq 从 0x2800 一路涨到 0x2a3f。中间夹了一帧 0x05，明文写着 `rated=7.40kW`，同帧的 P 字段是 148。最后几帧 0x7f 是工厂调试，明文把 PSK 直接送了出来：

```text
factory psk=1721283781bc67e2ee3257fcc4680b50d03b982a3d591203d7a1e30019d00a02
```

## 握手：先验 K，别急着造帧

session.json 里四帧都是 hex，CRC 都对：hello 带 nonceC，challenge 带 nonceS 和 counter 0x2a40，auth 带 MAC，accept 是 seq 0x2a41 的 `OK`。

```text
nonceC  = 03574109cb2b5964e52fd63d97f01bb2
nonceS  = 13cd05440370d0378f0ba74571c26a21
counter = 0x2a40
accept  = 504c54312400412a02004f4bf791
```

手册给的派生：`K = HKDF-SHA256(PSK, salt=nonceC‖nonceS, info="plt-auth", 16)`，`AUTH = CMAC(K, hello帧‖challenge帧‖counter u16le)`。

```text
salt = 03574109cb2b5964e52fd63d97f01bb2 13cd05440370d0378f0ba74571c26a21
K    = f0f29562b66dd69c544c7a59399ed175
```

不急着造帧，先拿录制的 AUTH 验 K：

```text
CMAC(K, hello‖challenge‖counter) = a3fb88918eada5630e44562027b9713c
录制 auth 帧 MAC                 = a3fb88918eada5630e44562027b9713c
```

对上了。同一套算法回头验抓包里那对配对帧（nonce 是 11a2/77e6 那组），算出的 K 是 `20c1fe127f2be0541d8eb3d6dafc2b35`，和 PAIR_LOG 明文里的 derived_key 一字不差。两处互证，K 和 CMAC 写法才算坐实。

功率标定只看额定帧：P_raw 148 对应 7.40 kW，比例 50 W/bit，6.50 kW 就是 130，也就是 0x0082。

## 造帧：seq 差一格都不行

维护指令 cmd 0x33，后面跟 u16le 的参数，payload 三字节。序列号取 accept 的 0x2a41，不推进。链路号在 accept 之后就是这一格，维护帧是偶发帧，只写在当前格。

```text
帧头: 504c543131 41 2a 0300 | payload: 338200 | CRC: 5eeb
整帧: 504c54313100412a03003382005eeb
```

链式 CMAC 打上一帧 accept 和本帧：

```text
CMAC(K, accept ‖ 维护帧)
   = c1fa2c7b92b318d077a3f2b4744aca5b
```

```text
flag{c1fa2c7b-92b3-18d0-77a3-f2b4744aca5b}
```

这里踩了一格：第一版 seq 用 0x2a40，落后一格，交了判错；改用 0x2a42 又超前。0x2a41 才对。

## 一键复现

```python
import json, struct, hmac, hashlib
from Crypto.Hash import CMAC
from Crypto.Cipher import AES

PSK = bytes.fromhex("1721283781bc67e2ee3257fcc4680b50d03b982a3d591203d7a1e30019d00a02")

def hkdf(ikm, salt, info, n):
    prk = hmac.new(salt, ikm, hashlib.sha256).digest()
    t = b""; out = b""; i = 1
    while len(out) < n:
        t = hmac.new(prk, t + info + bytes([i]), hashlib.sha256).digest()
        out += t; i += 1
    return out[:n]

def crc16(d):
    c = 0xFFFF
    for b in d:
        c ^= b << 8
        for _ in range(8):
            c = ((c << 1) ^ 0x1021) & 0xFFFF if c & 0x8000 else (c << 1) & 0xFFFF
    return c

def frame(t, seq, payload):
    h = b"PLT1" + bytes([t, 0]) + struct.pack("<HH", seq, len(payload)) + payload
    return h + struct.pack("<H", crc16(h))

ss = json.load(open("session.json"))
hello, chal, auth, accept = (bytes.fromhex(ss[k]) for k in ("hello", "challenge", "auth", "accept"))
nonceC, nonceS = hello[17:33], chal[10:26]
counter = struct.unpack("<H", chal[26:28])[0]

K = hkdf(PSK, nonceC + nonceS, b"plt-auth", 16)
m = CMAC.new(K, ciphermod=AES); m.update(hello + chal + struct.pack("<H", counter))
assert m.digest() == auth[10:26]          # 录制的 AUTH 对上，K 可信

f = frame(0x31, 0x2A41, bytes([0x33]) + struct.pack("<H", 130))
m = CMAC.new(K, ciphermod=AES); m.update(accept + f)
d = m.digest().hex()
print(f.hex())
print(f"flag{{{d[0:8]}-{d[8:12]}-{d[12:16]}-{d[16:20]}-{d[20:32]}}}")
```

输出：

```text
504c54313100412a03003382005eeb
flag{c1fa2c7b-92b3-18d0-77a3-f2b4744aca5b}
```

## 结果总结

PSK 从工厂调试帧明文泄露 → HKDF 派生 K → 用录制的 AUTH 双向互证 K 和 CMAC 写法 → 算功率参数、造维护帧、链式 CMAC 打 accept + 本帧。全程三个关键数字都不能错：CRC 初值 0xFFFF、counter 0x2a40、维护帧 seq 0x2a41。拿到 flag：`flag{c1fa2c7b-92b3-18d0-77a3-f2b4744aca5b}`。

{% endraw %}
