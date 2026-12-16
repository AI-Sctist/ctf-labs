# Rogue Tower writeup

<img src="./assets/00.png" alt="Problem" width="70%">

Bối cảnh: một trạm phát sóng di động giả mạo được phát hiện trong network, mục đích thường là lừa người dùng gửi dữ liệu cá nhân cho hacker

Quan sát thấy có một vài gói tin được các thiết bị mobile gửi lên để báo danh với cell tower mà nó đang kết nối

<img src="./assets/01.png" alt="Problem" width="70%">

```text
GET /api/register HTTP/1.1
Host: network.carrier.com
User-Agent: MobileDevice/1.0 (IMSI:310410691152335; CELL:12100)
Accept: */*
Connection: close
```

Khi sort theo Info, phát hiện có một ip.dst bất thường. Thông thường, các trạm sóng hoạt động 24/7, tức là các gói tin báo danh tới nó sẽ xuất hiện đều đặn và liên tục. Trong trường hợp này, xuất hiện duy nhất một gói tin báo danh tới ip.dst 192.51.100.70, ngay sau đó là nhiều yêu cầu tải dữ liệu từ nó tới thiết bị mobile. Rõ ràng đây chính là rogue tower để giả mạo nhà mạng nhằm đánh cắp dữ liệu

<img src="./assets/02.png" alt="Problem" width="70%">

Thực hiện trích xuất dữ liệu bị đánh cắp bằng tshark

```bash
tshark -r rogue_tower.pcap -Y "http.request.uri == \"/upload\"" -T fields -e data.data | xxd -r -p
```

```text
U1VXV1xUTUtABlFGCmZXA15aaUcJTgdCbQMEVQwKAAcBSw==
```

Giải mã base64

```bash
base64 -d <<< "U1VXV1xUTUtABlFGCmZXA15aaUcJTgdCbQMEVQwKAAcBSw==" > data.bin
xxd data.bin
```

```text
00000000: 5355 5757 5c54 4d4b 4006 5146 0a66 5703  SUWW\TMK@.QF.fW.
00000010: 5e5a 6947 094e 0742 6d03 0455 0c0a 0007  ^ZiG.N.Bm..U....
00000020: 014b                                     .K
```

Ờm, tôi đọc hint

```text
The reassembled body is base64 over ciphertext rather than over text, so decode it first and expect bytes. Under it is a repeating-key XOR whose key is a run of ASCII digits taken from the tail of the victim's subscriber identity. You already know how the plaintext begins, so try the plausible run lengths and keep the one whose output starts with a flag wrapper.
```

Do xor có tính chất hoàn nguyên (a ^ b = c thì a ^ c = b) nên tôi sẽ xor phần đầu của flag với data.bin để xác định một phần khóa lặp

```python
flag = "academy{"

file = open("data.bin", "rb")

key = []

for text in flag:
    cipher = int.from_bytes(file.read(1), "big")
    key.append(cipher ^ ord(text))

print("".join(map(chr, key)))
```

```text
26639940
```

Đây chính là đuôi của IMSI nạn nhân, thực hiện repeating-key XOR để ra flag hoàn chỉnh

```python
key = b"26639940"
flag = []

file = open("data.bin", "rb")

i = 0
for cipher in file.read():
    flag.append(cipher ^ key[i % len(key)])
    i += 1

print("".join(map(chr, flag)))
```

```text
academy{r0gu3_c3ll_t0w3r_52f53473}
```
