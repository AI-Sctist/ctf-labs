# m00nwalk2 writeup

<img src="./assets/00.png" alt="Problem" width="70%">

Kinh nghiệm từ m00nwalk1: quét SSTV để decode thông điệp, nhận được 3 hint trong clues và flag của m00nwalk1. Nội dung hint cụ thể (kết hợp google để autocomplete nội dung ảnh bị mờ)

- Password hidden_stegosaurus
- The quieter you are The more you can HEAR. Đây là câu slogan nổi tiếng của kali linux, ý nghĩa:
  - Trinh sát thụ động: OSINT, sniffing, vv
  - Ẩn mình: hạn chế để lại dấu vết bất thường để tránh bị phát hiện
- Alan Eliasen The Future Boy. Ông là kĩ sư phần mềm, nhưng các trang web của ông tạo ra lại được giới an ninh mạng thường xuyên sử dụng. Trong đó có Steganographic Decoder dựa trên "steghide"

```bash
sstv -d clue1.wav -o img1.png
sstv -d clue2.wav -o img2.png
sstv -d clue3.wav -o img3.png
```

Xâu chuỗi 3 hints này, hint 2 có vẻ đề cập tới việc các file âm thanh trông rất bất thường (khi HEAR thì chỉ có nhiễu, duration rất tròn khả năng cao được tạo bởi phần mềm), hint 3 kết hợp hint 1 gợi ý rằng thông điệp ẩn có thể được giấu bằng steghide với mật khẩu hidden_stegosaurus

```bash
steghide extract -sf message.wav -p hidden_stegosaurus
```

```text
wrote extracted data to "steganopayload12154.txt".
```

Đọc nội dung giải mã

```bash
cat steganopayload12154.txt
```

```text
academy{the_answer_lies_hidden_in_plain_sight}
```
