# Investigative Reversing 1 writeup

<img src="./assets/00.png" alt="Problem" width="70%">

Tương tự version 0, có trailer data (các mảnh flag đã bị biến đổi) ở 3 file ảnh

```bash
xxd investigative-reversing-1-mystery.png | tail -n 3
xxd investigative-reversing-2-mystery1.png | tail -n 3
xxd investigative-reversing-3-mystery1.png | tail -n 3
```

```text
0001e860: ed5a 9d38 d01f 5600 0000 0049 454e 44ae  .Z.8..V....IEND.
0001e870: 4260 8265 797b 416e 315f 6336 3661 6633  B`.ey{An1_c66af3
0001e880: 3362 7d
```

```text
0001e850: 8220 0882 2008 8220 6417 ffef fffd 7f5e  . .. .. d......^
0001e860: ed5a 9d38 d01f 5600 0000 0049 454e 44ae  .Z.8..V....IEND.
0001e870: 4260 8276 68                             B`.vh
```

```text
0001e850: 8220 0882 2008 8220 6417 ffef fffd 7f5e  . .. .. d......^
0001e860: ed5a 9d38 d01f 5600 0000 0049 454e 44ae  .Z.8..V....IEND.
0001e870: 4260 8263 616d 3074 6861 5f              B`.cam0tha_
```

Lưu ý, code C chỉ là pseudocode do Ghidra dựng để dev đoán ý đồ code assembly dễ hơn, phải kết hợp đối chiếu với mã Assembly gốc để kiểm chứng. Ghidra hiển thị local_N thay cho [RSP + -0xN] (offset -0xN theo mốc RSP)

Do header hàm có PUSH RBP nên tốn 8 byte stack cho RBP, vậy offset theo RBP sẽ ít hơn 8 byte so với tên local_N, tức là local_N = [RBP + -(0xN - 0x08)]. Lưu ý: vị trí tương đối giữa các offset vẫn giữ nguyên

Đoạn này LEA addr của DAT_00102008 (chứa string 'r') vào thanh RSI, LEA addr của s_flag.txt_0010200a (chứa string 'flag.txt') vào thanh RDI. Hàm fopen mặc định nhận 2 tham số là thanh RDI là địa chỉ chứa tên file, RSI là địa chỉ chứa mode, ghi (RETURN) địa chỉ file vào thanh RAX. Sau đó MOV dữ liệu từ thanh RAX vào local_58

<img src="./assets/01.png" alt="Problem" width="70%">

Tương tự đoạn trên, ghi địa chỉ file mystery.png vào local_50

<img src="./assets/02.png" alt="Problem" width="70%">

Tương tự ghi địa chỉ file mystery2.png vào local_48

<img src="./assets/03.png" alt="Problem" width="70%">

Tương tự ghi địa chỉ file mystery3.png vào local_40

<img src="./assets/04.png" alt="Problem" width="70%">

Phần này tương ứng với hai hàm check

<img src="./assets/05.png" alt="Problem" width="70%">

Tóm tắt luồng: Thiết lập (ghi) các giá trị vào các thanh để fread sử dụng, cuối cùng ghi 26 byte dữ liệu từ file flag.txt: local_38 -> local_1f

<img src="./assets/06.png" alt="Problem" width="70%">

Trong pseudocode C bạn sẽ thấy, không có local_38[4] và local_38[5], và không thấy khởi tạo giá trị cho local_33 và local_34 mà đã sử dụng. Thì local_34 là local_38[4], local_33 là local_38[5] dựa theo vị trí tương đối trên stack (-0x38 + 4 = -0x34, -0x38 + 5 = -0x33)

Okay bây giờ sẽ đặt mốc flag[0] tại local_38. Kết hợp soi mã decompiler và check assembly source, sau đây là qui trình biến đổi của chương trình:

- flag[0] + 0x15 -> mystery2
- flag[1] -> mystery3
- flag[2] -> mystery3
- flag[3] + 0x01 \* 4 -> mystery2
- flag[4] -> mystery1
- flag[5] -> mystery3
- flag[6..9] -> mystery1
- flag[10..14] -> mystery3
- flag[15..25] -> mystery1

Viết thuật toán đảo ngược để trích ra cờ (gen by Gemini)

```python
def read_tail(filename, num_bytes):
    with open(filename, "rb") as f:
        f.seek(-num_bytes, 2)  # Di chuyển con trỏ đến cuối file lùi lại num_bytes
        return f.read(num_bytes)

# 1. Đọc đúng số byte đã bị ghi nối vào cuối mỗi file PNG
m1 = read_tail("investigative-reversing-1-mystery.png", 16)   # Chứa: flag[4], flag[6..9], flag[15..25]
m2 = read_tail("investigative-reversing-1-mystery2.png", 2)   # Chứa: flag[0] + 0x15, flag[3] + 4
m3 = read_tail("investigative-reversing-1-mystery3.png", 8)   # Chứa: flag[1], flag[2], flag[5], flag[10..14]

# 2. Khởi tạo mảng chứa 26 byte của flag
flag = [0] * 26

# 3. Đảo ngược từ mystery2.png (lấy & 0xFF để mô phỏng tràn số 8-bit của kiểu char)
flag[0] = (m2[0] - 0x15) & 0xFF
flag[3] = (m2[1] - 4) & 0xFF

# 4. Đảo ngược từ mystery3.png
flag[1] = m3[0]
flag[2] = m3[1]
flag[5] = m3[2]
for i in range(5):
    flag[10 + i] = m3[3 + i]

# 5. Đảo ngược từ mystery.png
flag[4] = m1[0]
for i in range(4):
    flag[6 + i] = m1[1 + i]
for i in range(11):
    flag[15 + i] = m1[5 + i]

# 6. Chuyển sang chuỗi ký tự và in ra
print("Flag:", bytes(flag).decode("utf-8", errors="replace"))
```

```text
Flag: academy{An0tha_1_c66af33b}
```
