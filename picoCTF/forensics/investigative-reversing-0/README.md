# Investigative Reversing 0 writeup

<img src="./assets/00.png" alt="Problem" width="70%">

Xác định kiểu file, metadata, tìm string flag

```bash
file investigative-reversing-0-mystery
exiftool investigative-reversing-0-mystery.png
```

```text
investigative-reversing-0-mystery: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 3.2.0, BuildID[sha1]=34b772a4f30594e2f30ac431c72667c3e10fa3e9, not stripped
```

```text
ExifTool Version Number         : 13.55
File Name                       : investigative-reversing-0-mystery.png
Directory                       : .
File Size                       : 125 kB
File Modification Date/Time     : 2026:11:25 10:18:38+07:00
File Access Date/Time           : 2026:12:18 15:59:42+07:00
File Inode Change Date/Time     : 2026:12:18 15:59:42+07:00
File Permissions                : -rw-r--r--
File Type                       : PNG
File Type Extension             : png
MIME Type                       : image/png
Image Width                     : 1411
Image Height                    : 648
Bit Depth                       : 8
Color Type                      : RGB
Compression                     : Deflate/Inflate
Filter                          : Adaptive
Interlace                       : Noninterlaced
SRGB Rendering                  : Perceptual
Gamma                           : 2.2
Pixels Per Unit X               : 5669
Pixels Per Unit Y               : 5669
Pixel Units                     : meters
Warning                         : [minor] Trailer data after PNG IEND chunk
Image Size                      : 1411x648
Megapixels                      : 0.914
```

Phát hiện có trailer data sau chunk IEND, đọc trực tiếp byte của ảnh, kiểm tra cấu trúc PNG

```bash
xxd investigative-reversing-0-mystery.png | head
xxd investigative-reversing-0-mystery.png | tail
pngcheck -v investigative-reversing-0-mystery.png
```

```text
00000000: 8950 4e47 0d0a 1a0a 0000 000d 4948 4452  .PNG........IHDR
00000010: 0000 0583 0000 0288 0802 0000 00ad f072  ...............r
00000020: 9900 0000 0173 5247 4200 aece 1ce9 0000  .....sRGB.......
00000030: 0004 6741 4d41 0000 b18f 0bfc 6105 0000  ..gAMA......a...
00000040: 0009 7048 5973 0000 1625 0000 1625 0149  ..pHYs...%...%.I
00000050: 5224 f000 00ff a549 4441 5478 5eec dd79  R$.....IDATx^..y
00000060: 5c15 d5ff 3ff0 b897 e5b2 cabe 08c8 e276  \...?..........v
00000070: dd71 474d 2573 c11d 3315 9714 9712 b7c2  .qGM%s..3.......
00000080: 1d2d 2d97 c4ac 44d3 4473 c135 d34c b252  .--...D.Ds.5.L.R
00000090: 2a35 2c49 dc71 a928 b76b 6eb8 8320 8282  *5,I.q.(.kn.. ..
```

```text
0001e7f0: 8220 0882 2008 8220 0882 2064 1f32 1221  . .. .. .. d.2.!
0001e800: 0882 2008 8220 0882 2008 42f6 2123 1182  .. .. .. .B.!#..
0001e810: 2008 8220 0882 2008 8220 641f 3212 2108   .. .. .. d.2.!.
0001e820: 8220 0882 2008 8220 0842 f621 2311 8220  . .. .. .B.!#..
0001e830: 0882 2008 8220 0882 2064 1f32 1221 0882  .. .. .. d.2.!..
0001e840: 2008 8220 0882 2008 42f6 2123 1182 2008   .. .. .B.!#.. .
0001e850: 8220 0882 2008 8220 6417 ffef fffd 7f5e  . .. .. d......^
0001e860: ed5a 9d38 d01f 5600 0000 0049 454e 44ae  .Z.8..V....IEND.
0001e870: 4260 8261 6361 6465 6d7e 806b 357a 7369  B`.academ~.k5zsi
0001e880: 6436 715f 6233 3162 6263 6332 7d         d6q_b31bbcc2}
```

```text
zlib warning:  different version (expected 1.3.1, using 1.3.2)

File: investigative-reversing-0-mystery.png (125069 bytes)
  chunk IHDR at offset 0x0000c, length 13
    1411 x 648 image, 24-bit RGB, non-interlaced
  chunk sRGB at offset 0x00025, length 1
    rendering intent = perceptual
  chunk gAMA at offset 0x00032, length 4: 0.45455
  chunk pHYs at offset 0x00042, length 9: 5669x5669 pixels/meter (144 dpi)
  chunk IDAT at offset 0x00057, length 65445
    zlib: deflated, 32K window, fast compression
  chunk IDAT at offset 0x10008, length 59479
  chunk IEND at offset 0x1e86b, length 0
  additional data after IEND chunk
ERRORS DETECTED in investigative-reversing-0-mystery.png
```

Có vẻ như cấu trúc của PNG này bình thường, và có một đoạn trailer, có vẻ là flag bị biến đổi bằng một thuật toán nào đó. Dịch ngược file nhị phân thành C

```text
Ghidra > New Project > Import file > Analyze > Export Program (chọn type C/C++)
```

<img src="./assets/01.png" alt="Problem" width="70%">

Hàm main hoạt động như sau, lấy 26 byte trong file flag.txt, biến đổi qua vài phép toán, và nối vào đuôi vào file mystery.png. Phép toán biến đổi như sau:

- 6 byte đầu giữ nguyên
- 9 byte sau tăng thêm 5 đơn vị
- 1 byte tiếp giảm 3 đơn vị
- 10 byte cuối giữ nguyên

```c
void main(void)
{
  FILE *__stream;
  FILE *__stream_00;
  size_t sVar1;
  long in_FS_OFFSET;
  int local_54;
  int local_50;
  char local_38 [4];
  char local_34;
  char local_33;
  char local_29;
  long local_10;

  local_10 = *(long *)(in_FS_OFFSET + 0x28);
  __stream = fopen("flag.txt","r");
  __stream_00 = fopen("mystery.png","a");

  if (__stream == (FILE *)0x0) {
    puts("No flag found. You don\'t need to run this to solve it.");
  }
  if (__stream_00 == (FILE *)0x0) {
    puts("mystery.png is missing");
  }

  sVar1 = fread(local_38,0x1a,1,__stream);
  if ((int)sVar1 < 1) { /* WARNING: Subroutine does not return */
    exit(0);
  }

  puts("at insert");
  fputc((int)local_38[0],__stream_00);
  fputc((int)local_38[1],__stream_00);
  fputc((int)local_38[2],__stream_00);
  fputc((int)local_38[3],__stream_00);
  fputc((int)local_34,__stream_00);
  fputc((int)local_33,__stream_00);
  for (local_54 = 6; local_54 < 0xf; local_54 = local_54 + 1) {
    fputc((int)(char)(local_38[local_54] + '\x05'),__stream_00);
  }
  fputc((int)(char)(local_29 + -3),__stream_00);
  for (local_50 = 0x10; local_50 < 0x1a; local_50 = local_50 + 1) {
    fputc((int)local_38[local_50],__stream_00);
  }

  fclose(__stream_00);
  fclose(__stream);

  if (local_10 != *(long *)(in_FS_OFFSET + 0x28)) { /* WARNING: Subroutine does not return */
    __stack_chk_fail();
  }
}
```

Nhắc lại là: lấy 26 bytes trong flag.txt, biến đổi và nối vào đuôi mystery.png. Nhìn lại file investigative-reversing-0-mystery.png ban đầu thì rõ ràng là một file ảnh có dữ liệu được nối vào đuối trông giống flag bị biến đổi, tương đồng với kết quả của tệp nhị phân kia

Thực hiện trích xuất 26 bytes trailer của investigative-reversing-0-mystery.png

```bash
tail -c 26 investigative-reversing-0-mystery.png > flag.enc
```

Viết script python đảo ngược thuật toán biến đổi

```python
def add(byte, num):
    sum = int.from_bytes(byte, "big") + num
    return sum.to_bytes(1, "big")


with open("flag.enc", "rb") as inp, open("flag.txt", "wb") as out:
    for _ in range(6):
        out.write(inp.read(1))

    for _ in range(9):
        out.write(add(inp.read(1), -5))

    out.write(add(inp.read(1), 3))

    for _ in range(10):
        out.write(inp.read(1))
```

Đọc flag

```bash
cat flag.txt
```

```text
academy{f0und_1t_b31bbcc2}
```
