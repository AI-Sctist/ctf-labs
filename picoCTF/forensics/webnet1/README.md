# WebNet1 writeup

<img src="./assets/00.png" alt="Problem" width="70%">

Xác định thông tin mã hóa của các phiên (RSA: trao đổi khóa, AES-256-GCM: mã hóa dữ liệu, SHA-384: kiểm tra tính toàn vẹn của dữ liệu). Đồng thời xác định được luôn có 4 phiên hoạt động

<img src="./assets/01.png" alt="Problem" width="70%">

Chìa khóa là RSA private của server (vì chỉ server giữ chìa RSA, không còn đối tượng nào khác). Add key để wireshark tự động giải mã các gói tin TLS

```text
Edit > Preferences > Protocols > TLS > RSA keys list (edit yourself)
```

<img src="./assets/02.png" alt="Problem" width="70%">

Như đã biết thì có 4 phiên TLS/TCP hoạt động. Follow theo từng phiên thì chỉ có phiên 1 và 4 có vận chuyển dữ liệu (minh họa phiên 1)

<img src="./assets/03.png" alt="Problem" width="70%">

Trích xuất HTTP Messages phản hồi từ server (HTTP 200 OK)

```text
File > Export Objects > HTTP (Save all)
```

<img src="./assets/04.png" alt="Problem" width="70%">

Có file vulture.jpg, khả năng cao là giấu tin, xem overview trước (metadata)

```bash
exiftool vulture.jpg
```

```text
ExifTool Version Number         : 13.55
File Name                       : vulture.jpg
Directory                       : .
File Size                       : 70 kB
File Modification Date/Time     : 2026:12:17 00:05:41+07:00
File Access Date/Time           : 2026:12:17 00:05:42+07:00
File Inode Change Date/Time     : 2026:12:17 00:05:41+07:00
File Permissions                : -rwxrwxrwx
File Type                       : JPEG
File Type Extension             : jpg
MIME Type                       : image/jpeg
JFIF Version                    : 1.01
Exif Byte Order                 : Big-endian (Motorola, MM)
X Resolution                    : 1
Y Resolution                    : 1
Resolution Unit                 : None
Artist                          : academy{honey.roasted.peanuts}
Y Cb Cr Positioning             : Centered
Profile CMM Type                : Little CMS
Profile Version                 : 2.1.0
Profile Class                   : Display Device Profile
Color Space Data                : RGB
Profile Connection Space        : XYZ
Profile Date Time               : 2012:01:25 03:41:57
Profile File Signature          : acsp
Primary Platform                : Apple Computer Inc.
CMM Flags                       : Not Embedded, Independent
Device Manufacturer             :
Device Model                    :
Device Attributes               : Reflective, Glossy, Positive, Color
Rendering Intent                : Perceptual
Connection Space Illuminant     : 0.9642 1 0.82491
Profile Creator                 : Little CMS
Profile ID                      : 0
Profile Description             : c2
Profile Copyright               : FB
Media White Point               : 0.9642 1 0.82491
Media Black Point               : 0.01205 0.0125 0.01031
Red Matrix Column               : 0.43607 0.22249 0.01392
Green Matrix Column             : 0.38515 0.71687 0.09708
Blue Matrix Column              : 0.14307 0.06061 0.7141
Red Tone Reproduction Curve     : (Binary data 64 bytes, use -b option to extract)
Green Tone Reproduction Curve   : (Binary data 64 bytes, use -b option to extract)
Blue Tone Reproduction Curve    : (Binary data 64 bytes, use -b option to extract)
Image Width                     : 640
Image Height                    : 716
Encoding Process                : Baseline DCT, Huffman coding
Bits Per Sample                 : 8
Color Components                : 3
Y Cb Cr Sub Sampling            : YCbCr4:2:0 (2 2)
Image Size                      : 640x716
Megapixels                      : 0.458
```

Cờ

```text
Artist: academy{honey.roasted.peanuts}
```
