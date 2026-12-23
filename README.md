# 🧬 DNA HYPER CIPHER

<div align="center">

**Mã hóa file & thư mục ngay trên máy — không tài khoản, không máy chủ, không phụ thuộc Internet**

![Version](https://img.shields.io/badge/Version-12.6-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Engine](https://img.shields.io/badge/Engine-DNQT%20v24-green?style=for-the-badge)
![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM-purple?style=for-the-badge)
![Offline](https://img.shields.io/badge/Encryption-Local-orange?style=for-the-badge)

**🌐 [English](README.en.md)** ·
[⬇️ Tải DNQ_HyperCipher.exe](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t) ·
[📦 GitHub](https://github.com/kcydvn-a11y/DNQ_HyperCipher) ·
[🔐 Khóa phần cứng](HARDWARE_KEY.md) ·
[🧱 Định dạng](docs/FORMAT.md)

</div>

---

## ✨ Tính năng thực tế trong phiên bản 12.6

- Mã hóa một file hoặc toàn bộ thư mục thành gói `.dnq`.
- Giải mã file `.dnq`, hỗ trợ DNQT v22/v23/v24 và mở các định dạng legacy được app nhận diện.
- Không cần tài khoản, máy chủ hoặc kích hoạt để mã hóa/giải mã.
- Không tự gửi dữ liệu qua Internet. Kiểm tra cập nhật là tùy chọn và chỉ lấy metadata từ GitHub.
- Giao diện Việt/English, nút tăng/giảm chữ, chế độ nền tối.
- Hỗ trợ mật khẩu, keyfile do người dùng tạo/chọn, và khóa phục hồi `DNQR-…`.
- Hỗ trợ thêm khóa bảo mật FIDO2/hardware tùy chọn, gồm YubiKey/FIDO2 tương thích.
- Tạo ZIP khóa chứa mật khẩu, keyfile, khóa phục hồi và hướng dẫn mở.
- ZIP khóa có thể đặt mật khẩu riêng bằng WinZip AES-256; gói dữ liệu mã hóa không được gửi qua Gmail.
- Menu chuột phải Windows cho mã hóa nhanh, mã hóa Full và giải mã `.dnq`.
- Kéo/thả một file hoặc thư mục vào cửa sổ; thả vào không tự mã hóa/giải mã.
- Đổi mật khẩu/keyfile ngay trong giao diện hoặc CLI mà không giải mã lại payload.
- Sao chép mật khẩu thủ công, xóa clipboard hiện tại sau 60 giây nếu clipboard vẫn chứa đúng mật khẩu.
- Lịch mã hóa thư mục, Task Windows, Gmail, tiếp tục sau gián đoạn và gói nhiều phần.
- Lưu bản mã nhiều vòng: giữ 1/2/3/tất cả bản theo cấu hình.

---

## 🖱️ Menu chuột phải Windows

DNQ tự cài mục shell theo `HKCU` và không yêu cầu quyền Administrator. Khi mở app, DNQ kiểm tra/cập nhật mục menu nếu cần.

| Thao tác | File | Thư mục | `.dnq` |
|---|:---:|:---:|:---:|
| Mã hóa nhanh | Có | Có | Không |
| Mã hóa Full – đặt mật khẩu trong app | Có | Có | Không |
| Giải mã | Không | Không | Có |

- Chọn nhiều file sẽ được xếp vào hàng đợi `~/.dnq92/queue`.
- Một tiến trình xử lý hàng đợi theo thứ tự.
- Lỗi bất ngờ được ghi vào `~/.dnq92/shell.log` và hiển thị thông báo.
- Có thể tắt bằng `"shell_menu": false` trong `~/.dnq92/settings.json`.
- Gỡ bằng `python dnq_shell.py uninstall`.

---

## ⚡ DNQT v24 / Engine Turbo

DNQT v24 đọc/gửi dữ liệu theo luồng và không tạo thư mục TAR hoặc ciphertext tạm có dung lượng bằng toàn bộ dữ liệu gốc.

```mermaid
flowchart TD
    A["File hoặc thư mục"] --> B["TAR streaming / FileSource"]
    B --> C["Khối nén 4 MiB"]
    C --> D["Khối dữ liệu 1 MiB"]
    D --> E["AONT v24"]
    E --> F["HelixStream"]
    F --> G["ChaCha20-Poly1305"]
    G --> H["AES-256-GCM"]
    H --> I["Tri-Cell + parity"]
    I --> J["PQ Cell"]
    J --> K["Gói .dnq"]
```

### Xử lý dữ liệu

- File: đọc trực tiếp theo luồng.
- Thư mục: tạo TAR thẳng vào hàng đợi engine, không tạo file TAR tạm.
- Nén theo khối 4 MiB.
- Dò dữ liệu khó nén bằng mẫu 16 KiB.
- Khối mã hóa 1 MiB.
- Compression: `fast` dùng zlib-1, `balanced` dùng zstd-3 hoặc zlib-6, `max` dùng LZMA-6.
- Khi dữ liệu sau nén không giảm đủ, engine giữ khối RAW thay vì làm dữ liệu phồng.
- Nhiều khối chạy song song, kết quả trả theo thứ tự, hàng đợi giới hạn để giữ RAM.

### Không đo tốc độ bằng số quảng cáo

Tốc độ thực tế phụ thuộc CPU, dung lượng RAM, nén, SSD/HDD/USB, kích thước file và tải hệ thống. README không đưa con số MB/s cũ vì chúng phụ thuộc máy đo và không dùng để biểu diễn bảo đảm hiệu suất.

---

## 🎯 Chế độ mã hóa

| Chế độ | Tham số trong code | Khi dùng |
|---|---|---|
| **Cân bằng / Qi** | DNQT, parity 32 cho thư mục, vỏ HelixStream, đủ 6 lớp | Mặc định hằng ngày |
| **Tự động** | Chọn dung lượng frame tùy thích ứng | Muốn app tự chọn |
| **Nhanh** | Tối đa throughput, mặc định xác thực `quick` | File/thư mục lớn |
| **Đầy đủ** | Argon2id 4 vòng/256 MiB, parity thư mục 8, mặc định xác thực `full` | Dữ liệu nhạy cảm |

Các chế độ không cắt bỏ lớp bảo mật. Chúng thay đổi chi phí Argon2id, frame/parity và cách xác thực sau mã hóa.

### Kiểm tra sau mã hóa

`verify_after_encrypt` có ba chế độ:

- `full`: đọc lại và xác thực payload, kiểm tra xác thực cuối.
- `quick`: kiểm tra header/khe khóa, cấu trúc và trailer, không quét toàn payload.
- `none`: bỏ bước đọc lại.

Fast mặc định `quick`; Cân bằng/Tự động/Full mặc định `full`. Có thể ghi đè bằng `~/.dnq92/settings.json`.

---

## 🧱 Sáu lớp bảo vệ thực sự trong DNQT

1. **Argon2id**: mật khẩu/keyfile đi qua KDF; chế độ thường dùng 3 vòng/128 MiB, Full dùng 4 vòng/256 MiB.
2. **ChaCha20-Poly1305**: xác thực và mã hóa khối bằng khóa độc lập.
3. **AES-256-GCM**: lớp AEAD thứ hai; nonce theo File ID và chỉ số khối.
4. **Vỏ HelixStream + AONT v24**: vỏ chồng ngoài và All-or-Nothing Transform theo từng khối.
5. **Tri-Cell + parity + Guardian**: phát hiện hỏng, parity XOR tự sửa một khối/nhóm, header/trailer dự phòng và HMAC Guardian.
6. **PQ Cell**: X25519 + ML-KEM-768 ràng buộc khóa dữ liệu qua một shared secret; không thay mật khẩu yếu thành mạnh.

`dnq_turbo.layers()` dùng để liệt kê lớp có thật trong file. File v22 không có AONT/PQ tail; file v23 có PQ tail; file v24 có cả AONT và PQ tail.

---

## 🔐 Khóa bảo mật FIDO2 / YubiKey

Tính năng khóa phần cứng là tùy chọn và **mặc định tắt**.

### Không phải USB lưu trữ

Bạn cần khóa FIDO2 chuyên dụng hỗ trợ `hmac-secret/PRF`, ví dụ YubiKey đời mới tương thích. USB lưu dữ liệu thường không tạo bí mật FIDO2 và không thay thế keyfile/hardware key.

### Cách hoạt động

- Đăng ký khóa tạo credential ID và salt.
- Khóa trả PRF/hmac-secret; bí mật 32 byte không rời khỏi khóa.
- Bí mật được HKDF-SHA512 rồi trộn vào effective keyfile trước Argon2id.
- Khóa phục hồi `DNQR-…` cũng phải cùng khóa phần cứng mới mở được.
- File bắt buộc khóa cứng được đánh dấu `.hw.dnq`.
- Lúc giải mã, bỏ qua khóa phần cứng mà chỉ nhập mật khẩu/keyfile hoặc recovery không đủ để mở.

> ⚠️ Mất khóa phần cứng của file `.hw.dnq` = mất khả năng mở file; không có recovery thay thế độc lập.

### FIDO/điện thoại

- Cắm USB/NFC hoặc luồng hybrid/QR chỉ hoạt động nếu Windows, WebAuthn và thiết bị đều hỗ trợ PRF/hmac-secret.
- Phiên bản này không coi phone/passkey là chắc chắn hỗ trợ nếu hệ thống chỉ hiện “Insert your security key”.
- Có thể thử luồng và nhận lỗi rõ ràng; không tự giả định thiết bị hỗ trợ.

Xem hướng dẫn chi tiết: [HARDWARE_KEY.md](HARDWARE_KEY.md).

---

## 🔄 Đổi mật khẩu / keyfile

Tính năng đổi thông tin đăng nhập áp dụng cho DNQT v22/v23/v24:

1. Chọn file `.dnq`.
2. Nhập mật khẩu hiện tại.
3. Chọn keyfile hiện tại nếu file dùng keyfile.
4. Bấm **ĐỔI MẬT KHẨU/KEYFILE**.
5. Nhập mật khẩu mới tối thiểu 12 ký tự.
6. Chọn keyfile mới hoặc để trống để giữ keyfile cũ.

DNQ xác thực toàn bộ file trước khi cập nhật khe khóa. Khe mật khẩu/keyfile đổi; dữ liệu và khóa recovery được giữ nguyên. Nếu file dùng FIDO2, thao tác vẫn giữ yếu tố phần cứng. Cần dung lượng tạm xấp xỉ kích thước file.

Lệnh CLI:

```powershell
python core\dnq_cli.py rewrap <file.dnq> [--old-keyfile <file>] [--new-keyfile <file>]
```

Khóa recovery không thay thế mật khẩu hiện tại để thao tác rewrap.

---

## ⏰ Lịch tự động + Gmail

Scheduler:

- Chu kỳ: 6 giờ, 12 giờ, 1–3 ngày, tuần, tháng, năm hoặc khoảng tùy nhập.
- Giờ chạy `HH:MM`, ví dụ `23:00`.
- Windows Task chạy đúng giờ; task lưới 5 phút giúp app tiếp tục job dở sau gián đoạn.
- Thư mục nguồn được snapshot trước khi chia phần.
- Mỗi phần dữ liệu khoảng 32 GiB; thay đổi/file mới được để chu kỳ sau.
- Gói nhiều phần nối lại sau reboot hoặc gián đoạn.
- Gói khóa ZIP chứa mật khẩu, keyfile và một recovery duy nhất cho job nhiều phần.
- Có thể lưu trên máy, gửi Gmail hoặc cả hai.
- Gmail dùng app password 16 ký tự.
- App password Gmail được lưu bằng DPAPI trên Windows.
- Bản mã cũ giữ 1/2/3/tất cả theo cấu hình.
- Có thể trỏ thư mục lưu ra Google Drive/OneDrive/Dropbox/USB để có bản sao ngoài máy.

Gmail chỉ nhận gói khóa. Dữ liệu mã hóa không được đính kèm vào email.

---

## 🧱 Định dạng và siêu dữ liệu

### DNQX

File DNQ v12 mới bắt đầu bằng wrapper `DNQX`, rồi magic DNQT v24.

- Tên gốc, loại file/thư mục và độ dài nằm trong metadata đã mã hóa.
- File thường được padding ngẫu nhiên đến bội 64 KiB.
- Padding tối đa dưới 64 KiB; file đã đúng bội không thêm.
- Metadata không che hoàn toàn kích thước hoặc đặc điểm nén.
- Folder không padding vì TAR có kích thước thay đổi.
- File thường dùng parity 1/64; thư mục mặc định 1/32.

### DNQW

File dùng khóa FIDO2 bắt đầu bằng `DNQW` và có descriptor DNQHW1 trước DNQT.

### Legacy

- DNQT v22/v23/v24 đều được đọc.
- DNQA và wrapper đời cũ được nhận diện theo metadata cũ.
- Không chuyển đổi file legacy tại chỗ.
- `tests/golden_v22.dnq` và `tests/golden_v23.dnq` là fixture bắt buộc cho tương thích.

---

## 🛡️ Tri-Cell, quarantine và toàn vẹn

| Tình huống | Kết quả |
|---|---|
| Sai mật khẩu/keyfile | Báo lỗi, không tự quarantine |
| Hỏng nhẹ trong khả năng parity | Tự sửa và tiếp tục xác thực |
| Thiếu dữ liệu hoặc can thiệp nặng | Quarantine |
| File đang quarantine | Recovery cần xác nhận trước khi mở |
| Hash/seal lệch | Cảnh báo hoặc quarantine |
| File bị xóa/ghi đè hoàn toàn | Cần bản sao backup; parity không thay thế backup |

Tri-Cell và parity giúp phát hiện, sửa hỏng nhẹ hoặc cách ly dữ liệu nghi can thiệp. Không làm password mạnh hơn, không thay thế backup và không làm khóa mất còn có thể mở lại.

---

## 🧯 Ransomware và Controlled Folder Access

Ransomware không làm password/phần cứng mạnh hơn, nhưng có thể ghi đè hoặc xóa file `.dnq`, khóa hoặc backup.

Khuyến nghị:

1. Mã hóa trước.
2. Cất `.dnq`, keyfile và recovery ở ba nơi khác nhau.
3. Dùng bản backup 3-2-1.
4. Bật Windows Controlled Folder Access.
5. Nếu app bị chặn ghi thư mục, cho `DNQ_HyperCipher.exe` vào danh sách app được phép.

Chi tiết Windows:

1. Mở **Windows Security** → **Virus & threat protection**.
2. Mở **Ransomware protection**.
3. Bật **Controlled folder access**.
4. Thêm thư mục `.dnq`, khóa và output nếu cần.
5. Nếu DNQ bị chặn, dùng **Allow an app through Controlled folder access**.

---

## 📥 Cài đặt & build

### Chạy bản phát hành

Tải [DNQ_HyperCipher.exe](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t).

Windows 10/11 có thể chạy trực tiếp nếu build đã đóng gói đầy đủ. Không cần tài khoản để mã hóa/giải mã.

### Build từ mã nguồn

```powershell
cd D:\MH\DNQ_v12.7\DNQ_v12.6\DNQ_build
.\build.bat
```

Build tự tạo môi trường venv, kiểm tra import và self-test, đóng gói PyInstaller, rồi ký metadata release bằng Ed25519.

Kết quả:

```text
DNQ_build\dist\DNQ_HyperCipher.exe
DNQ_build\dist\selftest.log
DNQ_build\release_ready\version.json
DNQ_build\release_ready\release_manifest.json
DNQ_build\release_ready\release_manifest.sig
```

### Kiểm thử

```powershell
python tests\dnq_tests.py
python tests\test_tri_cell.py
python tests\test_update.py
python tests\test_release_signing.py
python tests\test_large_file_streaming.py
python tests\test_helix_bach.py
python tests\test_hwkey.py
python tests\test_shell_progress.py
```

Chi tiết format: [docs/FORMAT.md](docs/FORMAT.md).
Chi tiết hardware: [HARDWARE_KEY.md](HARDWARE_KEY.md).

---

## 🔄 Cập nhật bản phát hành

- App kiểm tra `version.json`, `release_manifest.json` và `release_manifest.sig` trong nền.
- Metadata chỉ được chấp nhận khi `app_id` đúng và version mới hơn.
- Download link chỉ chấp nhận GitHub Releases thuộc repo DNQ hoặc Google Drive đúng mẫu.
- Manifest được ký Ed25519; signature ràng buộc manifest và SHA-256 của `version.json`.
- Manifest ràng buộc SHA-256 và kích thước EXE/ZIP.
- App mở trang tải sau khi người dùng xác nhận, không tự tải hoặc chạy EXE.

Private key phát hành được giữ trong `release_keys/release_ed25519.key` và không được upload.

---

## 🔐 Ghi chú bảo mật

- Mật khẩu mạnh là bắt buộc; estimate bits trong UI chỉ là ước lượng, không thay thế mật khẩu ngẫu nhiên dài.
- Keyfile được băm/trộn vào KDF cùng mật khẩu; file `.dnq` và keyfile không nên đặt cùng ổ/lần backup.
- PQ Cell không biến mật khẩu yếu thành mạnh.
- Vỏ ADN/HelixStream không thay thế ChaCha20-Poly1305 và AES-256-GCM.
- Tri-Cell/parity không thay thế AEAD hoặc backup.
- Đội Python/Windows không cung cấp bảo đảm zeroization vật lý; app xóa tham chiếu secret trong worker và clipboard có cơ chế xóa sau 60 giây nếu vẫn đúng mật khẩu.
- Mất đồng thời password, keyfile và recovery: dữ liệu không thể khôi phục.
- Mất khóa FIDO2 của file `.hw.dnq`: không có recovery thay thế độc lập.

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
