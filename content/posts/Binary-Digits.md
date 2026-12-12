+++
date = '2026-11-05T06:02:59+07:00'
draft = false
title = 'Binary Digits'
summary = 'Recover hidden image data from a binary digit file using CyberChef.'
categories = ['Forensics']
platforms = ['picoCTF 2026']
tags = ['For', 'Easy', 'picoCTF 2026']
difficulty = 'Easy'
+++

## ID · Binary Digits

### Mục tiêu

Xác định ý nghĩa của chuỗi ký tự `0`/`1` trong `digits.bin` và tìm flag được thể hiện sau quá trình giải mã.

![Binary Digits challenge page](/images/writeups/binary-digits/challenge.png)

### Artifact

- Tên file: `digits.bin`
- SHA-256: chưa xác định trong workspace; lấy bằng lệnh `sha256sum digits.bin` hoặc `Get-FileHash .\digits.bin -Algorithm SHA256`
- Loại file theo `file`: chưa có kết quả `file` trong workspace; screenshot tải file ghi kích thước `71,728 bytes` và nội dung quan sát là chuỗi `0`/`1`
- Challenge file: [digits.bin](https://challenge-files.cylabacademy.net/library/819e05da202722f7847eab5c0efdedc194be8a2bc19e6b436d057c8514ae70bc/digits.bin)

### Quan sát ban đầu

![Downloading digits.bin](/images/writeups/binary-digits/download.png)

File có 71,728 bytes. Nội dung được hiển thị chủ yếu bằng các ký tự `1` và `0`, nên đây là dữ liệu nhị phân được biểu diễn dưới dạng văn bản ASCII thay vì một chuỗi ngẫu nhiên. Vì 71,728 chia hết cho 8, một giả thuyết hợp lý là các nhóm 8 bit biểu diễn từng byte.

### Giả thuyết 1

Mỗi nhóm tám ký tự `0`/`1` tương ứng với một byte 8-bit. Giải mã chuỗi theo đúng thứ tự từ trái sang phải sẽ tạo ra chuỗi văn bản có thể chứa flag.

#### Phép kiểm tra

```bash
sha256sum digits.bin
file digits.bin
wc -c digits.bin
```

- `sha256sum`: tính fingerprint SHA-256 để ghi nhận bản artifact đã kiểm tra.
- `file`: nhận diện loại file dựa trên nội dung.
- `wc -c`: đếm tổng số byte; kết quả tham chiếu trong bài là `71728`.

Sau đó giải mã bằng Python để tạo một artifact trung gian:

```bash
python3 -c 'import pathlib,re; s=pathlib.Path("digits.bin").read_text(); b="".join(re.findall(r"[01]", s)); pathlib.Path("decoded.bin").write_bytes(bytes(int(b[i:i+8], 2) for i in range(0, len(b), 8)))'
sha256sum decoded.bin
strings -n 4 decoded.bin
```

- `read_text()`: đọc artifact dưới dạng chuỗi ký tự.
- `re.findall(r"[01]", s)`: loại bỏ ký tự ngoài `0`/`1` nếu file có newline hoặc khoảng trắng.
- `int(..., 2)`: chuyển mỗi nhóm 8 bit thành byte.
- `range(0, len(b), 8)`: duyệt đúng từng khối 8 bit.
- `strings -n 4`: lấy chuỗi ký tự liên tục có độ dài tối thiểu 4 ký tự trong artifact đã giải mã.

Kết quả ghi nhận trên CyberChef là chuỗi flag xuất hiện trực tiếp trong **Output** sau khi giải mã và render:

```text
academy{h1dd3n_1n_th3_b1n4ry_5a7375c5}
```

Dòng output này quyết định bước tiếp theo: giữ chuỗi trong format `academy{...}` làm ứng viên duy nhất để nộp vào challenge.

![CyberChef recipe and rendered output](/images/writeups/binary-digits/cyberchef.png)

#### Cấu hình tương đương trong CyberChef

```text
From Binary
  Delimiter: Space
  Byte length: 8

Render Image
  Input format: Raw
```

- `Delimiter: Space`: mô tả cách CyberChef tách dữ liệu nhị phân.
- `Byte length: 8`: gom tám ký tự `0`/`1` thành mỗi byte.
- `Render Image`: thử render byte đã giải mã dưới định dạng thô.
- `Input format: Raw`: không ép dữ liệu qua một encoding khác.

Trong screenshot, byte sau giải mã được nhận ra dưới dạng chuỗi văn bản trong Output; vì vậy `Render Image` không thay đổi kết luận và không được coi là bằng chứng flag nằm trong pixel.

### Artifact trung gian

- Tên: `decoded.bin`
- Cách tạo: Python đọc `digits.bin`, lấy các ký tự `0`/`1`, gom từng 8 bit thành một byte và ghi ra `decoded.bin`.
- SHA-256: chạy `sha256sum decoded.bin` sau khi tạo artifact tại máy của người phân tích.

### Kiểm tra false positive

- Chuỗi `0`/`1` thô không được coi là kết quả vì chưa giải mã thành byte.
- Output giải mã nào không tuân theo prefix `academy{` và suffix `}` được loại khỏi ứng viên nộp.
- Việc `Render Image` có thể không tạo ra hình hợp lệ không làm thay đổi output văn bản đã xuất hiện sau `From Binary`.
- Chuỗi `academy{h1dd3n_1n_th3_b1n4ry_5a7375c5}` được giữ lại vì xuất hiện sau phép giải mã nhất quán 8-bit và khớp format flag của challenge.

### Kết quả

Flag được tạo từ đầu ra thô sau `From Binary`, không phải từ metadata của file hay tên challenge:

```text
academy{h1dd3n_1n_th3_b1n4ry_5a7375c5}
```

### Bài học

Clue: chuỗi `0`/`1` có 71,728 byte.  
Tool: `From Binary` với độ dài byte 8 hoặc Python với `int(..., 2)`.  
Evidence: chuỗi `academy{...}` xuất hiện trong output sau khi gom đúng 8 bit thành từng byte.
