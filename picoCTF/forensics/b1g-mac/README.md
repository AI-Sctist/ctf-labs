# B1g_Mac writeup

<img src="./assets/00.png" alt="Problem" width="70%">

---

Luồng hoạt động của chương trình:

- `main()` đọc flag (`_flag_size = 0x12` byte) vào `_flag`, dùng `_flag_index` làm chỉ số.
- `_pLevel` biến đổi 49 → 24 → 30 → 0.
- `listdir()` duyệt đệ quy thư mục `.\test`, chỉ xử lý file theo kiểu so le (file 1, 3, 5, ...).
  Do `main()` hardcode `param_1 = 0` nên hàm được gọi luôn là `hideInFile()`.
- Với `_pLevel = 0`, `hideInFile()` lấy 2 ký tự tiếp theo của flag và gọi `encodeBytes()`.
- `encodeBytes()` ghi đè byte thứ nhất của `param_3` bằng `param_2`, byte thứ hai bằng `param_1`.
  `param_3` trỏ tới `dwLowDateTime`, nên 2 ký tự nằm trong 16 bit thấp của thời gian sửa file.

Các file được chọn là những file có tên chứa "Copy". File zip giữ được timestamp NTFS
và thứ tự file, nên chỉ cần đọc 2 byte thấp của mtime rồi ghép lại.

---

Các file trong `.\test` được nén trong file zip, còn nguyên thứ tự gốc, viết script trích xuất cờ từ FILETIME

```python
import struct
import zipfile

ZIP_PATH = "sample.zip"

# Độ lệch giữa mốc FILETIME (1601-01-01) và Unix epoch (1970-01-01), đơn vị 100 ns.
# Dùng khi cần đổi FILETIME sang Unix time.
FILETIME_EPOCH = 116444736000000000


def extract_ntfs_last_write(extra: bytes) -> int | None:
    """
    Lấy mtime dạng FILETIME thô (64-bit) từ NTFS Extra Field của một ZIP entry.

    Cấu trúc (little-endian):
        Extra block : tag (2B) | size (2B) | data
        NTFS (0x000A): reserved (4B) | các attribute
        Attribute   : tag (2B) | size (2B) | data
        Tag 0x0001  : mtime (8B) | atime (8B) | ctime (8B)

    Trả về None nếu không tìm thấy.
    """
    i = 0
    # Duyệt từng block trong extra field
    while i + 4 <= len(extra):
        tag, size = struct.unpack_from("<HH", extra, i)
        payload = extra[i + 4 : i + 4 + size]

        if tag == 0x000A and size >= 4:  # NTFS Extra Field
            j = 4  # bỏ qua 4 byte reserved
            while j + 4 <= len(payload):
                sub_tag, sub_size = struct.unpack_from("<HH", payload, j)
                sub_data = payload[j + 4 : j + 4 + sub_size]

                if sub_tag == 0x0001 and sub_size >= 24:  # thuộc tính timestamp
                    mtime, atime, ctime = struct.unpack_from("<QQQ", sub_data, 0)
                    return mtime
                j += 4 + sub_size

        i += 4 + size

    return None


FLAG = []

with zipfile.ZipFile(ZIP_PATH, "r") as zf:
    # infolist() giữ đúng thứ tự trong Central Directory, cũng là thứ tự ghép flag
    for info in zf.infolist():
        ntfs_mtime = extract_ntfs_last_write(info.extra)

        # Chỉ các entry có tên chứa "Copy" mang dữ liệu ẩn
        if info.filename.find("Copy") != -1:
            if ntfs_mtime is None:
                continue  # bỏ qua entry không có NTFS timestamp

            # Mỗi entry giấu 2 ký tự trong 16 bit thấp của mtime (byte cao trước).
            # Phần này chỉ ứng với chưa đến 6,6 ms nên không thấy được
            # khi xem thời gian theo cách thông thường.
            FLAG.append((ntfs_mtime >> 8) & 0xFF)
            FLAG.append(ntfs_mtime & 0xFF)

flag_str = "".join(map(chr, FLAG))
print(f"FLAG: {flag_str}")
```

Flag

```text
FLAG: academy{M4cTim35!}
```
