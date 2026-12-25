# Invisible WORDs writeup

<img src="./assets/00.png" alt="Problem" width="70%">

---

Xem metadata của ảnh, phát hiện trong 32 bits RGBA, ảnh chỉ sử dụng 15 bits phía sau để hiển thị ảnh, 2 bytes đầu và 1 bit lẻ ở giữa không dùng tới. Đây chính là kẽ hở để giấu tin:

R: 00000000 00000000 01111100 00000000<br>
G: 00000000 00000000 00000011 11100000<br>
B: 00000000 00000000 00000000 00011111<br>
A: 00000000 00000000 00000000 00000000<br>
U: 00000000 00000000 01111111 11111111 (used bits in 32 bits)

```bash
exiftool -a -u -g1 suspicious.bmp
```

```text
Red Mask                        : 0x00007c00
Green Mask                      : 0x000003e0
Blue Mask                       : 0x0000001f
Alpha Mask                      : 0x00000000
```

---

Do bitmap này ghi RGBA bằng một 32-bit integer theo little endian, nên 4 bytes 38 67 50 4b sẽ được đưa về 4b 50 67 38 (big endian) rồi color mask. Vậy 2 bytes không dùng tới là 2 bytes phía sau theo thứ tự trong hexdump (\x50 và \x4b)

Có thể thấy chữ kí đặc trưng PK\x03\x04 của file zip 3867(504b)9552(0304)

Củng cố bằng chứng bằng cách xem biểu đồ entropy, có thể file chia làm hai phần với phần đầu có mức entropy 0.8 - 1.0, giống với entropy dữ liệu bị nén

<img src="./assets/01.png" alt="Problem" width="70%">

<img src="./assets/02.png" alt="Problem" width="70%">

---

Viết script trích xuất dữ liệu đáng nghi như sau:

- Bỏ qua 14 bytes file header và 124 bytes DIB header
- Đọc từng cụm 4 bytes, lấy 2 bytes phía sau

```python
with open("suspicious.bmp", "rb") as img, open("extracted.zip", "wb") as zip:
    img.seek(14 + 124)
    while bytes := img.read(4):
        zip.write(bytes[2:])
```

---

Do đuôi file zip có nhiều bytes rác (FF 00), xác định được byte cuối cùng của zip file nằm tại offset 0x0002967b

<img src="./assets/03.png" alt="Problem" width="70%">

Thực hiện cắt dữ liệu thật của file zip và giải nén

```bash
dd if=extracted.zip of=true_data.zip bs=1 count=169596
unzip true_data.zip
grep "academy" ZnJhbmtlbnN0ZWluLXRlc3QudHh0
```

```text
At that age I became acquainted with the celebrated academy{w0rd_d4wg_y0u_f0und_5h3113ys_m4573rp13c3_75527d56}
```
