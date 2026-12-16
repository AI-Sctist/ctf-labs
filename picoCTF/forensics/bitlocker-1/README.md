# Bitlocker-1 writeup

<img src="./assets/00.png" alt="Problem" width="70%">

Đề bài nói rằng Jacky đặt mật khẩu đơn giản, gần như chắc chắn phải bruteforce mật khẩu

Tải file disk image

```bash
wget <paste your link here>
```

Trước hết cần xác định đây là một phân vùng hay toàn bộ ổ cứng

```bash
xxd bitlocker-1.dd | head
```

```text
00000000: eb58 902d 4656 452d 4653 2d00 0208 0000  .X.-FVE-FS-.....
00000010: 0000 0000 00f8 0000 3500 ff00 0068 6607  ........?.....k.
00000020: 0000 0000 e01f 0000 0000 0000 0000 0000  ................
00000030: 0100 0600 0000 0000 0000 0000 0000 0000  ................
00000040: 8000 2900 0000 004e 4f20 4e41 4d45 2020  ..)....NO NAME
00000050: 2020 4641 5433 3220 2020 33c9 8ed1 bcf4    FAT32   3.....
00000060: 7b8e c18e d9bd 007c a0fb 7db4 7d8b f0ac  {.......|..}.}...
00000070: 9840 740c 4874 0eb4 0ebb 0700 cd10 ebef  .@t.Ht..........
00000080: a0fd 7deb e6cd 16cd 1900 0000 0000 0000  ..}.............
00000090: 0000 0000 0000 0000 0000 0000 0000 0000  ................
```

Signature `"-FVE-FS-”)` xuất hiện ngay sau 3 byte đầu chứng tỏ đây chỉ là một phân vùng được mã hóa, không phải cả ổ đĩa

Tiếp theo, xác định version của bitlocker

```bash
dislocker-metadata -V bitlocker-1.dd | grep "Version"
```

```text
Tue Dec 15 20:30:51 2026 [INFO]  Version: 2
```

Version 2 tức là từ window 7 trở đi (version 1 là của vista)

Dựa vào tài liệu nghiên cứu kĩ thuật, cấu trúc của bitlocker chứa các VMK (Volume master key) được mã hóa bằng AES-CCM. Bitlocker lấy hash của userpasswd, recovery key, v.v để làm key giải mã

[libbde/documentation/BitLocker Drive Encryption (BDE) format.asciidoc at main · libyal/libbde](<https://github.com/libyal/libbde/blob/main/documentation/BitLocker%20Drive%20Encryption%20(BDE)%20format.asciidoc>)

Thực hiện trích xuất key VMK bọc bằng userpassword

```bash
bitlocker2john -i bitlocker-1.dd
```

```text
Encrypted device bitlocker-1.dd opened, size 100MB
Signature found at 0x3
Version: 8
Invalid version, looking for a signature with valid version...
Signature found at 0x2195000
Version: 2 (Windows 7 or later)
VMK entry found at 0x21950c4
VMK encrypted with Recovery Password found at 0x21950e6
Salt: 2b71884a0ef66f0b9de049a82a39d15b
Searching AES-CCM from 0x2195102
Trying offset 0x2195195...
VMK encrypted with AES-CCM!!
RP Nonce: 00be8a46ead6da0106000000
RP MAC: a28f1a60db3e3fe4049a821c3aea5e4b
RP VMK: a1957baea68cd29488c0f3f6efcd4689e43f8ba3120a33048b2ef2c9702e298e4c260743
VMK entry found at 0x2195240
VMK encrypted with User Password found at 2195262
VMK encrypted with AES-CCM
UP Nonce: d04d9c58eed6da010a000000
UP MAC: 68156e51e53f0a01c076a32ba2b2999a
UP VMK: fffce8530fbe5d84b4c19ac71f6c79375b87d40c2d871ed2b7b5559d71ba31b6779c6f41

User Password hash:
$bitlocker$0$16$cb4809fe9628471a411f8380e0f668db$1048576$12$d04d9c58eed6da010a000000$60$68156e51e53f0a01c076a32ba2b2999afffce8530fbe5d84b4c19ac71f6c79375b87d40c2d871ed2b7b5559d71ba31b6779c6f41
Hash type: User Password with MAC verification (slower solution, no false positives)
$bitlocker$1$16$cb4809fe9628471a411f8380e0f668db$1048576$12$d04d9c58eed6da010a000000$60$68156e51e53f0a01c076a32ba2b2999afffce8530fbe5d84b4c19ac71f6c79375b87d40c2d871ed2b7b5559d71ba31b6779c6f41
Hash type: Recovery Password fast attack
$bitlocker$2$16$2b71884a0ef66f0b9de049a82a39d15b$1048576$12$00be8a46ead6da0106000000$60$a28f1a60db3e3fe4049a821c3aea5e4ba1957baea68cd29488c0f3f6efcd4689e43f8ba3120a33048b2ef2c9702e298e4c260743
Hash type: Recovery Password with MAC verification (slower solution, no false positives)
$bitlocker$3$16$2b71884a0ef66f0b9de049a82a39d15b$1048576$12$00be8a46ead6da0106000000$60$a28f1a60db3e3fe4049a821c3aea5e4ba1957baea68cd29488c0f3f6efcd4689e43f8ba3120a33048b2ef2c9702e298e4c260743
```

```bash
bitlocker2john -i bitlocker-1.dd | grep 'bitlocker\$0' > vmk.encrypted
```

Thực hiện bruteforce mật khẩu

```bash
john vmk.encrypted --wordlist=/usr/share/wordlists/rockyou.txt
```

```text
Note: This format may emit false positives, so it will keep trying even after finding a possible candidate.
Using default input encoding: UTF-8
Loaded 1 password hash (BitLocker, BitLocker [SHA-256 AES 32/64])
Cost 1 (iteration count) is 1048576 for all loaded hashes
Will run 16 OpenMP threads
Note: Minimum length forced to 8 by format
Press 'q' or Ctrl-C to abort, 'h' for help, almost any other key for status
jacqueline       (?)
```

Giải mã bitlocker thành ảnh đĩa thô

```bash
mkdir tmp
dislocker-file -V bitlocker-1.dd -u"jacqueline" tmp/decrypted.img
```

Đọc file ảnh đĩa

```bash
cd tmp
mmls decrypted.img
fls -o 0 decrypted.img
```

```text
r/r 4-128-1:	$AttrDef
r/r 8-128-2:	$BadClus
r/r 8-128-1:	$BadClus:$Bad
r/r 6-128-4:	$Bitmap
r/r 7-128-1:	$Boot
d/d 11-144-4:	$Extend
r/r 2-128-1:	$LogFile
r/r 0-128-6:	$MFT
r/r 1-128-1:	$MFTMirr
d/d 39-144-1:	$RECYCLE.BIN
r/r 9-128-8:	$Secure:$SDS
r/r 9-144-11:	$Secure:$SDH
r/r 9-144-14:	$Secure:$SII
r/r 10-128-1:	$UpCase
r/r 10-128-4:	$UpCase:$Info
r/r 3-128-3:	$Volume
r/r 38-128-1:	flag.txt
d/d 36-144-5:	System Volume Information
V/V 256:	$OrphanFiles
```

Lấy cờ

```bash
icat -o 0 decrypted.img 38-128-1
```

```text
academy{us3_b3tt3r_p4ssw0rd5_pl5!_3242adb1}
```
