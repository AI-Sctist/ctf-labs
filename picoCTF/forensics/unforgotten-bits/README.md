# UnforgottenBits writeup

<img src="./assets/00.png" alt="Problem" width="70%">

---

Xem bố cục phân vùng và xác định phân vùng chính: partion 004, offset 731136

```bash
mmls disk.flag.img
```

```text
DOS Partition Table
Offset Sector: 0
Units are in 512-byte sectors

      Slot      Start        End          Length       Description
000:  Meta      0000000000   0000000000   0000000001   Primary Table (#0)
001:  -------   0000000000   0000002047   0000002048   Unallocated
002:  000:000   0000002048   0000206847   0000204800   Linux (0x83)
003:  000:001   0000206848   0000731135   0000524288   Linux Swap / Solaris x86 (0x82)
004:  000:002   0000731136   0002097151   0001366016   Linux (0x83)
```

Tiếp tục liệt kê file trong phân vùng chính

```bash
fls -o 731136 disk.flag.img
```

```text
d/d 7130:       home
d/d 11: lost+found
d/d 12: boot
d/d 7121:       etc
d/d 7122:       proc
d/d 7123:       dev
d/d 7124:       tmp
d/d 7125:       lib
d/d 7126:       var
d/d 7127:       usr
d/d 7128:       bin
d/d 7129:       sbin
d/d 7131:       media
d/d 7132:       mnt
d/d 7133:       opt
d/d 7134:       root
d/d 7135:       run
d/d 7136:       srv
d/d 7137:       sys
d/d 2349:       swap
V/V 42721:      $OrphanFiles
```

Để tiện thao tác với các files chưa bị xóa, sử dụng 7z để trích xuất toàn bộ cấu trúc folder chưa bị xóa ra thư mục remain/

```bash
7z x disk.flag.img -oremain/
cd remain/
7z x 2.img -omain/
```

---

Ở đường dẫn `/home/yone` có `gallery`, `irclogs`, `Maildir`, `notes`, `.lynx`, chứa các thành phần sau

```bash
ls -R
```

```text
gallery  irclogs  Maildir  notes

./gallery:
1.bmp  2.bmp  3.bmp  7.bmp

./irclogs:
01  02  07

./irclogs/01:
04

./irclogs/01/04:
'#avidreader13.log'

./irclogs/02:
04  07  09  17  25

./irclogs/02/04:
'#leagueoflegends.log'

./irclogs/02/07:
'#leagueoflegends.log'

./irclogs/02/09:
'#leagueoflegends.log'

./irclogs/02/17:
'#leagueoflegends.log'

./irclogs/02/25:
'#leagueoflegends.log'

./irclogs/07:
17

./irclogs/07/17:
'#common.log'

./Maildir:
cur  new  tmp

./Maildir/cur:
1673722143.M758346P394112Q1.haynekhtnamet:2,S  1673722272.M388674P394146Q8.haynekhtnamet:2,S
1673722272.M345699P394146Q1.haynekhtnamet:2,S  1673722272.M394284P394146Q9.haynekhtnamet:2,S
1673722272.M354727P394146Q3.haynekhtnamet:2,S  1673722272.M406783P394146Q11.haynekhtnamet:2,S
1673722272.M362142P394146Q4.haynekhtnamet:2,S  1673722272.M413082P394146Q12.haynekhtnamet:2,S
1673722272.M370158P394146Q5.haynekhtnamet:2,S  1673722272.M418711P394146Q13.haynekhtnamet:2,S
1673722272.M382945P394146Q7.haynekhtnamet:2,S

./Maildir/new:
1673722272.M424681P394146Q14.haynekhtnamet

./Maildir/tmp:

./notes:
1.txt  2.txt  3.txt
```

Nội dung `.lynx/browsing-history.log`

```text
www.google.com
https://www.google.com/search?q=number+encodings&source=hp&ei=WeC9Y77KJ_iwqtsP0sGu6A0&iflsig=AK50M_UAAAAAY73uaRxDkbHRUH8jn4OVhOgM8riUqvVI&ved=0ahUKEwj-2r_EgL78AhV4mGoFHdKgC90Q4dUDCAk&uact=5&oq=number+encodings&gs_lcp=Cgdnd3Mtd2l6EAMyBggAEBYQHjIFCAAQhgMyBQgAEIYDMgUIABCGAzIFCAAQhgM6DgguEIAEELEDEIMBENQCOgsIABCABBCxAxCDAToRCC4QgAQQsQMQgwEQxwEQ0QM6CAgAELEDEIMBOgsILhCABBCxAxCDAToFCAAQgAQ6CAgAEIAEELEDOggILhCABBDUAjoHCAAQgAQQCjoHCC4QgAQQClAAWI0VYPAXaABwAHgDgAHDA4gB-iKSAQkwLjMuNS40LjOYAQCgAQE&sclient=gws-wiz
https://en.wikipedia.org/wiki/Church_encoding
https://cs.lmu.edu/~ray/notes/numenc/
https://www.wikiwand.com/en/Golden_ratio_base
```

---

Trong thư mục `irclogs`, hầu hết là các đoạn chitchat, riêng đoạn hội thoại `/home/yone/irclogs/01/04/#avidreader13.log` chứa thông tin về password cho steghide và salt + secret key + initialization vector cho AES-256-CBC (do key dài 32 bytes)

- password: akalibardzyratrundle (ghép tên 4 tướng LOL: Akali, Bard, Zyra và Trundle)
- salt: 0f3fa17eeacd53a9
- key: 58593a7522257f2a95cce9a68886ff78546784ad7db4473dbd91aecd9eefd508
- iv: 7a12fd4dc1898efcd997a1b9496e7591

```text
[08:12] <yone786> Ok, let me give you the keys for the light.
[08:12] <avidreader13> I’m ready.
[08:15] <yone786> First it’s steghide.
[08:15] <yone786> Use password: akalibardzyratrundle
[08:16] <avidreader13> Huh, is that a different language?
[08:18] <yone786> Not really, don’t worry about it.
[08:18] <yone786> The next is the encryption. Use openssl, AES, cbc.
[08:19] <yone786> salt=0f3fa17eeacd53a9 key=58593a7522257f2a95cce9a68886ff78546784ad7db4473dbd91aecd9eefd508 iv=7a12fd4dc1898efcd997a1b9496e7591
[08:19] <avidreader13> Damn! Ever heard of passphrases?
[08:19] <yone786> Don’t trust em. I seed my crypto keys with uuids.
[08:20] <avidreader13> Ok, I get it, you’re paranoid.
[08:20] <avidreader13> But I have no idea if that would work.
[08:21] <yone786> Haha, I’m not paranoid. I know you’re not a good hacker dude.
[08:21] <avidreader13> Is there a better way?
[08:22] * yone786 yawns.
[08:24] <yone786> You’re ok at hacking. I’m good at writing code and using it
[08:24] <avidreader13> What language are you writing in?
[08:26] <yone786> C
[08:26] <avidreader13> Oh, I see.
[08:26] <yone786> I’m glad you like it. I’m sure you wouldn’t understand half of what I was doing.
[08:28] <avidreader13> I understand enough, but I do wish you wouldn’t take so much time with it.
[08:28] <yone786> Sorry. Well, I wish you could learn some things.
[08:29] <avidreader13> But it’s an incredible amount of time you spend on it.
[08:29] <yone786> Haha, don’t take it like that.
```

---

Thử dùng password trích xuất steghide 4 file ảnh bmp trong đường dẫn `/home/yone/gallery/`, chỉ giải mã được 3/4 file, `7.bmp` hiện là một bí ẩn

```bash
steghide extract -sf 1.bmp -p akalibardzyratrundle
steghide extract -sf 2.bmp -p akalibardzyratrundle
steghide extract -sf 3.bmp -p akalibardzyratrundle
steghide extract -sf 7.bmp -p akalibardzyratrundle
```

```text
wrote extracted data to "les-mis.txt.enc".
wrote extracted data to "dracula.txt.enc".
wrote extracted data to "frankenstein.txt.enc".
steghide: could not extract any data with that passphrase!
```

Tiếp tục giải mã AES-256-CBC cho extracted data, tuy nhiên không phát hiện điểm bất thường nào trong 3 file giải mã thành công này

```bash
openssl enc -d -aes-256-cbc \
  -K 58593a7522257f2a95cce9a68886ff78546784ad7db4473dbd91aecd9eefd508 \
  -iv 7a12fd4dc1898efcd997a1b9496e7591 \
  -in les-mis.txt.enc \
  -out les-mis.txt
openssl enc -d -aes-256-cbc \
  -K 58593a7522257f2a95cce9a68886ff78546784ad7db4473dbd91aecd9eefd508 \
  -iv 7a12fd4dc1898efcd997a1b9496e7591 \
  -in dracula.txt.enc \
  -out dracula.txt
openssl enc -d -aes-256-cbc \
  -K 58593a7522257f2a95cce9a68886ff78546784ad7db4473dbd91aecd9eefd508 \
  -iv 7a12fd4dc1898efcd997a1b9496e7591 \
  -in frankenstein.txt.enc \
  -out frankenstein.txt
```

---

Tiếp tục điều tra thư mục Maildir, hầu như là mail spam, chỉ có mail `/new/1673722272.M424681P394146Q14.haynekhtnamet` chứa thông tin quan trọng:

- Có hai mail trong cuộc trò chuyện giữa hai người này đã bị xóa khỏi thùng rác

```text
subject: Deleting emails
to: Sten Walker <yone786@gmail.com>
from: Bob Bobberson <azerite17@gmail.com>

Yone,

This is just a reminder to delete all of our emails and scrub your trash can as well. We don't want our precious light falling into the wrong hands. You know the punishment for such 'crimes'.

To the Light and All it reveals,
- The Azerite Maste
```

Thực hiện quét ổ đĩa để tìm dấu vết còn sót lại của hai email này. Thông tin quan trọng:

- azerite17 gợi ý yone786 đặt mật khẩu theo `https://xkcd.com/936/`, và azerite17 cũng đặt như thế, bằng cách ghép các từ khác nhau trong game World of Warcraft
  - Evedence: `I cannot recommend this philosophy of passwords highly enough: https://xkcd.com/936/My only adaptation is that I use unique words from my favorite game, World of Warcraft.`
- yone786 thừa nhận đã làm theo gợi ý của azerite17, và sử dụng mật khẩu đó cho ledger và tài khoản người dùng trên máy tính
  - Evidence: `I've adopted this for my passwords, Azerite. For my most important password, I use it both for my ledger and for my user account on my machine, just so I remember it better without writing it down.`

```bash
strings 2.img | grep "<azerite17@gmail.com>" -C 5
```

```text
x86_64
search lan
nameserver 192.168.98.1
subject: Deleting emails
to: Sten Walker <yone786@gmail.com>
from: Bob Bobberson <azerite17@gmail.com>   <== [ĐÂY]
Yone,
This is just a reminder to delete all of our emails and scrub your trash can as well. We don't want our precious light falling into the wrong hands. You know the punishment for such 'crimes'.
To the Light and All it reveals,
- The Azerite Master
acct
--
Jan 14 18:27:46 localhost auth.err getty[2687]: tcgetattr: I/O error^M
Jan 14 18:27:56 localhost daemon.info init: process '/sbin/getty -L 0 ttyS0 vt100' (pid 2687) exited. Scheduling for restart.
Jan 14 18:27:57 localhost daemon.info init: starting pid 2688, tty '/dev/ttyS0': '/sbin/getty -L 0 ttyS0 vt100'
Jan 14 18:27:57 localhost auth.err getty[2688subject: Re: Enlightened passwords
to: Sten Walker <yone786@gmail.com>
from: Bob Bobberson <azerite17@gmail.com>   <== [ĐÂY]
Very good.
- The Azerite Master
> subject: Re: Enlightened passwords
> to: Bob Bobberson <azerite17@gmail.com>   <== [ĐÂY]
> from: Sten Walker <yone786@gmail.com>
> I've adopted this for my passwords, Azerite. For my most important password, I use it both for my ledger and for my user account on my machine, just so I remember it better without writing it down.
>> subject: Enlightened passwords
>> to: Sten Walker <yone786@gmail.com>
>> from: Bob Bobberson <azerite17@gmail.com>   <== [ĐÂY]
>> Yone,
>> You asked me about good passwords. I have some advice on this topic as it relates greatly to our shared endeavor of spreading light.
>> I cannot recommend this philosophy of passwords highly enough: https://xkcd.com/936/ My only adaptation is that I use unique words from my favorite game, World of Warcraft.
>> Please delete this email as soon as you have taken whatever notes you need and censored any damning details.
>> To the Light and All it reveals,
```

Phân tích:

- Mật khẩu của yone tạo theo `https://xkcd.com/936/` có dạng [word1][word2][word3][word4]
- Nhớ lại mật khẩu để steghide mà yone đã sử dụng: akalibardzyratrundle (ghép tên 4 tướng LOL: Akali, Bard, Zyra và Trundle), trùng khớp với hướng dẫn của `https://xkcd.com/936/` và cũng sử dụng các từ trong game như azerite17
- yone cũng sử dụng mật khẩu này cho user account trên thiết bị, vậy hash của nó sẽ lưu trong `/etc/shadow`

---

Kiểm tra nốt thư mục `/yone/notes`

```bash
cat 1.txt
cat 2.txt
cat 3.txt
```

```text
chizazerite
guldulheen
I keep forgetting this, but it starts like: yasuoaatrox...
```

Sau khi google, `chizazerite` và `guldulheen` có vẻ là từ ngẫu nhiên, tuy nhiên `3.txt` có thể là gợi ý rằng mật khẩu của yone có tiền tố `yasuoaatrox`, vì Yasuo và Aatrox là hai tương trong LOL

---

Trích xuất password hash của yone trong `/etc/shadow`:

- Algorithm: SHA-512
- Salt: cla1B7PQBFEJsglV
- Hash: GJNqE/E0PSjYPsHxtb2/rss/pYlWVREj55hyZh3Qfs13XzjT7DGUCmvAI2jhEludk5MbciZI9Wx.ZZrUxsQaV1

```bash
grep "yone" /etc/shadow
```

```text
yone:$6$cla1B7PQBFEJsglV$GJNqE/E0PSjYPsHxtb2/rss/pYlWVREj55hyZh3Qfs13XzjT7DGUCmvAI2jhEludk5MbciZI9Wx.ZZrUxsQaV1:19369:0:99999:7:::
```

Sử dụng AI tổng hợp danh sách toàn bộ tướng trong LOL, viết script ghép mật khẩu

```python
with open("lol.txt", "r") as inp:
    data = inp.readlines()

    with open("password.txt", "w") as out:
        out.write("yasuoaatroxchizazeriteguldulheen\n")
        out.write("yasuoaatroxguldulheenchizazerite\n")

        for i1 in data:
            for i2 in data:
                out.write(f"yasuoaatrox{i1.strip()}{i2.strip()}\n")
```

Crack mật khẩu bằng John The Ripper

```bash
echo -n '$6$cla1B7PQBFEJsglV$GJNqE/E0PSjYPsHxtb2/rss/pYlWVREj55hyZh3Qfs13XzjT7DGUCmvAI2jhEludk5MbciZI9Wx.ZZrUxsQaV1' > hash.txt
john --format=sha512crypt --wordlist=password.txt hash.txt
```

```text
yasuoaatroxashecassiopeia
```

Vì đã ra mật khẩu rồi nên không cần thiết phải bruteforce tổ hợp 4 tướng khác nhau nữa, thử dùng mật khẩu này để trích xuất giấu tin file `7.bmp`

```bash
steghide extract -sf 7.bmp -p yasuoaatroxashecassiopeia
```

```text
wrote extracted data to "ledger.1.txt.enc".
```

Thử giải mã bằng các cách khác nhau với những thông tin hiện có, nhưng đều thất bại

---

Có thể manh mối nằm ở những file đã bị xóa. Thử soi slack-space, phát hiện dữ liệu còn sót lại trong slack-space file `1.txt`

```bash
icat -s -o 0 2.img 2365 > slack
xxd slack | head -n 5
```

```text
00000000: 6368 697a 617a 6572 6974 650a 3031 3031  chizazerite.0101
00000010: 3030 3130 3130 302e 3031 3030 3130 3031  0010100.01001001
00000020: 3030 3031 3030 2e30 3130 3031 3031 3030  000100.010010100
00000030: 3030 3130 302e 3030 3130 3130 3130 3031  00100.0010101001
00000040: 3031 3031 2e30 3130 3030 3130 3031 3030  0101.01000100100
```

---

Tôi đã thử decode binary và không thu được đc. Tuy nhiên, lịch sử duyệt web của yone `/home/yone/.lynx/browsing-history.log` cung cấp manh mối rất quan trọng, anh ta có search về Golden ratio base, nó khớp với định dạng dữ liệu được tìm thấy trong slack-space

<img src="./assets/01.png" alt="Problem" width="70%">

Golden ratio base sau khi encode từ một số nguyên sẽ có dạng `binary.binary`, Khi đó, nó có thể được phân tách hoặc viết liền. Ví dụ:

- int (65 66 67) -> ascii (ABC) hoặc
- int (65 66 67) -> ascii (A B C)

Ý tôi là chuỗi dữ liệu này rất có thể được nối liền bởi từng cụm Golden ratio base có định dạng <11-bit>.<3-bit>. Thử decode

```python
"""
Tôi biết phải round rồi chuyển về ascii vì khi chạy chay, phát hiện phần nguyên của
số sau giải mã đều là thứ tự ascii
"""

phi = 1.61803
pw = [10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0, 0, -1, -2, -3]

with open("slack", "r") as encode:
    encode.seek(12)  # Bỏ qua 12 kí tự đầu tiên: "chizazerite\n"

    while data := encode.read(15):
        if data[0] == "\x00":
            break

        num = 0
        for i in range(15):
            if data[i] != ".":
                num += pow(phi, pw[i]) * int(data[i])

        print(chr(round(num)), end="")
```

```text
salt=2350e88cbeaf16c9
key=a9f86b874bd927057a05408d274ee3a88a83ad972217b81fdc2bb8e8ca8736da
iv=908458e48fc8db1c5a46f18f0feb119f
```

---

Có thể đây là secret key và initialization vector để giải mã `ledger.1.txt.enc`

```bash
openssl enc -d -aes-256-cbc \
  -K a9f86b874bd927057a05408d274ee3a88a83ad972217b81fdc2bb8e8ca8736da \
  -iv 908458e48fc8db1c5a46f18f0feb119f \
  -in ledger.1.txt.enc
```

```text
avidreader13                                                 PAID
    Les Mis, Dracula, Frankenstein, Swiss Family
    Robinson, Don Quixote, A Tale of Two Cities

513u7h                                                       PAID
    Don Quixote

masterOfSp1n                                                 PAID
    Swiss Family Robinson, A Tale of Two Cities

AwolCoyote                                                   PAID
    Les Mis, Dracula

academy                                                    UNPAID
    academy{f473_53413d_81a40cf0}
```

Flag `academy{f473_53413d_81a40cf0}`
