# Investigative Reversing 2 writeup

<img src="./assets/00.png" alt="Problem" width="70%">

---

Đọc lướt phần đầu, ánh xạ nhanh giữa các phần code C decompiler và raw Assembly code

<img src="./assets/01.png" alt="Problem" width="70%">

---

Phần này lặp 2000 lần: lấy 1 byte từ original.bmp nối byte đó vào đuôi encoded.bmp (thông qua offset local_7e). Hàm fread trả về 4 byte là số lượng object đọc thành công, lưu vào offset local_7c tới local_79. Kết quả: copy 2000 bytes đầu từ original.bmp sang encoded.bmp

<img src="./assets/02.png" alt="Problem" width="70%">

---

Phần này lưu 50 bytes từ flag.txt vào offset local_48 tới local_17, và kiểm tra có đọc thành công không

<img src="./assets/03.png" alt="Problem" width="70%">

---

Phần này duyệt qua 50 bytes của flag, mỗi byte thì lặp lại 8 lần việc: lấy kết quả từ codedChar rồi fputc vào encoded.bmp, đồng thời đọc một byte từ original.bmp. Hướng đi tiếp theo: phân tích hàm codedChar để viết toán đảo ngược

Lưu ý: fputc mặc định tự động cắt bits thừa, chỉ giữ lại byte thấp nhất để ghi

```C
for (local_74 = 0; local_74 < 0x32; local_74 = local_74 + 1) {
    for (local_70 = 0; local_70 < 8; local_70 = local_70 + 1) {
        local_7d = codedChar(local_70, (int)(char)(local_48[local_74] + -5), (int)local_7e);
        fputc((int)local_7d, local_50);
        fread(&local_7e, 1, 1, local_58);
    }
}
```

<img src="./assets/04.png" alt="Problem" width="70%">

---

Hàm codedChar nhận các tham số:

- param_1: local_70
- param_2: (int)(char)(local_48[local_74] + -5)
- param_3: (int)local_7e

Xét lần gọi thứ j (0 -> 7):

- param_1: j
- param_2: local_48[local_74] - 5
- param_3: local_7e
- return: (param_3 & 0xfe) | ((param_2 >> j) & 1)

Do 0xfe = 11111110 nên:

- (param_3 & 0xfe) có dạng xxxxxxx0
- ((param_2 >> j) & 1) có dạng 0000000y
- return có dạng xxxxxxxy

Do đó codedChar & 1 cho biết trạng thái on hay off của bit thứ j của (flag[i] - 5)

```C
byte codedChar(int param_1, byte param_2, byte param_3)
{
  byte local_20;
  local_20 = param_2;
  if (param_1 != 0) {
    local_20 = (byte)((int)(char)param_2 >> ((byte)param_1 & 0x1f));
  }
  return param_3 & 0xfe | local_20 & 1;
}
```

<img src="./assets/05.png" alt="Problem" width="70%">

---

Phần này là copy các byte cuối cùng của original.bmp sang encoded.bmp

<img src="./assets/06.png" alt="Problem" width="70%">

---

Thuật toán đảo ngược triển khai như sau:

- Mở file encoded.bmp và bỏ qua 2000 bytes đầu tiên
- Đọc 50 lần, mỗi lần 8 bytes
- 8 bytes này suy được 8 bit của (flag[i] - 5) theo thứ tự LSB-first
- Gom lại thành byte rồi cộng thêm 5
- Got you flag

```python
with open("investigative-reversing-2-encoded.bmp", "rb") as file:
    file.seek(2000)

    for i in range(50):
        byte = 0
        for j in range(8):
            byte += (2**j) * (file.read(1)[0] & 1)

        print(chr(byte + 5), end="")
```

```text
academy{n3xt_0n30000000000000000000000000c4bf77ad}
```
