---
title: "[长城杯 2022] 办公室爱情：Word 隐藏文字 → wbStego → PPT 彩虹七进制"
date: 2026-12-08 16:37:00 +0800
categories: [CTF竞赛]
tags: [长城杯, MISC, wbStego, PPT隐写, 彩虹密码]
---

一道 MISC 综合题，三段密码层层套：Word 隐藏文字拿两段、wbStego4.3 提取 PDF 隐写拿第三段、解开 PPT 后按图片中心像素颜色转七进制拿到 flag。`flag{10ve_exCe1_!!!}`。
![image-20261208163327-6frug4j](https://toxic1-sudo.github.io/assets/posts/changchengbei-2022-office-love/image-20261208163327-6frug4j.png)
解压得到
- 第一步：打开沃德，打开隐藏文字，字体改色，发现` password1:True_lOve_``password12:i2_supReMe `
- 第二步：尝试解压皮皮特的外套失败，回看描述，用wbStego4.3（这软件我专门弄了个win7虚拟机跑的才正常一点）提取皮迪符.pdf中的隐写内容成功`this_is_pAssw0rd@!`![888d0ead06](https://www.nssctf.cn/files/2026/2/10/888d0ead06.jpg)![490e392059](https://www.nssctf.cn/files/2026/2/10/490e392059.jpg)
- 用以上解开ppt发现每页都有一些色彩图片，总共7色，分析为彩虹密码写脚本提取
## EXP
- 具体攻击代码```from pptx import Presentation
from pptx.enum.shapes import MSO_SHAPE_TYPE
from PIL import Image
import io

def get_hex_from_image(image_blob):
    image = Image.open(io.BytesIO(image_blob))
    image = image.convert('RGB')
    width, height = image.size
    r, g, b = image.getpixel((width // 2, height // 2))
    return "{:02X}{:02X}{:02X}".format(r, g, b)

color_map = {
    "FF0000": "0",  # 红
    "FFA500": "1",  # 橙
    "FFFF00": "2",  # 黄
    "00FF00": "3",  # 绿
    "01E1FE": "4",  # 青
    "0000FF": "5",  # 蓝
    "8B00FF": "6",  # 紫
    "FFFFFF": " "   # 白 (分割符)
}

prs = Presentation('皮皮特.pptx')
full_sequence = ""
print("开始识别图片颜色...")
for i, slide in enumerate(prs.slides):
    found_color = None

    # 遍历幻灯片里的所有形状，寻找图片
    for shape in slide.shapes:
        if shape.shape_type == MSO_SHAPE_TYPE.PICTURE:
            # 提取图片并获取颜色
            hex_color = get_hex_from_image(shape.image.blob)
            found_color = hex_color
            break

    if found_color:
        # 匹配最接近的颜色
        digit = color_map.get(found_color, None)
        full_sequence += digit

print(f"\n提取到的序列: {full_sequence}")

clean_seq = full_sequence.replace("?", "")
flag = "".join([chr(int(p, 7)) for p in clean_seq.split()])
print("-" * 20)
print(f"解密成功！Flag 为: {flag}")
print("-" * 20)

```
  ```
from pptx import Presentation
from pptx.enum.shapes import MSO_SHAPE_TYPE
from PIL import Image
import io

def get_hex_from_image(image_blob):
    image = Image.open(io.BytesIO(image_blob))
    image = image.convert('RGB')
    width, height = image.size
    r, g, b = image.getpixel((width // 2, height // 2))
    return "{:02X}{:02X}{:02X}".format(r, g, b)

color_map = {
    "FF0000": "0",  # 红
    "FFA500": "1",  # 橙
    "FFFF00": "2",  # 黄
    "00FF00": "3",  # 绿
    "01E1FE": "4",  # 青
    "0000FF": "5",  # 蓝
    "8B00FF": "6",  # 紫
    "FFFFFF": " "   # 白 (分割符)
}

prs = Presentation('皮皮特.pptx')
full_sequence = ""
print("开始识别图片颜色...")
for i, slide in enumerate(prs.slides):
    found_color = None

    # 遍历幻灯片里的所有形状，寻找图片
    for shape in slide.shapes:
        if shape.shape_type == MSO_SHAPE_TYPE.PICTURE:
            # 提取图片并获取颜色
            hex_color = get_hex_from_image(shape.image.blob)
            found_color = hex_color
            break

    if found_color:
        # 匹配最接近的颜色
        digit = color_map.get(found_color, None)
        full_sequence += digit

print(f"\n提取到的序列: {full_sequence}")

clean_seq = full_sequence.replace("?", "")
flag = "".join([chr(int(p, 7)) for p in clean_seq.split()])
print("-" * 20)
print(f"解密成功！Flag 为: {flag}")
print("-" * 20)

  ```
## 总结
![image-20261208163451-qu6wvnj](https://toxic1-sudo.github.io/assets/posts/changchengbei-2022-office-love/image-20261208163451-qu6wvnj.png)
flag{10ve_exCe1_!!!}
