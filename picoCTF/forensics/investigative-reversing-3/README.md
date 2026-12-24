# Investigative Reversing 3 writeup

<img src="./assets/00.png" alt="Problem" width="70%">

---

Bản này tương tự các bản trước, và một chút thay đổi

Đầu tiên, số header bytes copy thay đổi thành 0x2d3 bytes

<img src="./assets/01.png" alt="Problem" width="70%">

---

Số ký tự của flag vẫn là 50, nhưng bây giờ chỉ số local_74 từ 0 tới 99, và ở những chỉ số chẵn mới là giá trị thật của flag, chỉ số lẻ chỉ là byte của original.bmp.

```C
// Hàm này vẫn giữ nguyên
byte codedChar(int param_1,byte param_2,byte param_3) {
  byte local_20;
  local_20 = param_2;

  if (param_1 != 0) {
    local_20 = (byte)((int)(char)param_2 >> ((byte)param_1 & 0x1f));
  }
  return param_3 & 0xfe | local_20 & 1;
}
```

```C
// Flag vẫn có 50 kí tự
sVar1 = fread(local_48, 0x32, 1, local_60);
local_64 = (int)sVar1;
if (local_64 < 1) { /* WARNING: Subroutine does not return */
  puts("Invalid Flag");
  exit(0);
}

for (local_74 = 0; (int)local_74 < 100; local_74 = local_74 + 1) {
  if ((local_74 & 1) == 0) {
    for (local_70 = 0; local_70 < 8; local_70 = local_70 + 1) {
      local_7d = codedChar(local_70, (int)local_48[(int)local_74 / 2], (int)local_7e);
      fputc((int)local_7d, local_50);
      fread(&local_7e, 1, 1, local_58);
    }
  }
  else {
    fputc((int)local_7e, local_50);
    fread(&local_7e, 1, 1, local_58);
  }
}
```

---

Thuật toán đảo ngược triển khai như sau:

- Mở file encoded.bmp và bỏ qua 0x2d3 bytes đầu tiên
- Đọc 100 lần, index chẵn đọc 8 bytes, index lẻ đọc 1 byte
- 8 bytes này suy được 8 bit của flag[i] theo thứ tự LSB-first
- Gom lại thành byte
- Got you flag

```python
with open("investigative-reversing-3-encoded.bmp", "rb") as file:
    file.seek(0x2d3)

    for i in range(100):
        if i % 2 == 0:
            byte = 0
            for j in range(8):
                byte += (2**j) * (file.read(1)[0] & 1)
            print(chr(byte), end="")
        else:
            file.read(1)  # Đọc để giữ con trỏ file
```

```text
academy{4n0th3r_L5b_pr0bl3m_0000000000000e6c40904}
```
