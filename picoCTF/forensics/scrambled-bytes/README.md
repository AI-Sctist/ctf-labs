# Scrambled-bytes writeup

<img src="./assets/00.png" alt="Problem" width="70%">

---

Giải thích đoạn mã send.py đính kèm (comment gen by Gemini)

```python
#!/usr/bin/env python3
"""
Gửi nội dung một file dưới dạng các gói tin UDP rời rạc (mỗi gói 1 byte).

Dữ liệu đầu vào được hoán vị (shuffle) và XOR với khóa giả ngẫu nhiên 1 byte
trước khi gửi bằng Scapy. Lưu ý: script không lưu seed, index hay key nên
phía nhận không thể tái tạo lại file gốc.
"""

import argparse
import ipaddress
import random
from time import time

from progress.bar import IncrementalBar
from scapy.all import IP, UDP, Raw, send  # Tránh wildcard import để rõ nguồn symbol


def check_ip(ip: str) -> ipaddress._BaseAddress:
    """Xác thực chuỗi địa chỉ IP (IPv4/IPv6) cho tham số CLI."""
    try:
        return ipaddress.ip_address(ip)
    except ValueError as exc:
        raise argparse.ArgumentTypeError(f"{ip} is an invalid address") from exc


def check_port(port: str) -> int:
    """Xác thực cổng mạng hợp lệ trong khoảng [1, 65535]."""
    try:
        port_num = int(port)
        if port_num < 1 or port_num > 65535:
            raise ValueError
        return port_num
    except ValueError as exc:
        raise argparse.ArgumentTypeError(f"{port} is an invalid port") from exc


def main(args: argparse.Namespace) -> None:
    # Đọc toàn bộ file nguồn ở chế độ nhị phân để xử lý theo từng byte.
    with open(args.input, "rb") as f:
        payload = bytearray(f.read())

    # Gieo seed theo Unix timestamp (đơn vị giây): toàn bộ chuỗi hoán vị và
    # số ngẫu nhiên sau đó đều xác định theo mốc giây này.
    random.seed(int(time()))

    # Đảo thứ tự byte tại chỗ (in-place) trước khi vào vòng lặp gửi.
    random.shuffle(payload)

    # Gửi từng byte thành 1 gói UDP độc lập; mỗi gói đổi sport và XOR 1-byte.
    with IncrementalBar("Sending", max=len(payload)) as bar:
        for b in payload:
            # randrange(65536) có thể sinh sport=0 (ngoài dải port nguồn chuẩn).
            sport = random.randrange(65536)
            # Biến đổi XOR 1-byte độc lập cho từng gói (không giữ trạng thái giải mã).
            masked_byte = bytes([b ^ random.randrange(256)])

            packet = (
                IP(dst=str(args.destination))
                / UDP(sport=sport, dport=args.port)
                / Raw(load=masked_byte)
            )
            send(packet, verbose=False)  # Thường yêu cầu quyền raw socket (root/Admin).
            bar.next()


if __name__ == "__main__":
    parser = argparse.ArgumentParser(
        description="Gửi từng byte của file dưới dạng gói UDP đã shuffle và XOR."
    )
    parser.add_argument("destination", help="destination IP address", type=check_ip)
    parser.add_argument("port", help="destination port number", type=check_port)
    parser.add_argument("input", help="input file")
    main(parser.parse_args())
```

---

Vấn đề ở đây là toàn bộ PRNG (bộ sinh số giả ngẫu nhiên) của module random không hề ngẫu nhiên, mà nó là các hàm toán học xác định và phụ thuộc vào seed. Vậy có seed có thể đảo ngược ra gốc

Giả sử khôi phục được file shuffle.bin là dữ liệu đã xáo, và xác định được seed, triển khai đảo ngược như sau:

- Với hàm shuffle, đơn giản là dùng seed để shuffle một list [1..n], từ đó xác định được mỗi offset ban đầu sẽ có vị trí đích ở đâu
- Với hàm randrange thì copy từ đầu tới cuối, khi đó randrange sẽ sinh ra số giống nhau, cộng với phép XOR có tính hoàn nguyên

```python
# Lưu ý, để có được bộ số sử dụng chuẩn xác, phải copy lại các thao tác sử dụng random
import random

SEED = 0
SIZE = 0

random.seed(SEED)

dst = [x for x in range(SIZE)]
random.shuffle(dst)

recover = [0] * SIZE
with open("shuffle.bin", "rb") as file:
    payload = file.read()
    for i in range(SIZE):
        sport = random.randrange(65536)
        origi = payload[i] ^ random.randrange(256)
        recover[dst[i]] = origi

with open("recover.bin", "wb") as file:
    file.write(bytes(recover))
```

---

Sau khi có script khôi phục, cần xác định SEED và payload đã gửi, mã send.py gửi payload qua udp, và data.len == 1

Có thể xác định được ngay bên gửi là 172.17.0.2 còn bên nhận là 172.17.0.3, lí do là:

- Các gói tin từ 172.17.0.2 là gửi
- Trong khi đó các gói tin phản hồi từ 172.17.0.3 chỉ báo về port unreachable, phù hợp với việc port IP đích được sinh random trong mã send.py

<img src="./assets/01.png" alt="Problem" width="70%">

---

Thực hiện lọc ra payload

```bash
# Chú ý phải bọc filter trong ngoặc đơn(''), do dấu ngoặc kép ("") trong bash hiểu nhầm kí tự ! là lệnh gọi lại lịch sử
tshark -r capture.pcapng -Y 'udp && !icmp && data.len == 1 && ip.src == 172.17.0.2 && ip.dst == 172.17.0.3' -T fields -e data.data | xxd -r -p > shuffle.bin
xxd shuffle.bin | head
```

```text
00000000: 3b04 7927 76d2 88b9 ba7b fe15 78e5 5c8d  ;.y'v....{..x.\.
00000010: fa1b a248 6304 bc40 dcd1 56f3 d482 9795  ...Hc..@..V.....
00000020: fad1 2788 6cdf 9c73 67f4 939d 5e72 0dae  ..'.l..sg...^r..
00000030: 9a05 beb0 126b 8192 460f 9270 232b 4438  .....k..F..p#+D8
00000040: 71e3 18fc 8d3e 58bd f8ff 7261 f9aa b8f5  q....>X...ra....
00000050: f387 2f5e cc4b 8625 d195 4f41 c291 9361  ../^.K.%..OA...a
00000060: 10f5 9d96 de1c e31a 546d 0a51 3bdd 53cf  ........Tm.Q;.S.
00000070: ba12 c9a5 e55f c915 b58c 9790 1adb feb7  ....._..........
00000080: c9e3 4732 b592 630d 8b37 e73c 1b73 bd87  ..G2..c..7.<.s..
00000090: 0b89 6b66 dcfa e83a 9b47 5335 db71 98e4  ..kf...:.GS5.q..
```

---

Do packet đầu tiên được gửi sau khi gieo seed, có thể căn cứ vào đó để mò ra seed. Lưu ý seed có dạng int(Unix timestamp) đang được highlight

posible_seed <= int(1614044650.913789387) := 1614044650

<img src="./assets/02.png" alt="Problem" width="70%">

---

Xác định SIZE = 1989 (kích thước dữ liệu) bằng `ls -l shuffle.bin`

Tôi đã thử chạy mã recover.py với các SEED từ 1614044650 tới 1614044610 nhưng vẫn ra dữ liệu nhiễu, sau khi nhìn lại mã send.py, còn một manh mối tôi bỏ quên: port của src được random, port đích giữ nguyên.

Tuy nhiên khi kiểm tra lại payload đã filter thì các port đích đã cố định. Vậy khả năng hỗn hợp dport (cho việc khác) là sai

---

Sau đó, tôi nảy ra một giả thuyết: có thể packet mà tôi nhắc tới trước đó không phải packet đầu (mà chỉ là nhử). Tôi sửa lại mã recover.py để lấy sport đầu (với SEED=1614044650)

16 sport đầu sinh ra bởi SEED=1614044650 hoàn toàn trùng khớp với wireshark. Tuy nhiên tại packet thứ 17, sport phải là 910, nhưng trong wireshark lại hiển thị 45552 (là sport packet 18)

```text
sport: 45829
sport: 37277
sport: 6
sport: 48676
sport: 54362
sport: 6315
sport: 35323
sport: 50885
sport: 63591
sport: 53362
sport: 12684
sport: 31895
sport: 56571
sport: 4035
sport: 25275
sport: 9721
sport: 910   <--- packet thứ 17
sport: 45552
sport: 2871
sport: 15477
sport: 22801
sport: 25425
sport: 11502
sport: 43638
sport: 17718
```

---

Mã send.py gửi tuần tự các gói tin, không thể nào các packets bị xáo trộn thứ tự do trễ mạng. Vậy có một khả năng: SEED đó đúng, và đã filter mất sport 910

Sau khi xem statistics/conversation, chỉ có duy nhất một packet có udpsrcport=910

<img src="./assets/04.png" alt="Problem" width="70%">

Thử xác định xem filter nào làm mất udp.srcport=910, đó là data.len == 1

<img src="./assets/05.png" alt="Problem" width="70%">

Thử bỏ `data.len == 1`, lướt nhanh qua các gói tin thì thấy payload đều là 1 byte. Vậy bỏ `data.len == 1` vẫn ổn, và phát hiện thêm 3 packet bị sót

<img src="./assets/06.png" alt="Problem" width="70%">

---

Thực hiện khôi phục lại shuffle.bin bằng filter mới, trường mới (udp.payload), xác định lại SIZE=1992 (thêm đúng 3 packets mới phát hiện)

```bash
tshark -r capture.pcapng -Y 'udp && !icmp && ip.src == 172.17.0.2 && ip.dst == 172.17.0.3' -T fields -e udp.payload | xxd -r -p > shuffle.bin
```

Sửa lại recover.py (SIZE=1992) và chạy, phát hiện dữ liệu gốc là ảnh PNG

```bash
python3 recover.py
file recover.bin
mv recover.bin original.png
```

```text
recover.bin: PNG image data, 426 x 240, 1-bit grayscale, non-interlaced
```

---

Vâng, lần này thì chắc chắn là ra flag rồi, mở ảnh ra và muehehehe 🤓☝️

<img src="./assets/original.png" alt="Problem" width="70%">

Flag

```text
picoCTF{n0_t1m3_t0_w4st3_5hufflin9_ar0und}
```
