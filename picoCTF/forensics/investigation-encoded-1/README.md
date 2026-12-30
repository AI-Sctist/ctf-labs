# investigation_encoded_1 writeup

<img src="./assets/00.png" alt="Problem" width="70%">

---

Bắt đầu tại hàm `_main()`, thiết lập các global rồi gọi tới hàm `encode()`:

- flag
- flag_size
- flag_index -> local_20
- buffChar = 0, remain = 7 và hàm `save()` kết hợp lại với nhau tạo thành cơ chế ghi file bằng bộ đệm 8-bit
- output -> fopen("output","w")

---

Hàm `encode()` lặp tới khi nào hết flag, khi đó nếu buffChar vẫn còn chứa kí tự sẽ gọi vòng lặp tới hàm `save(0)`, mục đích là padding zeroes đầy buffer rồi ghi

Nếu chưa hết flag:

- Đọc một kí tự của flag, kiểm tra bằng `isValid(): [a-z][A-Z][' '] -> True else False`
- Chuyển đổi `[A-Z] -> [a-z], [' '] -> ['{']` và lưu vào local_15
- Biển đổi:
  - Đặt K = local_15 - 0x61, tương đương: **[a-z] => [0-25]**
  - Đặt x = matrix[(K * 8 + 4)..(K * 8 + 7)]
  - Đặt i = matrix[(K * 8)..(K * 8 + 3)]
  - Cho từng giá trị từ x -> x + i - 1 qua hàm `getValue()`, rồi ghi vào `output`
  - Ý nghĩa:
    - Mảng matrix chia thành cụm 8, trong cụm thứ K, x là matrix[K][4], i là matrix[K][0]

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

Kết hợp với hàm `save()`, tổng thể logic mã hóa trong `encode()` là:

- Với mỗi kí tự trong flag, dịch nó sang index K [0-25]
- Lấy i bit liên tiếp tính từ bit thứ x của secret, ghi theo cơ chế buffer, giả sử ghi 16 bits thì thứ tự trong output là [0.1.2.3.4.5.6.7][8.9.10.11.12.13.14.15]
- Tức là, mỗi kí tự sẽ lấy được hai giá trị x và i từ matrix, từ đó lấy được một chuỗi bits liên tiếp từ secret
- Tóm lại, tương ứng với mỗi kí tự sẽ có một chuỗi bit tương ứng được ghi vào `output`

---

- Đầu tiên, khôi phục chuỗi bits đã được ghi
- Do ta không biết chính xác với kí tự này của flag thì chuỗi bit nào sẽ được ghi xuống, vì thế phải bruteforce đệ quy khôi phục từng kí tự

```python
# Lấy ở global variable
matrix = b"\x08\x00\x00\x00\x00\x00\x00\x00\x0c\x00\x00\x00\x08\x00\x00\x00\x0e\x00\x00\x00\x14\x00\x00\x00\x0a\x00\x00\x00\x22\x00\x00\x00\x04\x00\x00\x00\x2c\x00\x00\x00\x0c\x00\x00\x00\x30\x00\x00\x00\x0c\x00\x00\x00\x3c\x00\x00\x00\x0a\x00\x00\x00\x48\x00\x00\x00\x06\x00\x00\x00\x52\x00\x00\x00\x10\x00\x00\x00\x58\x00\x00\x00\x0c\x00\x00\x00\x68\x00\x00\x00\x0c\x00\x00\x00\x74\x00\x00\x00\x0a\x00\x00\x00\x80\x00\x00\x00\x08\x00\x00\x00\x8a\x00\x00\x00\x0e\x00\x00\x00\x92\x00\x00\x00\x0e\x00\x00\x00\xa0\x00\x00\x00\x10\x00\x00\x00\xae\x00\x00\x00\x0a\x00\x00\x00\xbe\x00\x00\x00\x08\x00\x00\x00\xc8\x00\x00\x00\x06\x00\x00\x00\xd0\x00\x00\x00\x0a\x00\x00\x00\xd6\x00\x00\x00\x0c\x00\x00\x00\xe0\x00\x00\x00\x0c\x00\x00\x00\xec\x00\x00\x00\x0e\x00\x00\x00\xf8\x00\x00\x00\x10\x00\x00\x00\x06\x01\x00\x00\x0e\x00\x00\x00\x16\x01\x00\x00\x04\x00\x00\x00\x24\x01\x00\x00"
secret = b"\xb8\xea\x8e\xba\x3a\x88\xae\x8e\xe8\xaa\x28\xbb\xb8\xeb\x8b\xa8\xee\x3a\x3b\xb8\xbb\xa3\xba\xe2\xe8\xa8\xe2\xb8\xab\x8b\xb8\xea\xe3\xae\xe3\xba\x80"
characters = "abcdefghijklmnopqrstuvwxyz{"

# Trích xuất ra chuỗi bits đã được ghi
enc = open("investigation-encoded-1-output", "rb").read()
enc_len = len(enc) * 8


def get_bit_n(bytes_stream, n):
    byte = n >> 3
    shift = 7 - (n & 0b00000111)
    return (bytes_stream[byte] >> shift) & 1


def bruteforce(id, FLAG):
    FOUND = False

    for char in characters:
        K = ord(char) - 0x61
        x = int.from_bytes(matrix[K * 8 + 4 : K * 8 + 8], "little")
        i = int.from_bytes(matrix[K * 8 : K * 8 + 4], "little")

        found = True
        for k in range(i):
            if id + k >= enc_len or get_bit_n(enc, id + k) != get_bit_n(secret, x + k):
                found = False
                break

        if found:
            FOUND = True
            FLAG.append(char if char != "{" else " ")
            bruteforce(id + i, FLAG)
            FLAG.pop()

    if not FOUND:
        # Chỉ in ra khi đã đi hết file (còn dưới 8 bit đệm) và các bit đệm đều bằng 0
        if enc_len - id < 8 and all(get_bit_n(enc, p) == 0 for p in range(id, enc_len)):
            print("".join(FLAG))


if __name__ == "__main__":
    bruteforce(0, [])
```

Flag (nộp nguyên dạng): `encodedgbmgaagodh`
