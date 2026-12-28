# Surfing The Waves writeup

<img src="./assets/00.png" alt="Problem" width="70%">

---

Soi binary bằng Kaitai Web IDE, xác định được đây là định dạng file wav chuẩn:

- [0..3] RIFF magic bytes
- [4..7] kích thước phần dữ liệu wav
- [8..11] type WAVE
- [12..35] fmt chunk (metadata của âm thanh kĩ thuật số)
  - [12..15] id fmt chunk
  - [16..19] kích thước dữ liệu trong fmt chunk (20..35)
  - [20..35] fmt data
    - [20..21] format (PCM)
    - [22..23] số kênh (mono)
    - [24..27] số sample mỗi giây (mỗi sample biểu diễn biên độ tức thời tại một khoảng)
    - [28..31] số bytes mỗi giây = samplePerSec \* bytesPerSample
    - [32..33] số bytes mỗi sample
    - [34..35] số bits mỗi sample
- [36..end] data chunk (chứa dữ liệu thực của âm thanh)
  - [36..39] id data chunk
  - [40..43] kích thước dữ liệu của data chunk (44..end)
  - [44..end] 2 bytes mỗi sample, là số nguyên 16-bit có dấu đại diện cho biên độ âm thanh

Lưu ý: wav sử dụng little endian để lưu các số nguyên

<img src="./assets/01.png" alt="Problem" width="70%">

Chunk fmt

<img src="./assets/02.png" alt="Problem" width="70%">

Chunk data

---

Quan sát waveform trên Audacity không thấy giá trị mẫu âm (tín hiệu lệch hẳn sang phía dương) dù sử dụng số nguyên có dấu. Đây là dấu hiệu bất thường, vì tín hiệu PCM chuẩn thường dao động quanh mức 0. Khả năng cao giá trị biên độ đã bị can thiệp

<img src="./assets/03.png" alt="Problem" width="70%">

---

Viết script Python trích xuất các sample để quan sát kĩ hơn, phát hiện đây chắc chắn là dữ liệu nhân tạo, vì sóng âm tự nhiên thường rất mượt, không nhảy cóc và tròn bất thường thế này

```python
import sys

if len(sys.argv) != 2:
    print("Only one argument (want bytes)")
    sys.exit(1)

want = int(sys.argv[1])  # python3 script.py 15

with open("main.wav", "rb") as audio:
    audio.seek(40)
    size = int.from_bytes(audio.read(4), "little", signed=False) // 2

    for _ in range(min(want, size)):
        sample = int.from_bytes(audio.read(2), "little", signed=True)
        print(sample, end=" ")
```

```text
2002 2501 2006 1507 2000 8506 4501 3505 4509 2502 4505 2003 2006 8505 4008
```

Bắt đầu từ đây, công việc sẽ là giải Toán high IQ tìm qui luật ẩn =)))

---

Dấu hiệu bất thường đầu tiên xuất hiện ở phía đuôi sample (xx0y). Giả thuyết là, tin tặc coi message là một số nguyên base-2, chuyển nó sang base-10, rồi nhúng từng chữ số vào phần đuôi này

```python
with open("main.wav", "rb") as audio:
    audio.seek(40)
    size = int.from_bytes(audio.read(4), "little", signed=False) // 2

    message = 0
    for _ in range(size):
        sample = int.from_bytes(audio.read(2), "little", signed=True)
        message = message * 10 + (sample % 10)

    byte_len = (message.bit_length() + 7) // 8
    for endian in ("little", "big"):
        open(f"{endian}.bin", "wb").write(message.to_bytes(byte_len, endian))
```

Nhận xét: sau khi mở file output, toàn dữ liệu nhiễu

---

Dấu hiệu bất thường tiếp theo, nếu xóa chữ số cuối của sample, nó luôn chia hết cho 500:

- xx0y - y = xx00
- xx00 % 100 == 0
- xx % 5 == 0
- => (xx0y - y) % 500 == 0

Thử kiểm tra giá trị sau khi chia cho 500, và khoảng biến thiên, phát hiện dao động trong khoảng [2, 17] có đúng 16 kí tự. Có thể biểu diễn được bằng base-16 (hexa-decimal)

```python
with open("main.wav", "rb") as audio:
    audio.seek(40)
    size = int.from_bytes(audio.read(4), "little", signed=False) // 2

    minn = 999
    maxx = 0
    for _ in range(min(100, size)):
        sample = int.from_bytes(audio.read(2), "little", signed=True)
        print(sample // 500, end=" ")
        minn = min(minn, sample // 500)
        maxx = max(maxx, sample // 500)

    print("\nRange:", f"({minn}, {maxx})")
```

```text
4 5 4 3 4 17 9 7 9 5 9 4 4 17 8 4 8 11 8 16 4 17 8 7 8 16 9 8 4 2 9 2 9 11 9 6 8 10 8 17 8 16 5 5 2 12 8 11 8 15 9 2 8 17 9 4 9 6 4 2 8 16 9 7 8 15 9 2 9 11 4 2 8 3 9 5 4 2 8 16 9 2 2 12 8 8 9 4 8 17 8 15 4 2 9 5 8 5 8 11
Range: (2, 17)
```

---

Viết script Python dịch ngược thông điệp, phát hiện thông điệp ở big endian

```python
with open("main.wav", "rb") as audio:
    audio.seek(40)
    size = int.from_bytes(audio.read(4), "little", signed=False) // 2

    message = []
    for _ in range(size):
        sample = int.from_bytes(audio.read(2), "little", signed=True)
        message.append(f"{sample//500-2:x}")

    message = "".join(message)
    open("big.bin", "wb").write(bytes.fromhex(message))
    open("little.bin", "wb").write(bytes.fromhex(message)[::-1])
```

```text
#!/usr/bin/env python3
import numpy as np
from scipy.io.wavfile import write
from binascii import hexlify
from random import random

with open('generate_wav.py', 'rb') as f:
        content = f.read()
        f.close()

# Convert this program into an array of hex values
hex_stuff = (list(hexlify(content).decode("utf-8")))

# Loop through the each character, and convert the hex a-f characters to 10-15
for i in range(len(hex_stuff)):
        if hex_stuff[i] == 'a':
                hex_stuff[i] = 10
        elif hex_stuff[i] == 'b':
                hex_stuff[i] = 11
        elif hex_stuff[i] == 'c':
                hex_stuff[i] = 12
        elif hex_stuff[i] == 'd':
                hex_stuff[i] = 13
        elif hex_stuff[i] == 'e':
                hex_stuff[i] = 14
        elif hex_stuff[i] == 'f':
                hex_stuff[i] = 15

        # To make the program actually audible, 100 hertz is added from the beginning, then the number is multiplied by
        # 500 hertz
        # Plus a cheeky random amount of noise
        hex_stuff[i] = 1000 + int(hex_stuff[i]) * 500 + (10 * random())


def sound_generation(name, rand_hex):
        # The hex array is converted to a 16 bit integer array
        scaled = np.int16(np.array(hex_stuff))
        # Sci Pi then writes the numpy array into a wav file
        write(name, len(hex_stuff), scaled)
        randomness = rand_hex


# Pump up the music!
# print("Generating main.wav...")
# sound_generation('main.wav')
# print("Generation complete!")

# Your ears have been blessed# academy{mU21C_1s_1337_b977789f}
```

Flag `academy{mU21C_1s_1337_b977789f}`

---

Giác ngộ =)))

```text
1: tim hieu sau ve doi tuong can phan tich (o day la dinh dang wav) de biet mot file binh thuong se trong ntn, du lieu binh thuong se trong ntn
2: phat hien diem bat thuong dua tren nhung diem binh thuong da biet, du lieu co y nghia bat thuong so voi thong tin da hoc
3: co lap vung bat thuong
4: tim qui luat, giai do high IQ
```

```text
## Quy trình điều tra (Evidence-driven Investigation)

1. Hiểu đối tượng (Understand the Object)

Nghiên cứu sâu về đối tượng cần phân tích để xây dựng mô hình về một đối tượng bình thường.

Ví dụ với WAV:
- Cấu trúc RIFF/WAVE.
- Các chunk và vai trò của chúng.
- PCM, sample rate, bit depth.
- Cách dữ liệu âm thanh được biểu diễn.
- Những đặc tính thống kê tự nhiên của tín hiệu.

Mục tiêu: Biết một đối tượng bình thường trông như thế nào và hoạt động ra sao.

2. Phát hiện bất thường (Anomaly Detection)

So sánh đối tượng thực tế với mô hình bình thường đã xây dựng.

Không chỉ tìm dữ liệu lạ, mà tìm những thứ không phù hợp với những gì đã biết.

Ví dụ:
- Phân bố sample có những cụm giá trị khó giải thích.
- Cấu trúc file có những thành phần bất thường.
- Tín hiệu có đặc tính khác với quy luật tự nhiên.

Mục tiêu: Xác định những dấu hiệu không phù hợp với trạng thái bình thường.

3. Cô lập bất thường (Isolation)

Thu hẹp phạm vi điều tra, tập trung vào những vùng có dấu hiệu đáng ngờ.

Ví dụ:
- Chunk đáng ngờ.
- Khoảng sample bất thường.
- Vùng tần số khác thường.
- Những nhóm giá trị có đặc điểm chung.

Mục tiêu: Biến một vấn đề lớn thành những hiện tượng nhỏ có thể nghiên cứu độc lập.

4. Tìm quy luật (Pattern Discovery)

Nghiên cứu mối quan hệ giữa các dữ liệu bất thường để tìm ra cơ chế đứng phía sau chúng.

Đặt câu hỏi:
- Những giá trị bất thường có quan hệ gì với nhau?
- Chúng có lặp lại không?
- Có quy luật ánh xạ nào không?
- Có thể giải thích chúng bằng một cơ chế toán học nào không?

Ví dụ: Phát hiện các nhóm sample tương ứng với 16 trạng thái, từ đó đặt giả thuyết chúng có thể mã hóa Hex.

Mục tiêu: Khám phá quy luật và cơ chế tạo ra hiện tượng bất thường.

5. Kiểm chứng giả thuyết (Validation)

Một quy luật có vẻ hợp lý chưa chắc là quy luật thực sự.

Cần kiểm tra:
- Quy luật có giải thích được toàn bộ dữ liệu không?
- Có tái tạo được kết quả không?
- Có giải thích được các trường hợp ngoại lệ không?
- Có giả thuyết khác giải thích tốt hơn không?

Mục tiêu: Xác nhận lời giải thích bằng bằng chứng thay vì chỉ dựa vào sự trùng hợp.

---

Nguyên tắc cốt lõi

Hiểu cái bình thường → Nhận diện cái bất thường → Cô lập hiện tượng → Khám phá quy luật → Kiểm chứng lời giải thích.

Mục tiêu không phải tìm ra một quy luật, mà là tìm ra quy luật thực sự giải thích được bằng chứng.
```
