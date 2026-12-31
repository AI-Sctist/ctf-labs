# investigation_encoded_2 writeup

<img src="./assets/00.png" alt="Problem" width="70%">

---

Bắt đầu tại hàm `_main()`, thiết lập các global rồi gọi tới hàm `encode()`:

- flag
- flag_size
- flag_index -> local_20
- buffChar = 0, remain = 7 và hàm `save()` kết hợp lại với nhau tạo thành cơ chế ghi file bằng bộ đệm 8-bit
- output -> fopen("output","w")
- badChar để check kí tự flag có hợp lệ không ([a-z], [0-9], [' '])

---

Hàm `encode()` lặp tới khi nào hết flag, khi đó nếu buffChar vẫn còn chứa kí tự sẽ gọi vòng lặp tới hàm `save(0)`, mục đích là padding zeroes đầy buffer rồi ghi

Nếu chưa hết flag:

- Tiền xử lí:
  - [' '] -> 0x85 - 0x61 = [0x24]
  - [0-9] -> [0-9] + 'K' - 0x61 = [0x1a-0x23]
  - [a-z] -> [a-z] - 0x61 = [0x00-0x19]
- Check:
  - Nếu sau tiền xử lí nằm ngoài khoảng [0x00-0x24] thì gán badChar = 1
- Hoàn vị vòng tròn (nếu không phải space)
  - Cyclic shift theo công thức (char + 0x12) % 0x24 được [0x00-0x23] -> [0x12-0x23,0x00-0x11]
  - Do SAR 0x1f luôn trả về 0x00, XOR 0x00 không làm thay đổi giá trị, nên thực chất đoạn mã này chỉ cyclic shift
- Biến đổi và ghi output:
  - Đặt K là giá trị sau khi preprocess và cyclic shift
  - x = indexTable[K * 4 : K * 4 + 4]
  - y = indexTable[(K + 1) * 4 : (K + 1) * 4 + 4]
  - Cho [x..y-1] qua `getValue()` rồi ghi `output`, tóm lại, mỗi kí tự sẽ ghi 1 chuỗi bits vào `output`

---

Phân tích hàm `getValue()`:

```c
// Đây là code tương đương đã được viết lại cho dễ hiểu, coi secret là một chuỗi bit liên tục,
// với chỉ số 0 bắt đầu từ MSB (trái) sang LSB (phải), lấy ra bit thứ n
int getValue(int n) {
    int byte_index = n / 8;               // bit n nằm ở byte nào
    int bit_index  = n % 8;               // là bit thứ mấy trong byte đó
    unsigned char b = secret[byte_index];
    return (b >> (7 - bit_index)) & 1;    // lấy đúng bit đó ra
}
```

Cơ chế ghi bằng `buffChar`:

- Cứ mỗi bit sẽ được đẩy vào buffer từ phải qua, giả sử ghi 16 bits thì thứ tự trong output là [0.1.2.3.4.5.6.7][8.9.10.11.12.13.14.15]

---

- Đầu tiên, khôi phục chuỗi bits đã được ghi
- Do ta không biết chính xác với kí tự này của flag thì chuỗi bit nào sẽ được ghi xuống, vì thế phải bruteforce đệ quy khôi phục từng kí tự

```python
indexTable = b"\x00\x00\x00\x00\x04\x00\x00\x00\x12\x00\x00\x00\x28\x00\x00\x00\x3c\x00\x00\x00\x52\x00\x00\x00\x64\x00\x00\x00\x78\x00\x00\x00\x8e\x00\x00\x00\x9e\x00\x00\x00\xb4\x00\x00\x00\xc8\x00\x00\x00\xda\x00\x00\x00\xea\x00\x00\x00\xfc\x00\x00\x00\x0e\x01\x00\x00\x1e\x01\x00\x00\x34\x01\x00\x00\x48\x01\x00\x00\x5a\x01\x00\x00\x6a\x01\x00\x00\x72\x01\x00\x00\x80\x01\x00\x00\x8c\x01\x00\x00\x9a\x01\x00\x00\xaa\x01\x00\x00\xbc\x01\x00\x00\xc8\x01\x00\x00\xd6\x01\x00\x00\xe0\x01\x00\x00\xea\x01\x00\x00\xf0\x01\x00\x00\x00\x02\x00\x00\x0a\x02\x00\x00\x16\x02\x00\x00\x22\x02\x00\x00\x30\x02\x00\x00\x34\x02\x00\x00"
secret = b"\x8b\xaa\x2e\xee\xe8\xbb\xae\x8e\xbb\xae\x3a\xee\x8e\xee\xa8\xee\xae\xe3\xaa\xe3\xae\xbb\x8b\xae\xb8\xea\xae\x2e\xba\x2e\xae\x8a\xee\xa3\xab\xa3\xbb\xbb\x8b\xbb\xb8\xae\xee\x2a\xee\x2e\x2a\xb8\xaa\x8e\xaa\x3b\xaa\x3b\xba\x8e\xa8\xeb\xa3\xa8\xaa\x28\xbb\xb8\xae\x2a\xe2\xee\x3a\xb8\x00\x00\x00\x00\x00\x04\x00\x00\x00\x12\x00\x00\x00\x28\x00\x00\x00\x3c\x00\x00\x00\x52\x00\x00\x00\x64\x00\x00\x00\x78\x00\x00\x00\x8e\x00\x00\x00\x9e\x00\x00\x00\xb4\x00\x00\x00\xc8\x00\x00\x00\xda\x00\x00\x00\xea\x00\x00\x00\xfc\x00\x00\x00\x0e\x01\x00\x00\x1e\x01\x00\x00\x34\x01\x00\x00\x48\x01\x00\x00\x5a\x01\x00\x00\x6a\x01\x00\x00\x72\x01\x00\x00\x80\x01\x00\x00\x8c\x01\x00\x00\x9a\x01\x00\x00\xaa\x01\x00\x00\xbc\x01\x00\x00\xc8\x01\x00\x00\xd6\x01\x00\x00\xe0\x01\x00\x00\xea\x01\x00\x00\xf0\x01\x00\x00\x00\x02\x00\x00\x0a\x02\x00\x00\x16\x02\x00\x00\x22\x02\x00\x00\x30\x02\x00\x00\x34\x02\x00\x00"
characters = "abcdefghijklmnopqrstuvwxyz0123456789 "

# Trích xuất ra chuỗi bits đã được ghi
enc = open("investigation-encoded-2-output", "rb").read()
enc_len = len(enc) * 8


def get_bit_n(bytes_stream, n):
    byte = n >> 3
    shift = 7 - (n & 0b00000111)
    return (bytes_stream[byte] >> shift) & 1


def get_int(id):
    return int.from_bytes(indexTable[id : id + 4], "little")


def bruteforce(id, FLAG):
    FOUND = False

    for char in characters:
        # Preprocess
        if char == " ":
            K = 0x85 - 0x61
        elif "0" <= char <= "9":
            K = ord(char) + ord("K") - 0x61
        else:
            K = ord(char) - 0x61

        # Cyclic shift
        if char != " ":
            K = (K + 0x12) % 0x24

        # Write bits
        x = get_int(K * 4)
        y = get_int((K + 1) * 4)
        for k in range(y - x):
            if id + k >= enc_len or get_bit_n(enc, id + k) != get_bit_n(secret, x + k):
                found = False
                break
        else:
            FOUND = True
            FLAG.append(char)
            bruteforce(id + (y - x), FLAG)
            FLAG.pop()

    if not FOUND:
        # Chỉ in ra khi đã đi hết file (còn dưới 8 bit đệm) và các bit đệm đều bằng 0
        if enc_len - id < 8 and all(get_bit_n(enc, p) == 0 for p in range(id, enc_len)):
            print("".join(FLAG))


if __name__ == "__main__":
    bruteforce(0, [])
```

Flag (nộp nguyên dạng): `t1m3f1i3500000000000fec69451`

---

Về hàm `login()`, nhiều khả năng là rabbit hole/dead code: dù có XREF tĩnh nhưng không có lời gọi nào nằm trên luồng thực thi chính từ main, và thân hàm cũng không chứa logic xử lý/kiểm tra `flag`
