# Very very very hidden writeup

<img src="./assets/00.png" alt="Problem" width="70%">

---

Thử lọc theo protocols, phát hiện một vài gói tin HTTP lạ yêu cầu tải ảnh từ server: duck.png và evil_duck.png

<img src="./assets/01.png" alt="Problem" width="70%">

Tải ảnh về

```text
File > Export Objects > HTTP
```

---

Thử mở ảnh lên xem thấy hai ảnh có vẻ giống hệt nhau. Thế nhưng dung lượng của evil_duck.png lại gấp đôi duck.png, có khả năng evil_duck.png là ảnh giấu tin, còn duck.png là ảnh gốc

Dùng Kaitai Web IDE phân tích binary structure: https://ide.kaitai.io/

Tóm tắt nhanh:

- duck.png có 79 chunk IDAT, 1 chunk iTXt, 1 chunk iCCP, 1 chunk IEND
- evil_duck.png có 29 chunk IDAT, 1 chunk iCCP, 1 chunk paDx, 1 chunk IEND
- các chunk iTXt, iCCP, paDx, và IEND đều chuẩn

Do hai ảnh này trông có vẻ giống nhau nhưng lại có kích thước gấp đôi nhau, chắc chắn phải có điểm bất thường ở đâu đó. Tuy nhiên các chunk sai khác đều không có gì bất thường và dung lượng sai khác không đáng kể

Vậy giả thiết hợp lí nhất lúc này là: thực chất hai bức ảnh kia không hề giống hệt nhau, mà mỗi pixels bị thay đổi một lượng đủ nhỏ để mắt người không phân biệt được

Định dạng PNG nén ảnh lossless, những điểm ảnh giống nhau sẽ được gom lại, việc giấu tin vào đã làm chúng không giống nhau nữa, khiến cho dung lượng nén của ảnh giấu tin phình to hơn so với ảnh gốc

<img src="./assets/02.png" alt="Problem" width="70%">

---

Xác định kích thước và số kênh màu sử dụng

```bash
exiftool duck.png | grep -E "^Bit Depth|^Color Type|^Image Width|^Image Height"
```

```text
Image Width                     : 1223
Image Height                    : 812
Bit Depth                       : 8
Color Type                      : RGB
```

Viết script so sánh các pixels giữa hai ảnh. Ban đầu tôi hiển thị dạng dec, nhưng khi dùng AI để nhận diện điểm bất thường thì phát hiện các kênh màu giữa hai ảnh lệch nhau đúng 1 nibble (4 bit thấp / 1 chữ số hex cuối)

```python
from PIL import Image

WIDTH = 1223
HEIGHT = 812
LOOP = 10

with Image.open("duck.png") as origin_img, Image.open("evil_duck.png") as stego_img:
    # Convert để lấy RGB
    origin = origin_img.convert("RGB").load()
    stego = stego_img.convert("RGB").load()

    # Order (trái -> phải), (trên -> dưới)
    for y in range(HEIGHT):
        for x in range(WIDTH):
            r1, g1, b1 = origin[x, y]  # type: ignore
            r2, g2, b2 = stego[x, y]  # type: ignore

            print(
                f"At ({x:02x}, {y:02x}):",
                f"ORIGIN ({r1:02x}, {g1:02x}, {b1:02x})",
                f"STEGO ({r2:02x}, {g2:02x}, {b2:02x})",
            )

            LOOP -= 1
            if LOOP == 0:
                exit(0)
```

```text
At (00, 00): ORIGIN (be, f6, fd) STEGO (b9, f4, f2)
At (01, 00): ORIGIN (bf, f6, fc) STEGO (b3, ff, f6)
At (02, 00): ORIGIN (c0, f7, fd) STEGO (c4, f5, f7)
At (03, 00): ORIGIN (c1, f7, fe) STEGO (c9, f4, f7)
At (04, 00): ORIGIN (bf, f8, fd) STEGO (b7, f0, f2)
At (05, 00): ORIGIN (bf, f9, fe) STEGO (b1, fd, f3)
At (06, 00): ORIGIN (c1, f9, fd) STEGO (c0, f0, f2)
At (07, 00): ORIGIN (c1, f9, fd) STEGO (cd, f2, f2)
At (08, 00): ORIGIN (c1, f9, fd) STEGO (c3, f6, f6)
At (09, 00): ORIGIN (c1, f9, fd) STEGO (c8, fc, f6)
```

---

Hint 3a: The payload is in the pixel values, and it is not one bit per channel. Each hidden byte is spelled by the low four bits of two of the three colour channels of a single pixel, one byte per pixel. Automated stego sweeps look for whole bit planes across a whole image and will not present this as text.

Tóm tắt: Mỗi byte dữ liệu ẩn được tạo thành từ 4 bit thấp của 2 trong 3 kênh màu thuộc cùng một điểm ảnh — tức là một byte cho mỗi điểm ảnh. Viết script bruteforce 6 trường hợp

```python
from PIL import Image

WIDTH = 1223
HEIGHT = 812

# Sinh 6 trường hợp
CASES = []
for i in range(3):
    for j in range(3):
        if i != j:
            CASES.append((i, j))

# List chứa kết quả
HIDDEN = [[] for _ in range(len(CASES))]

with Image.open("evil_duck.png") as stego_img:
    # Convert để lấy RGB
    stego = stego_img.convert("RGB").load()

    # Order (trái -> phải), (trên -> dưới)
    for y in range(HEIGHT):
        for x in range(WIDTH):
            for i in range(len(CASES)):
                HIDDEN[i].append(
                    chr(
                        ((stego[x, y][CASES[i][0]] & 0x0F) << 4)  # type: ignore
                        | (stego[x, y][CASES[i][1]] & 0x0F)  # type: ignore
                    )
                )

for i, res in enumerate(HIDDEN):
    print(f"Case {CASES[i]}:")
    print("".join(res[:100]))
    print("-----------------")
```

```text
Case (0, 1):
?EpÒ61òZÅ3PMP{ÃYÓäNÔõÄÕN3?©Þwª*¥T¶8=Ó´âN0MÀ2ù/;\n
                                                 íÙ3´µ©Å@à^¹ô9oE¨M
-----------------
Case (0, 2):
6GrÒ66vòPÆ6RCRuÇW×çBÕöÇÔF66¦Öv£#¥U´30×·çF2CÂ2õ$5UdäÔ5·´¢ÃCåU´öu5dG¢E
-----------------
Case (1, 0):
IóTIÑ-cÈwàAH/Ø¥A\à3Ô·<=NQÑäM_Lé]ä3óAíwÙª¢ZEkÓ¨I=K.äxÔ
                                                     #ò³ÅæÀÞX3ñKè[\XñåHO÷öTÔY
-----------------
Case (1, 2):
BöWGÓ"fÆvâGG"Ð BVæ6Óµ77GVÖâEVGâTæ6öFævÕ££UEdÐ B7G'ævÓ"ôµÅäÅÔT5õGäTSWóåDFõôWÕT
-----------------
Case (2, 0):
)cty'1 -chcg qpx!l`c%4%W|u}~aa$]oq|)MdccajmgY:2ZUK)}{~idh1#4,#_BSUFPNH!MSQ{HK*<4x^1UHKoWSFt*TI
-----------------
Case (2, 1):
$out = "flag.txt"
$enc = [system.Text.Encoding]::UTF8
$string1 = "YO[\N\ME(IS_tNE)50uP?^DId_YOu(]E
-----------------
```

---

Kết luận, dữ liệu được giấu bằng case cuối cùng, thực hiện điều chỉnh slicing để cắt ra hidden data hoàn chỉnh như sau

```text
$out = "flag.txt"
$enc = [system.Text.Encoding]::UTF8
$string1 = "YO[\N\ME(IS_tNE)50uP?^DId_YOu(]E@t*mY_3RD()B2g3l?"
$string2 = "8,:8+14>Fx0l+$*KjVD>[o*.;+1|*[n&2G^201l&,Mv+_'T_B"

$data1 = $enc.GetBytes($string1)
$bytes = $enc.GetBytes($string2)

for($i=0; $i -lt $bytes.count ; $i++)
{
    $bytes[$i] = $bytes[$i] -bxor $data1[$i]
}
[System.IO.File]::WriteAllBytes("$out", $bytes)
```

Đây là một script PowerShell, thực hiện phép XOR từng byte giữa $string1 và $string2 rồi ghi kết quả ra flag.txt, dưới đây là đoạn mã tương đương

```python
s1 = "YO[\\N\\ME(IS_tNE)50uP?^DId_YOu(]E@t*mY_3RD()B2g3l?"
s2 = "8,:8+14>Fx0l+$*KjVD>[o*.;+1|*[n&2G^201l&,Mv+_'T_B"

print("".join(chr(ord(a) ^ ord(b)) for a, b in zip(s1, s2)))
```

---

Cờ

```text
academy{n1c3_job_f1nd1ng_th3_s3cr3t_in_the_im@g3}
```
