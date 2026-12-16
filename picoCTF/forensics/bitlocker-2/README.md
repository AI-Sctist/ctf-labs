# Bitlocker-2 writeup

<img src="./assets/00.png" alt="Problem" width="70%">

Bối cảnh: Jacky đã đặt mật khẩu phức tạp, không thể bruteforce được nữa. Tuy nhiên họ đã capture được RAM khi máy tính anh ta còn hoạt động, có thể trích xuất raw FVEK

Trước hết xác định bitlocker cả ổ cứng hay chỉ một phân vùng (nếu chữ kí -FVE-FS- ngay sau 3 bytes đầu tiên thì chỉ là bitlocker một phân vùng)

```bash
xxd bitlocker-2.dd | head
```

```text
00000000: eb58 902d 4656 452d 4653 2d00 0208 0000  .X.-FVE-FS-.....
00000010: 0000 0000 00f8 0000 3f00 ff00 00b8 7902  ........?.....y.
00000020: 0000 0000 e01f 0000 0000 0000 0000 0000  ................
00000030: 0100 0600 0000 0000 0000 0000 0000 0000  ................
00000040: 8000 2900 0000 004e 4f20 4e41 4d45 2020  ..)....NO NAME
00000050: 2020 4641 5433 3220 2020 33c9 8ed1 bcf4    FAT32   3.....
00000060: 7b8e c18e d9bd 007c a0fb 7db4 7d8b f0ac  {......|..}.}...
00000070: 9840 740c 4874 0eb4 0ebb 0700 cd10 ebef  .@t.Ht..........
00000080: a0fd 7deb e6cd 16cd 1900 0000 0000 0000  ..}.............
00000090: 0000 0000 0000 0000 0000 0000 0000 0000  ................
```

Tiếp theo xác định phiên bản bitlocker và thuật toán mã hóa (ver 2 là từ window 7 trở đi)

```bash
dislocker-metadata -V bitlocker-2.dd | grep "Version"
dislocker-metadata -V bitlocker-2.dd | grep "Encryption Type"
```

```text
Wed Dec 16 12:17:40 2026 [INFO]   Version: 2
Wed Dec 16 12:18:18 2026 [INFO]   Encryption Type: AES-XTS-128 (0x8004)
```

FVEK ở dạng plain text trong RAM khi máy đang hoạt động, lưu trữ trong Kernel Pool (vùng nhớ hạt nhân) dưới các Pool Tag (thẻ cấp phát bộ nhớ). Sử dụng plugin bitlocker của cộng đồng (vol 3)

```text
https://github.com/lorelyai/volatility3-bitlocker
```

Trích xuất FEVK, do bitlocker mã hóa bằng AES-XTS-128, sử dụng 2 key 128-bit: Data Enc Key, Tweak
là cặp khóa xuất hiện duy nhất sau khi trích xuất

```bash
vol -h | grep "bitlocker"
vol -f memdump.mem windows.bitlocker.BitlockerFVEKScan
```

```text
Volatility 3 Framework 2.28.2
Progress:  100.00               PDB scanning finished
PoolOffset      PoolTag Cipher  FVEK    Tweak   PoolSize

0x40d857c90     Cngb    AES-128 d40582190eb6f067691120bbbe55e511                672
0x40de7ece0     Cngb    AES-128 039e111586d5f9d974a571190474d097                672
0x40dfeab80     Cngb    AES-256 65b8064ec7acea96726aa18d294213176fd513a62a95c80720648f0590211364                672
0x40f89bce0     Cngb    AES-128 039e111586d5f9d974a571190474d097                672
0x7f818d857c90  Cngb    AES-128 d40582190eb6f067691120bbbe55e511                672
0x7f818de7ece0  Cngb    AES-128 039e111586d5f9d974a571190474d097                672
0x7f818dfeab80  Cngb    AES-256 65b8064ec7acea96726aa18d294213176fd513a62a95c80720648f0590211364                672
0x7f818f89bce0  Cngb    AES-128 039e111586d5f9d974a571190474d097                672
0x7f844d857c90  Cngb    AES-128 d40582190eb6f067691120bbbe55e511                672
0x7f844de7ece0  Cngb    AES-128 039e111586d5f9d974a571190474d097                672
0x7f844dfeab80  Cngb    AES-256 65b8064ec7acea96726aa18d294213176fd513a62a95c80720648f0590211364                672
0x7f844f89bce0  Cngb    AES-128 039e111586d5f9d974a571190474d097                672
0x7ffb0c962b80  Cngb    AES-256 65b8064ec7acea96726aa18d294213176fd513a62a95c80720648f0590211364                672
0x80878347ece0  Cngb    AES-128 039e111586d5f9d974a571190474d097                672
0x8087835eab80  Cngb    AES-256 65b8064ec7acea96726aa18d294213176fd513a62a95c80720648f0590211364                672
0x808784457c90  Cngb    AES-128 d40582190eb6f067691120bbbe55e511                672
0x8087865bead0  None    AES-128 4f79d4a00d5e9b25965b89581a6a599c        4109b89a973fd5c65ed75841404e7c39        1280
```

Tạo file fvek.bin để giải mã bitlocker bằng dislocker

```bash
printf '\x04\x80' > fvek.bin
echo "4f79d4a00d5e9b25965b89581a6a599c4109b89a973fd5c65ed75841404e7c39" | xxd -r -p >> fvek.bin
```

Giải mã bitlocker thành ảnh đĩa thô

```bash
dislocker-file -V bitlocker-2.dd -k fvek.bin -- ./decrypted.img
```

Đọc file ảnh đĩa

```bash
fls -o 0 decrypted.img
```

```text
r/r 4-128-1:    $AttrDef
r/r 8-128-2:    $BadClus
r/r 8-128-1:    $BadClus:$Bad
r/r 6-128-4:    $Bitmap
r/r 7-128-1:    $Boot
d/d 11-144-4:   $Extend
r/r 2-128-1:    $LogFile
r/r 0-128-6:    $MFT
r/r 1-128-1:    $MFTMirr
d/d 39-144-1:   $RECYCLE.BIN
r/r 9-128-8:    $Secure:$SDS
r/r 9-144-11:   $Secure:$SDH
r/r 9-144-14:   $Secure:$SII
r/r 10-128-1:   $UpCase
r/r 10-128-4:   $UpCase:$Info
r/r 3-128-3:    $Volume
r/r 38-128-1:   flag.txt
d/d 36-144-5:   System Volume Information
V/V 256:        $OrphanFiles
```

Lấy cờ

```bash
icat -o 0 decrypted.img 38-128-1
```

```text
academy{B1tl0ck3r_dr1v3_d3crypt3d_9029ae5b}
```
