# DNA HyperCipher

**Mã hóa file & thư mục trên Windows — không Internet, không máy chủ, không tài khoản.**

**Phiên bản phát hành:** 12.5  
**Nền tảng:** Windows 10 / 11 · 64-bit  
**Định dạng:** `.dnq` · tương thích legacy · bảo toàn thư mục cấu trúc  
**Phiên bản tài liệu:** cập nhật 23/12/2026

<div align="center">

[![Version](https://img.shields.io/badge/Version-12.5-blue?style=for-the-badge)](release_ready/version.json)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-cai-dat)
[![Offline](https://img.shields.io/badge/100%25-Offline-green?style=for-the-badge)](#-bao-mat)
[![KDF](https://img.shields.io/badge/KDF-Argon2id-orange?style=for-the-badge)](#-truyen-thong-ma-hoa)
[![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM-purple?style=for-the-badge)](#-truyen-thong-ma-hoa)

</div>

**Ngôn ngữ:** [English](README.en.md) · **Phiên bản portable:** `DNQ_HyperCipher.exe`

![Giao diện chính DNA HyperCipher](images/screenshot-main.png)

---

## Nội dung

- [Tính năng cốt lõi](#-tinh-nang-cot-loi)
- [Nạp file, thư mục và Kéo–thả](#-nap-file-thu-muc-va-keo--tha)
- [Menu chuột phải](#-menu-chuot-phai)
- [Chế độ mã hóa](#-che-do-ma-hoa)
- [Engine Turbo](#-engine-turbo)
- [Giải mã nhanh và an toàn](#-giai-ma-nhanh-va-an-toan)
- [Khóa và phục hồi](#-khoa-va-phuc-hoi)
- [Tự động mã hóa theo lịch](#-tu-dong-ma-hoa-theo-lich)
- [Gmail và gói khóa](#-gmail-va-goi-khoa)
- [Bạch cầu và Tri-Cell](#-bach-cau-va-tri-cell)
- [Ransomware và Controlled Folder Access](#-ransomware-va-controlled-folder-access)
- [Cài đặt](#-cai-dat)
- [Thông tin phát hành](#-thong-tin-phat-hanh)
- [Bảo mật](#-bao-mat)
- [Liên hệ](#-lien-he)

---

## ✨ Tính năng cốt lõi

- Mã hóa một file hoặc toàn bộ thư mục thành một gói `.dnq`.
- Giải mã file `.dnq` về file gốc hoặc thư mục gốc.
- Hỗ trợ kéo–thả file, thư mục hoặc `.dnq` trực tiếp lên cửa sổ ứng dụng.
- Bảo toàn tên thư mục, đường dẫn tương đối và metadata cần thiết của gói.
- Mật khẩu, keyfile tùy chọn và khóa phục hồi `DNQR-…`.
- Bốn chế độ: Cân bằng, Tự động, Nhanh và Đầy đủ.
- Engine Turbo streaming cho dữ liệu lớn, với nén khối và RAM giới hạn.
- Giải mã theo luồng, xử lý không cần duy trì bản sao trung gian bằng dung lượng gốc.
- Đặt tên file ngẫu nhiên/ẩn danh tùy chọn để che tên gốc.
- Giao diện song ngữ Việt / English.
- Tiền kiểm tra key/password, xác thực và tiến trình không đồng bộ.
- Cơ chế tự phát hiện hỏng nhẹ, tự sửa parity và cách ly nghi can thiệp.
- Mở được gói legacy đời cũ, đặc biệt các bản Turbo/standard trước đó.
- Tự động mã hóa theo lịch và Task Windows.
- Gửi gói khóa qua Gmail; dữ liệu mã hóa không gửi qua email.
- Sao lưu nhiều phần và nối lại khi chạy lại.

---

## 📂 Nạp file, thư mục và Kéo–thả

Ứng dụng nhận dữ liệu bằng nhiều cách:

1. Chọn file bằng nút **File…**.
2. Chọn thư mục bằng nút **Thư mục…**.
3. Kéo thả file, thư mục hoặc `.dnq` vào ô nguồn.
4. Mở `.dnq` từ menu chuột phải hoặc liên kết file.

Với thư mục lớn, ứng dụng xử lý theo luồng thay vì đọc toàn bộ cây vào RAM. Nếu tiến trình bị gián đoạn, dữ liệu và trạng thái chạy chưa hoàn tất được giữ để lần chạy sau có thể tiếp tục hoặc mã hóa lại theo chính sách của lịch.

---

## 🖱️ Menu chuột phải

Bản 12.5 hỗ trợ thao tác trực tiếp trên Windows Explorer:

| Thao tác | File | Thư mục |
|---|---|---|
| **Mã hóa nhanh (DNQ HyperCipher)** | Có | Có |
| **Mã hóa đầy đủ — tự đặt mật khẩu/cấu hình** | Có | Có |
| **Giải mã (DNQ HyperCipher)** | Chỉ `.dnq` | Không |

![Menu chuột phải trên file](images/menu1.png)

![Menu chuột phải trên thư mục](images/menu.png)

Menu chuột phải sẽ mở ứng dụng và nạp ngay mục đã chọn; sau đó người dùng vẫn kiểm tra nguồn, nơi lưu, mật khẩu/keyfile và chế độ trước khi bắt đầu. Nếu thay đổi cài đặt shell, hãy chạy lại chương trình bằng quyền quản trị và kiểm tra mục thực thi hiện tại của `DNQ_HyperCipher.exe`.

---

## 🎯 Chế độ mã hóa

| Chế độ | Ưu tiên | Phù hợp |
|---|---|---|
| ⚖️ **Cân bằng** | Cân bằng tốc độ, dung lượng và chi phí khóa | Sử dụng hàng ngày |
| 🧠 **Tự động** | Chọn tham số theo dung lượng và loại dữ liệu | Người dùng không muốn tinh chỉnh |
| ⚡ **Nhanh** | Tối đa throughput, thời gian chờ ngắn | File/thư mục lớn, dữ liệu đã nén |
| 🏰 **Đầy đủ** | Argon2id mạnh hơn, parity dày hơn | Dữ liệu nhạy cảm, lưu trữ lâu dài |

Cả bốn chế độ đều sử dụng lớp KDF/AEAD chuẩn. Chế độ chỉ thay đổi tham số nén, khung dữ liệu, parity và chi phí Argon2id — không làm giảm tính toàn vẹn hoặc bỏ qua xác thực.

---

## ⚡ Engine Turbo

Engine Turbo DNQT xử lý gói theo pipeline streaming:

```text
Nguồn -> đóng gói metadata -> nén theo khối -> chia khối 1 MiB
     -> xác thực ChaCha20-Poly1305 -> xác thực AES-256-GCM
     -> Tri-Cell/parity -> ghi .dnq
```

### Điểm mạnh

- Không tạo file nén `.tar` hoặc ciphertext tạm có kích thước bằng toàn bộ dữ liệu.
- RAM được giới hạn bởi kích thước khối thay vì dung lượng thư mục.
- Nén bằng Zstandard khi có; fallback sang zlib nếu môi trường không có Zstandard.
- Chia khối đồng đều để dễ giám sát tiến trình và nối lại.
- Giải mã được xác thực từng khối, đồng thời giữ kiểm tra xác thực cuối trước khi thư mục đích được công nhận hoàn tất.
- Hỗ trợ dữ liệu khó nén mà không phồng không kiểm soát.
- Thư mục đích tạm được đổi tên/hoàn tất cuối cùng sau khi xác thực thành công.

### Tối ưu dung lượng

| Dữ liệu | Mức nén |
|---|---|
| `fast` | Ưu tiên tốc độ |
| `balanced` | Cân bằng tốc độ/dung lượng |
| `max` | Ưu tiên dung lượng |

Tốc độ thực tế phụ thuộc CPU, dung lượng cache, loại nén, số nhân xử lý và tốc độ ổ đĩa. Không dùng bảng tốc độ cố định; benchmark nên chạy trên cùng máy, cùng file và cùng ổ để so sánh. Khi ghi/đọc từ HDD mạng hoặc USB chậm, băng thông đĩa thường là nút thắt thay vì engine.

---

## 🔓 Giải mã nhanh và an toàn

Luồng giải mã v12.5 được tối ưu theo các nguyên tắc:

- Đọc và xác thực từng khối thay vì tải toàn bộ gói `.dnq` vào RAM.
- Kiểm tra header/trailer và trạng thái khối trước khi extract.
- Giải nén, AEAD và ghi đĩa chạy theo pipeline streaming.
- Mục đích tạm được cô lập; tên thư mục cuối chỉ xuất hiện sau khi xác thực hoàn tất.
- Nếu sai mật khẩu/keyfile, ứng dụng báo lỗi mà không quarantine oan.
- Nếu hỏng nhẹ trong khả năng parity, ứng dụng tự sửa và cảnh báo.
- Nếu can thiệp nghiêm trọng hoặc thiếu dữ liệu, ứng dụng quarantine thay vì giải mã âm thầm.

Để giải mã nhanh nhất:

1. Giải mã ra ổ SSD thay vì ổ mạng hoặc USB chậm.
2. Dùng bản `.dnq` đầy đủ, không chỉnh sửa/truy cập giữa chừng.
3. Chọn chế độ **Nhanh** nếu dữ liệu đã nén; chế độ **Đầy đủ** tập trung vào bảo mật hơn throughput.
4. Giữ keyfile/mật khẩu trên máy đang chạy thay vì USB chậm.
5. Không chạy đồng thời nhiều tiến trình giải mã trên cùng ổ đĩa.

---

## 🔐 Khóa và phục hồi

DNA HyperCipher hỗ trợ ba thành phần khóa:

- **Mật khẩu:** bí mật do người dùng tạo.
- **Keyfile:** file khóa tùy chọn, có thể tạo ngẫu nhiên.
- **Khóa phục hồi `DNQR-…`:** mã hiện một lần khi mã hóa và nên lưu riêng.

Khuyến nghị:

- Không lưu mật khẩu, keyfile và `.dnq` cùng một ổ hoặc thư mục.
- Sao lưu khóa phục hồi offline.
- Chỉ xóa bản mã gốc sau khi đã mở thử bản `.dnq` và xác nhận dữ liệu.
- Mất đồng thời mật khẩu, keyfile và khóa phục hồi thì nội dung không thể khôi phục.

---

## ⏰ Tự động mã hóa theo lịch

![Cửa sổ lịch tự động](images/screenshot-auto.png)

Scheduler hỗ trợ:

- Chu kỳ: 6 giờ, 12 giờ, 1–3 ngày, tuần, tháng, năm hoặc khoảng thời gian tự nhập.
- Giờ chạy cố định bằng `HH:MM`, ví dụ `23:00`.
- Task Windows để chạy đúng giờ kể cả khi ứng dụng đang đóng.
- Kiểm tra theo chu kỳ khi ứng dụng đang mở.
- Nối tiếp gói nhiều phần thay vì bắt đầu lại từ đầu sau khi tắt máy.
- Giữ 1 / 2 / 3 / tất cả bản mã cũ.
- Hiển thị còn lại, nơi lưu, đường dẫn đầy đủ và trạng thái.
- Tự kiểm tra bằng mật khẩu, keyfile và recovery trước khi đánh dấu hoàn tất.

Lịch được neo vào chu kỳ và giờ đã chọn. Khi thời điểm đã qua, ứng dụng tính lần kế tiếp thay vì chạy ngay với một mốc chưa rõ.

---

## 📧 Gmail và gói khóa

Gói khóa là một file ZIP chứa:

- Mật khẩu (nếu được lưu).
- Keyfile.
- Một khóa phục hồi `DNQR-…`.
- Hướng dẫn phục hồi.

Dữ liệu mã hóa **không gửi qua email**. Gói khóa chỉ nên gửi qua kênh riêng hoặc lưu tách khỏi file `.dnq`.

Nếu dùng Gmail:

- Dùng mật khẩu ứng dụng Gmail 16 ký tự.
- Không dùng mật khẩu đăng nhập Gmail thường.
- Lưu mật khẩu ứng dụng bằng DPAPI trên Windows.
- Bật xác minh hướng dẫn lấy/mở khóa trong tài khoản Gmail.

---

## 🛡️ Bạch cầu và Tri-Cell

Các cơ chế toàn vẹn kết hợp phát hiện, sửa chữa và cách ly:

| Tình huống | Kết quả |
|---|---|
| Sai mật khẩu/keyfile | Báo lỗi, không cách ly |
| Hỏng nhẹ trong khả năng parity | Tự sửa và cảnh báo |
| Can thiệp nặng hoặc thiếu dữ liệu | Cách ly/quarantine |
| Gói đang quarantine | Chỉ mở bằng recovery và xác nhận |
| Hash hoặc `.seal` lệch | Cảnh báo hoặc quarantine |
| Gói bị xóa hoặc ghi đè toàn bộ | Khôi phục bằng backup; parity không thay thế bản sao |

Parity hỗ trợ phục hồi hỏng nhẹ, không làm mật khẩu mạnh hơn và không thay thế backup.

---

## 🛡️ Ransomware và Controlled Folder Access

Ransomware thường không bẻ mật mã; nó ghi đè/xóa file hoặc copy bản đã mã hóa rồi yêu cầu tiền chuộc.

Với `.dnq` DNA HyperCipher:

- Thiếu mật khẩu, keyfile và khóa phục hồi: nội dung gốc không đọc được.
- Hỏng nhẹ: Tri-Cell/parity có thể tự sửa.
- Hỏng nặng hoặc mất gói: dùng bản sao ngoài.
- Không có backup: không có cơ chế “đọc lại file gốc” chỉ từ phần `.dnq` bị mất.

### Bật Controlled Folder Access

1. Mở **Windows Security**.
2. Chọn **Virus & threat protection** → **Ransomware protection**.
3. Bật **Controlled folder access**.
4. Thêm thư mục chứa `.dnq` hoặc khóa vào **Protected folders**.
5. Nếu app bị chặn: **Allow an app through Controlled folder access** → chọn `DNQ_HyperCipher.exe`.

Áp dụng mô hình backup **3-2-1**: ít nhất 3 bản sao, 2 loại lưu trữ, 1 bản ngoài máy.

---

## 📥 Cài đặt

Tải file phát hành:

- Tải bản cài đặt portable: [DNQ_HyperCipher.exe](DNQ_HyperCipher.exe)
- Chạy `DNQ_HyperCipher.exe` tại thư mục phát hành.
- Không cần Python hoặc môi trường runtime riêng.
- Không cần tài khoản, máy chủ hoặc kết nối Internet.
- Với bản portable, giữ cùng thư mục dữ liệu/cấu hình và không đổi tên gói `.dnq`.

### Xác minh file

Các file phát hành có thể được kiểm tra bằng:

- `release_ready/version.json`
- `release_ready/release_manifest.json`
- `release_ready/release_manifest.sig`

Sau khi tải/copy:

1. Đối chiếu `sha256` trong manifest.
2. Kiểm tra `latest_version` là 12.5.
3. Không chạy file nếu hash không khớp hoặc chữ ký phát hành không hợp lệ.

PowerShell:

```powershell
Get-FileHash .\DNQ_HyperCipher.exe -Algorithm SHA256
```

---

## 📦 Thông tin phát hành

| Mục | Giá trị |
|---|---|
| Ứng dụng | DNQ_HyperCipher |
| Phiên bản | 12.5 |
| Ngày phát hành | 23/12/2026 |
| Tệp chính | `DNQ_HyperCipher.exe` |
| Kích thước | 36.326.111 bytes (≈34.64 MiB) |
| SHA-256 | `1ccf598e4df365df20801a0b897dead8b77f0b4b1f3c1fafd2a06763f7e22c34` |

Thông tin chính xác luôn được xác nhận trong `release_ready/release_manifest.json`.

---

## 🧱 Kiến trúc

```text
Sức mạnh mật mã = Argon2id + ChaCha20-Poly1305 + AES-256-GCM + HMAC
Toàn vẹn         = Tri-Cell + parity + hash + .seal
Bản sắc          = DNA / HelixStream tùy chọn ở các bản hỗ trợ
Tương tác        = ứng dụng desktop + Windows shell + lịch Task
```

```mermaid
flowchart TD
    A["File / thư mục"] --> B["Kiểm tra khóa"]
    B --> C["Đóng gói + metadata"]
    C --> D["Nén theo khối"]
    D --> E["ChaCha20-Poly1305"]
    E --> F["AES-256-GCM"]
    F --> G["Parity + .seal"]
    G --> H[".dnq"]
    H --> I["Bạch cầu kiểm hash"]
    I -->|"lệch / nghi can thiệp"| J["Quarantine"]
```

---

## 🔐 Bảo mật

- Bảo mật tối đa phụ thuộc vào mật khẩu mạnh, keyfile riêng và khóa phục hồi riêng.
- Không chia sẻ mật khẩu/keyfile/khóa recovery trong cùng một kênh với `.dnq`.
- Tên gốc có thể che trong gói, nhưng metadata khác vẫn có thể cung cấp dấu hiệu—không xem đây là chế độ ẩn danh tuyệt đối.
- Tri-Cell/parity giúp phát hiện và sửa hỏng nhẹ; không thay thế Argon2id, AEAD hoặc backup.
- Không xóa bản gốc trừ khi người dùng xác nhận; mã hóa không tự thay thế dữ liệu gốc.
- Mọi số đo benchmark trong tài liệu cần được diễn giải cùng máy/ổ đĩa/cấu hình.

---

## 🔧 Liên hệ

- **Tác giả:** Thái Thông
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)
- **Vietcombank:** `9898661918`
- **Chủ tài khoản:** NGUYỄN NGỌC THÁI THÔNG

---

**Cảm ơn bạn đã sử dụng DNA HyperCipher!**  
Dữ liệu của bạn, trên máy của bạn, dưới sự kiểm soát của bạn.
