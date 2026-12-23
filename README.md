# 🧬 DNA HyperCipher

<div align="center">

**Mã hóa file & thư mục ngay trên máy — không Internet, không máy chủ, không tài khoản**

[![Version](https://img.shields.io/badge/Version-12.5-blue?style=for-the-badge)](release_ready/version.json)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-cài-đặt--chạy)
[![Offline](https://img.shields.io/badge/100%25-Offline-green?style=for-the-badge)](#-lưu-ý-bảo-mật)
[![KDF](https://img.shields.io/badge/KDF-Argon2id-orange?style=for-the-badge)](#-kiến-trúc)
[![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM-purple?style=for-the-badge)](#-kiến-trúc)

**🌐 [English version](README.en.md)** · **[⬇️ Tải DNQ_HyperCipher.exe](DNQ_HyperCipher.exe)** · **[✨ Tính năng](#-tính-năng)** · **[⚡ Turbo](#-engine-turbo)** · **[⏱️ Lịch](#-lịch-tự-động--gmail)** · **[🛡️ Bảo mật](#-lưu-ý-bảo-mật)**

</div>

![Giao diện chính DNA HyperCipher](images/screenshot-main.png)

---

## ✨ Tính năng

- **Mã hóa file hoặc thư mục** thành một gói `.dnq`.
- **Giải mã theo luồng** — nhanh, RAM giới hạn, không tạo bản sao ciphertext/cỡ toàn bộ dữ liệu.
- **Mật khẩu + Keyfile + Khóa phục hồi `DNQR-…`**.
- **4 chế độ mã hóa:** Cân bằng, Tự động, Nhanh và Đầy đủ.
- **Nén Turbo:** Zstandard với fallback zlib; phù hợp cả dữ liệu khó nén.
- **Khối xử lý 1 MiB:** giám sát tiến trình, xử lý ổn định và có khả năng nối lại.
- **Menu chuột phải Windows:** mã hóa nhanh, mã hóa đầy đủ và giải mã `.dnq`.
- **Kéo–thả:** thả file, thư mục hoặc `.dnq` trực tiếp vào ứng dụng.
- **Chạy theo lịch:** Task Windows, chu kỳ tùy chọn và giờ cố định `HH:MM`.
- **Gmail:** gửi gói khóa ZIP, không gửi dữ liệu mã hóa qua email.
- **Tri-Cell & parity:** phát hiện hỏng nhẹ, tự sửa khả dĩ, quarantine nghi can thiệp.
- **Bản legacy:** tiếp tục mở các gói đời cũ, đặc biệt Turbo/standard trước đó.
- **Giao diện Việt – English** và tên file ngẫu nhiên tùy chọn.

---

## 🖱️ Menu chuột phải

| Thao tác trong Windows Explorer | File | Thư mục |
|---|:---:|:---:|
| 🟦 **Mã hóa nhanh (DNQ HyperCipher)** | ✅ | ✅ |
| 🔷 **Mã hóa đầy đủ / tự chọn cấu hình** | ✅ | ✅ |
| 🔓 **Giải mã (DNQ HyperCipher)** | Chỉ `.dnq` | — |

<div align="center">
<img src="images/menu1.png" alt="Menu chuột phải với file" width="49%">
<img src="images/menu.png" alt="Menu chuột phải trên thư mục" width="49%">
</div>

Menu shell mở ứng dụng và nạp mục đã chọn; sau đó vẫn kiểm tra nguồn, nơi lưu, khóa và chế độ trước khi chạy.

---

## ⚡ Engine Turbo

Turbo DNQT dùng pipeline streaming thay vì xử lý toàn bộ thư mục trong RAM:

```mermaid
flowchart LR
    A["📁 File / Thư mục"] --> B["📦 Metadata"]
    B --> C["🗜️ Nén theo khối"]
    C --> D["✂️ Khối 1 MiB"]
    D --> E["🔐 ChaCha20-Poly1305"]
    E --> F["🔐 AES-256-GCM"]
    F --> G["🛡️ Tri-Cell + parity"]
    G --> H["💾 Gói .dnq"]
```

| Điểm mạnh | Mô tả |
|---|---|
| **Streaming end-to-end** | Không đọc toàn bộ thư mục hoặc tạo ciphertext tạm bằng dung lượng dữ liệu gốc |
| **RAM giới hạn** | RAM phụ thuộc kích thước khối, không phụ thuộc dung lượng thư mục |
| **Nén chọn mức** | `fast` · `balanced` · `max` |
| **Parity** | Tự sửa hỏng nhẹ trong khả năng và cách ly can thiệp nặng |
| **Giải mã theo luồng** | Xác thực từng khối, thư mục đích được hoàn tất sau kiểm tra cuối |
| **Dữ liệu khó nén** | Không phình dung lượng không kiểm soát như pipeline cũ |

> Tốc độ thực tế phụ thuộc CPU, số nhân, cache, nén và tốc độ ổ đĩa. HDD, USB hoặc ổ mạng có thể là nút thắt; nên benchmark trên cùng máy, cùng file và cùng ổ để so sánh công bằng.

---

## 🎯 Chế độ mã hóa

| Chế độ | Ưu tiên | Khi dùng |
|---|---|---|
| ⚖️ **Cân bằng** *(mặc định)* | Cân bằng tốc độ / dung lượng / bảo mật | Sử dụng hàng ngày |
| 🧠 **Tự động** | Chọn tham số theo dung lượng | Để ứng dụng quyết định |
| ⚡ **Nhanh** | Tối đa throughput | File/thư mục lớn hoặc đã nén |
| 🏰 **Đầy đủ** | Argon2id mạnh hơn + parity dày | Dữ liệu nhạy cảm, lưu trữ dài |

Tất cả chế độ đều dùng KDF/AEAD chuẩn. Chế độ chỉ thay tham số nén, khung dữ liệu, parity và chi phí khóa.

---

## 🔓 Giải mã nhanh & an toàn

Luồng giải mã 12.5:

1. Đọc `.dnq` theo khối thay vì nạp toàn bộ file vào RAM.
2. Kiểm tra header, trailer, hash, `.seal` và trạng thái từng khối.
3. Xác thực, giải nén và ghi đĩa theo pipeline.
4. Sai mật khẩu/keyfile → báo lỗi, **không cách ly oan**.
5. Hỏng nhẹ trong khả năng parity → tự sửa + cảnh báo.
6. Can thiệp nặng hoặc thiếu dữ liệu → quarantine, không giải mã âm thầm.

**Mẹo giải mã nhanh:**

- Giải mã ra SSD thay vì ổ mạng/USB chậm.
- Giữ `.dnq` đầy đủ và không mở/chỉnh sửa trong lúc chạy.
- Dùng chế độ **Nhanh** cho dữ liệu đã nén.
- Dùng local keyfile thay vì keyfile trên USB chậm khi có thể.
- Không giải mã nhiều job song song trên cùng ổ đĩa.

---

## 🔐 Khóa & phục hồi

DNA HyperCipher hỗ trợ ba thành phần khóa:

- **Mật khẩu** do người dùng tạo.
- **Keyfile** tùy chọn.
- **Khóa phục hồi `DNQR-…`**, hiển thị một lần khi mã hóa.

> Không lưu đồng thời mật khẩu, keyfile, khóa phục hồi và `.dnq` trên cùng ổ hoặc cùng thư mục.

Mất đồng thời mật khẩu, keyfile và `DNQR-…` → nội dung không thể khôi phục.

---

## ⏰ Lịch tự động + Gmail

![Cửa sổ lịch tự động](images/screenshot-auto.png)

1. Chọn thư mục cần mã hóa và nơi lưu `.dnq`.
2. Chọn chu kỳ: `6 giờ`, `12 giờ`, `1–3 ngày`, tuần, tháng, năm hoặc khoảng thời gian tự nhập.
3. Chọn giờ chạy bằng `HH:MM`, ví dụ `23:00`.
4. Chọn nơi lưu khóa: máy, Gmail hoặc cả hai.
5. Chọn giữ 1 / 2 / 3 / tất cả bản mã cũ.

**Cải tiến lịch 12.5**

- Task Windows chạy đúng giờ, app đang mở kiểm tra theo chu kỳ.
- Lịch hiển thị tên thư mục, rê chuột xem đường dẫn và nơi lưu.
- Cột **Còn lại** đổi màu theo độ khẩn: đỏ ≤ 1 giờ · vàng ≤ 24 giờ · xanh ≤ 7 ngày.
- Gói nhiều phần nối dần; tắt máy chỉ làm lại phần chưa hoàn tất.
- Tự kiểm tra bằng mật khẩu + keyfile + recovery trước khi coi job hoàn thành.
- Mật khẩu ứng dụng Gmail lưu bằng DPAPI trên Windows.

### Gói khóa Gmail

Gói ZIP chứa mật khẩu, keyfile, khóa `DNQR-…` và hướng dẫn phục hồi. **Dữ liệu mã hóa không được gửi qua email.**

> Dùng **mật khẩu ứng dụng Gmail 16 ký tự**, không dùng mật khẩu đăng nhập Gmail thường.

---

## 🛡️ Tri-Cell & Bạch cầu

| Tình huống | Kết quả |
|---|---|
| Sai mật khẩu / keyfile | Báo lỗi, **không quarantine** |
| Hỏng nhẹ trong khả năng parity | Tự sửa + cảnh báo |
| Can thiệp nặng / thiếu dữ liệu | **Quarantine** |
| Gói đang quarantine | Chỉ mở bằng recovery + xác nhận |
| Hash hoặc `.seal` lệch | Cảnh báo hoặc quarantine |
| File bị xóa / ghi đè hoàn toàn | Cần bản sao backup |

---

## 🛡️ Ransomware

Ransomware thường không bẻ phần mềm mã hóa. Chúng ghi đè/xóa file hoặc copy dữ liệu rồi yêu cầu tiền chuộc.

Với file `.dnq`:

- Thiếu mật khẩu / keyfile / recovery → không đọc được nội dung.
- Hỏng nhẹ → parity có thể tự sửa.
- Hỏng nặng → quarantine, không giải mã âm thầm.
- File `.dnq` bị xóa hoặc ghi đè hoàn toàn → cần bản sao; parity không thay thế backup.

**Khuyến nghị:** mã hóa → tách `.dnq` và khóa → bật Windows Controlled Folder Access → backup theo mô hình **3-2-1**.

---

## 🧱 Kiến trúc

```text
Bảo mật mật mã = Argon2id + ChaCha20-Poly1305 + AES-256-GCM + HMAC
Toàn vẹn       = Tri-Cell + parity + hash + .seal
Xử lý dữ liệu  = streaming + nén khối + khối 1 MiB
Tương tác      = desktop + Windows context menu + Task Scheduler
```

---

## 📥 Cài đặt & chạy

**Chạy bản phát hành:**

- Tải [DNQ_HyperCipher.exe](DNQ_HyperCipher.exe).
- Chạy trực tiếp trên Windows 10 / 11 64-bit.
- Không cần Python, tài khoản hoặc máy chủ.
- Không cần Internet để mã hóa/giải mã dữ liệu.

**Xác minh bản phát hành**

```powershell
Get-FileHash .\DNQ_HyperCipher.exe -Algorithm SHA256
```

| Mục | Giá trị |
|---|---|
| Phiên bản | **12.5** |
| Ngày phát hành | **23/12/2026** |
| Kích thước | **36.326.111 bytes** |
| SHA-256 | `1ccf598e4df365df20801a0b897dead8b77f0b4b1f3c1fafd2a06763f7e22c34` |

Thông tin chính thức luôn được xác nhận trong [`release_ready/release_manifest.json`](release_ready/release_manifest.json).

---

## 🔐 Lưu ý bảo mật

- Bảo mật thực tế phụ thuộc mật khẩu mạnh, keyfile riêng và khóa phục hồi riêng.
- Tên gốc có thể được che tùy chọn; không xem đây là chế độ ẩn danh tuyệt đối.
- Tri-Cell/parity phục vụ toàn vẹn và sửa hỏng nhẹ, không thay thế mật khẩu mạnh hoặc backup.
- Không xóa file gốc trừ khi đã mở thử bản `.dnq` và xác nhận dữ liệu.

---

## 🔧 Liên hệ

- **Tác giả:** Thái Thông
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)
- **Vietcombank:** `9898661918`
- **Chủ tài khoản:** NGUYỄN NGỌC THÁI THÔNG

---

<div align="center">

**Cảm ơn bạn đã sử dụng DNA HyperCipher!** 🧬

*Dữ liệu của bạn, trên máy của bạn, dưới sự kiểm soát của bạn.*

</div>
