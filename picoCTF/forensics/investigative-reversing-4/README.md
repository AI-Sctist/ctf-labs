# Investigative Reversing 4

<img src="./assets/00.png" alt="Problem" width="70%">

---

Kết hợp đọc Assembly source code và C decompiler, đại khái chương trình như code C bên dưới, tập trung phân tích hàm encodeAll()

Trong Assembly source ghi rõ:

- flag là label cho một địa chỉ cụ thể trên RAM (0x00302088), lưu địa chỉ của offset local_48:
  - 00100aac _ 48 8d 45 c0 _ LEA RAX=>local_48, [RBP + -0x40]
  - 00100ab0 _ 48 89 05 d1 15 20 00 _ MOV qword ptr [flag], RAX

- flag_index là label cho một địa chỉ cụ thể trên RAM (0x00302068), lưu địa chỉ của offset local_4c, offset này lưu sẵn giá trị 0 (làm index cho flag.txt):
  - 00100abe _ 48 8d 45 bc _ LEA RAX=>local_4c, [RBP + -0x44]
  - 00100ac2 _ 48 89 05 9f 15 20 00 _ MOV qword ptr [flag_index], RAX

- fread ghi flag.txt vào local_48, có thể truy cập thông qua nhãn flag phía trên

```C
undefined8 main(void) {
  size_t sVar1;
  undefined4 local_4c;
  undefined1 local_48 [52];
  int local_14;
  FILE *local_10;

  flag = local_48;
  local_4c = 0;
  flag_index = &local_4c;
  local_10 = fopen("flag.txt", "r");
  if (local_10 == (FILE *)0x0) {
    puts("No flag found. You don\'t need to run this to solve it.");
  }

  sVar1 = fread(flag, 0x32, 1, local_10);
  local_14 = (int)sVar1;
  if (local_14 < 1) { /* WARNING: Subroutine does not return */
    puts("Invalid Flag");
    exit(0);
  }

  fclose(local_10);
  encodeAll();
}
```

---

Giải thích vì sao local_28 = 0x635f31306d657449 (c_10meiI):

- Kiến trúc CPU này là x86-64, sử dụng little endian
- Mọi object nhiều bytes (vd: integer) khi biên dịch xuống mã máy sẽ được compiler đảo thứ tự big endian -> little endian
- Chuỗi là các bytes rời rạc liên tiếp, thay vì mỗi byte phải gọi hàm ghi một lần thì tối ưu như sau:
  - Gom 8 bytes thành một số nguyên để ghi cùng lúc (do x86-64 các thanh ghi dài max 64 bits)
  - Đảo ngược byte order của số nguyên đó, để khi dịch sang mã máy, compiler lại đảo ngược byte order, chính là byte order của chuỗi muốn ghi
  - vd: 414243 (ABC) --(pre-rev)-> 434241 --(compiler)-> 414243 (ABC)

Thuật toán hàm encodeAll như sau:

- Offset local_28->local_18 là chuỗi Item01_cp.bmp\0
- Offset local_48->local_38 là chuỗi Item01.bmp\0
- Chuỗi dùng byte NULL (0x0) để đánh dấu kết thúc chuỗi
- Lần lượt thay thế số '1' trong hai chuỗi này bằng giá trị '5' -> '0', sau đó gọi hàm encodeDataInFile tới các file sau khi thay thế

<img src="./assets/01.png" alt="Problem" width="70%">

---

Tóm tắt luồng của hàm encodeDataInFile:

- Copy 0x7e3 bytes đầu
- Loop từ 0 -> 49, index không phải bội của 5 thì copy 1 byte từ file bmp gốc, index bội của 5 thì lặp i (0 -> 8):
  - Gọi hàm codedChar và lưu kết quả vào offset local_2d
  - Trích xuất được: (local_2d & 1) chính là trạng thái bit thứ i của lần lặp thứ i

```C
// Hàm codedChar vẫn giữ nguyên
byte codedChar(int param_1, byte param_2, byte param_3) {
  byte local_20;
  local_20 = param_2;

  if (param_1 != 0) {
    local_20 = (byte)((int)(char)param_2 >> ((byte)param_1 & 0x1f));
  }
  return param_3 & 0xfe | local_20 & 1;
}
```

```C
void encodeDataInFile(char *param_1,char *param_2) {
  size_t sVar1;
  char local_2e;
  char local_2d;
  int local_2c;
  FILE *local_28;
  FILE *local_20;
  int local_18;
  int local_14;
  int local_10;
  int local_c;

  local_20 = fopen(param_1,"r");
  local_28 = fopen(param_2,"a");
  if (local_20 == (FILE *)0x0) {
    puts("No output found"); /* WARNING: Subroutine does not return */
    exit(0);
  }

  sVar1 = fread(&local_2e,1,1,local_20);
  local_c = (int)sVar1;
  local_2c = 0x7e3;
  for (local_10 = 0; local_10 < local_2c; local_10 = local_10 + 1) {
    fputc((int)local_2e,local_28);
    sVar1 = fread(&local_2e,1,1,local_20);
    local_c = (int)sVar1;
  }

  for (local_14 = 0; local_14 < 0x32; local_14 = local_14 + 1) {
    if (local_14 % 5 == 0) {
      for (local_18 = 0; local_18 < 8; local_18 = local_18 + 1) {
        local_2d = codedChar(local_18,(int)*(char *)(*flag_index + flag),(int)local_2e);
        fputc((int)local_2d,local_28);
        fread(&local_2e,1,1,local_20);
      }
      *flag_index = *flag_index + 1;
    }
    else {
      fputc((int)local_2e,local_28);
      fread(&local_2e,1,1,local_20);
    }
  }

  while (local_c == 1) {
    fputc((int)local_2e,local_28);
    sVar1 = fread(&local_2e,1,1,local_20);
    local_c = (int)sVar1;
  }

  fclose(local_28);
  fclose(local_20);
}
```

---

Triển khai script khôi phục flag.txt như sau

```Python
for i in range(5, 0, -1):
    with open(f"Item0{i}_cp.bmp", "rb") as file:
        file.seek(0x7e3)
        for j in range(0x32):
            if j % 5 == 0:
                byte = 0
                for k in range(8):
                    byte += (2**k) * (file.read(1)[0] & 1)
                print(chr(byte), end="")
            else:
                file.seek(1)
```

```text
academy{N1c3_R3ver51ng_5k1115_00000000000d2ace811}
```
