# 🧬 DNA HYPER CIPHER

<div align="center">
<img src="images/logo.png" alt="DNA Hyper Cipher logo" width="96">
</div>

**🌐 [English version](README.en.md)** · Mã hóa file & thư mục ngay trên máy bạn — không cần Internet, không máy chủ, không tài khoản

![Version](https://img.shields.io/badge/Version-12.5-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![KDF](https://img.shields.io/badge/KDF-Argon2id-green?style=for-the-badge)
![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM-purple?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-Offline-orange?style=for-the-badge)

> Kiến trúc nhiều lớp lấy cảm hứng từ ADN · lõi mật mã chuẩn · tự phát hiện, tự sửa & cách ly khi file bị can thiệp · **engine Turbo streaming** cho thư mục lớn.

**[⬇️ Tải bản cài đặt (.exe)](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t)** · **[💽 Ổ đĩa ảo](#-ổ-đĩa-ảo-có-mật-khẩu-mới)** · **[📦 GitHub](https://github.com/kcydvn-a11y/DNQ_HyperCipher)** · **[✨ Tính năng](#-tính-năng-cốt-lõi)** · **[🖱️ Menu chuột phải](#-menu-chuột-phải)** · **[⚡ Turbo](#-engine-turbo-v22)** · **[⏱️ Lịch tự động](#-tự-động-mã-hóa-theo-lịch--gmail)** · **[🛡️ Ransomware](#-về-ransomware)** · **[🔐 Bảo mật](#-ghi-chú-bảo-mật)**

![Giao diện chính DNA Hyper Cipher](images/screenshot-main.png)

---

## 💽 Ổ đĩa ảo có mật khẩu (mới)

Mở khóa một lần rồi làm việc như trên ổ đĩa bình thường: mở, sửa, lưu file trực tiếp, **không phải mã hóa hay giải mã thủ công**. Dữ liệu trên đĩa luôn ở dạng mã hóa; khóa ổ là đóng lại.

### Điểm mạnh

- **Làm việc nhanh:** không cần giải mã ra, sửa xong rồi mã hóa lại.
- **Mã hóa theo từng khúc (AES-256-GCM, khóa từ mật khẩu qua scrypt):** sửa file lớn không phải ghi lại toàn bộ.
- **Hỏi mật khẩu theo chương trình:** khi bật, chương trình lạ muốn đọc file phải được bạn xác nhận.
- **Thùng rác mã hóa:** lấy lại file xóa nhầm hoặc bản bị ghi đè.
- **Sao lưu một nút:** mang cả kho sang máy khác, dữ liệu vẫn mã hóa.

### Chuẩn bị

- Cài [WinFsp](https://winfsp.dev/rel/) một lần trên mỗi máy (bắt buộc để tạo và mở ổ ảo).
- Đặt mật khẩu ít nhất 12 ký tự và cất ở nơi an toàn. Quên mật khẩu có thể mất toàn bộ dữ liệu trong ổ.

### Tạo ổ

- **Ổ mới:** bấm “+ Tạo ổ mới”, chọn đĩa lưu dữ liệu, đặt mật khẩu.
- **Từ thư mục có sẵn:** bấm “Tạo ổ từ thư mục có sẵn”. Mặc định giữ bản gốc; chọn “Chuyển hẳn vào ổ” thì bản gốc chỉ bị xóa sau khi kiểm tra khớp. Bản gốc còn lại không được bảo vệ.

### Mở khóa và khóa ổ

- Mở khóa bằng mật khẩu, ổ hiện trong This PC. Làm xong bấm “Khóa” hoặc “Khóa tất cả”.
- Có thể bật tự khóa khi rời máy (không khóa ổ đang có file mở). Tắt máy là ổ khóa.
- “Nhớ trên máy này” tiện hơn nhưng ai dùng được tài khoản Windows của bạn cũng mở được ổ.

### Khôi phục file

- Mở khóa ổ → “Tùy chọn” → “Thùng rác của ổ” → chọn file → Khôi phục.
- Bản cũ được giữ 7 ngày. Quá 2 GB mà đĩa sắp đầy thì bỏ bản cũ nhất. Xóa file chưa giải phóng chỗ trống cho đến khi dọn thùng rác.

### Sao lưu và chuyển máy

- “Tùy chọn” → “Sao lưu ổ ra USB / nơi khác…”.
- Ở máy mới: cài WinFsp và DNQ, chép thư mục DNQ_Kho_… vào đĩa, bấm “Mở kho mã hóa đã có” rồi nhập mật khẩu. Hai bản không tự đồng bộ.

> ⚠️ Giới hạn cần biết: đây không phải phần mềm diệt virus. Virus mượn chương trình đã được cho phép vẫn có thể đọc hoặc phá file. File chép ra ngoài và file tạm ở ổ C không được bảo vệ. Ổ ảo không thay cho sao lưu, và không thay cho BitLocker khi mất máy.

---

## ✨ TÍNH NĂNG CỐT LÕI

- **Mã hóa file hoặc cả thư mục** → một file `.dnq`, streaming, RAM giới hạn.
- **Mật khẩu + Keyfile + Khóa phục hồi `DNQR-…`** (hiện một lần khi mã hóa).
- **Engine Turbo (DNQT v22)** — nhanh gấp nhiều lần bản cũ, dung lượng gần bằng file gốc với dữ liệu đã nén sẵn.
- **Tự phát hiện + tự sửa hỏng nhẹ + cách ly** khi nghi can thiệp; **Bạch cầu** theo dõi hash và dấu `.seal`.
- **Lịch tự động + Gmail** — chọn chu kỳ và giờ trong ngày (vd `23:00`).
- Giấu tên gốc tùy chọn, song ngữ Việt / English, khởi động nhanh, mở được file đời cũ (v14–v21).
- **Menu chuột phải Windows** — mã hóa nhanh hoặc mã hóa đầy đủ, giải mã trực tiếp file `.dnq`.
- **Giải mã theo luồng** — tối ưu RAM, xác thực từng khối và giảm tốn thời gian chờ.
- **Quản lý khóa tách chỗ** — mật khẩu, keyfile và khóa phục hồi có thể lưu/truyền riêng khỏi file `.dnq`.
- **Chống treo khi chạy lớn** — xử lý theo khối 1 MiB, giới hạn RAM và chia tiến trình theo phần.
- **Chạy portable** — bản `.exe` phát hành không cần Python hoặc tài khoản.

---

## 🖱️ MENU CHUỘT PHẢI

Bản 12.5 cho phép thao tác trực tiếp trong Windows Explorer:

| Thao tác | File | Thư mục |
|---|:---:|:---:|
| **Mã hóa nhanh (DNQ HyperCipher)** | Có | Có |
| **Mã hóa đầy đủ — cấu hình trong ứng dụng** | Có | Có |
| **Giải mã (DNQ HyperCipher)** | Chỉ `.dnq` | Không |

<div align="center">
<img src="images/menu1.png" alt="Menu chuột phải file" width="49%">
<img src="images/menu.png" alt="Menu chuột phải thư mục" width="49%">
</div>

Menu chuột phải mở ứng dụng và nạp mục đã chọn. Sau đó người dùng vẫn kiểm tra mật khẩu, keyfile, chế độ và nơi lưu trước khi bắt đầu.

---

## ⚡ ENGINE TURBO (v22)

Bản cũ (v21) chậm với thư mục rất lớn vì lớp định dạng viết bằng Python thuần và parity dày. **Turbo giữ nguyên lớp bảo mật thật** (Argon2id + ChaCha20-Poly1305 + AES-256-GCM) và viết lại đường xử lý theo luồng.

| | Bản cũ (v21) | Turbo (v22) |
|---|---|---|
| Mã hóa | ~1,5 MB/s | ~320 MB/s * |
| Giải mã | ~1,6 MB/s | ~480 MB/s * |
| File khó nén | phình ×3,76 | ~×1,03 |

\* Đo trên máy thử 1 nhân CPU, dữ liệu trong cache; ổ đĩa thật sẽ chậm hơn. Nhiều nhân CPU: nén và mã hóa chạy song song.

**Điểm nổi bật Turbo**

- **Streaming end-to-end:** tar thư mục → nén theo khối → cắt khúc 1 MiB → hai lớp AEAD → ghi. Không file tạm cỡ dữ liệu, không giới hạn 20 GiB / 100.000 file như bản cũ.
- **Giải mã & bung thư mục theo luồng** — thư mục đích chỉ đổi tên ra thật sau khi xác thực cuối đạt.
- **Nén chọn mức:** `fast` / `balanced` / `max` (cài trong settings). Thư mục mã nguồn 62 MB tham khảo: tar.gz 15,2 MB · Turbo cân bằng 15,9 MB · Turbo max 12,0 MB.
- **Parity tự sửa:** mặc định 1 khúc / 32 khúc (+~3% dung lượng). Chế độ Đầy đủ dùng parity dày hơn. Header và trailer có bản sao ở cuối file.
- **File v21 cũ vẫn mở bình thường.**

Với thư mục ~1 TB, tốc độ thực tế thường do ổ đĩa quyết định (HDD ~100–150 MB/s, SSD nhanh hơn). Lịch tự động chia phần ~32 GiB: tắt máy giữa chừng chỉ làm lại phần dở.

---

## 🧱 KIẾN TRÚC

```
Bảo mật mật mã = Argon2id × (ChaCha20-Poly1305 ⊕ AES-256-GCM) × HMAC
Toàn vẹn       = Tri-Cell (phát hiện + tự sửa + cách ly) × Bạch cầu
Bản sắc        = lớp ADN / HelixStream (tùy chọn, chồng ngoài)
```

```mermaid
flowchart TD
    A["📁 File / Thư mục"] --> B["📦 Gói + metadata"]
    B --> C["🗜️ Nén theo khối"]
    C --> D["🔒 ChaCha20-Poly1305"]
    D --> E["🔒 AES-256-GCM"]
    E --> F["🛡️ Tri-Cell + parity"]
    F --> G["💾 .dnq + .seal"]
    G -.-> I["⚪ Bạch cầu"]
    I -.->|"hash/seal lệch"| J["🚫 Quarantine"]
```

---

## 🎯 CHẾ ĐỘ MÃ HÓA

Cả bốn chế độ đều dùng đủ lớp mật mã chuẩn. Khác nhau chủ yếu ở frame / parity và (Đầy đủ) chi phí Argon2id.

| Chế độ | Ghi chú | Khi dùng |
|---|---|---|
| ⚖️ **Cân bằng** *(mặc định)* | Turbo balanced, parity chuẩn | Hằng ngày |
| 🧠 **Tự động** | App chọn thông số theo dung lượng | Để app quyết |
| ⚡ **Nhanh** | Ưu tiên thông lượng | File / thư mục lớn |
| 🏰 **Đầy đủ** | Argon2id mạnh hơn + parity dày hơn | Dữ liệu rất nhạy cảm |

---

## ⏰ TỰ ĐỘNG MÃ HÓA THEO LỊCH + GMAIL

![Cửa sổ lịch tự động](images/screenshot-auto.png)

1. Chọn **thư mục cần mã hóa** và **nơi lưu** bản `.dnq`.
2. **Lặp lại mỗi** — `6 giờ` · `12 giờ` · `1 ngày` · `3 ngày` · `tuần` · `tháng` · `năm` (hoặc gõ `8 giờ`, `10 ngày`…).
3. **Giờ chạy** — chỉ cần `HH:MM` (vd `23:00`). Mốc = hôm nay đúng giờ đó; nếu đã qua thì ngày mai. Chu kỳ tuần + `23:00` ≈ mỗi tuần vào 23:00.
4. **Khóa để đâu** — Gmail / máy / cả hai. **Bản mã cũ** — giữ 1 / 2 / 3 / tất cả.

Nút nhanh: **20:00 · 08:00 · 23:00**.

**Gói khóa** (zip): mật khẩu + keyfile + một mã `DNQR-…` + hướng dẫn. **Dữ liệu mã hóa không gửi qua email.**

**Cải tiến lịch (12.5)**

- Task Windows đặt **đúng giờ** hẹn (thêm lưới an toàn 5 phút); app đang mở tự kiểm tra khoảng 20 giây.
- Bảng lịch hiện **tên thư mục**; rê chuột xem đường dẫn đầy đủ, nơi lưu, trạng thái. Cột **Còn lại** + màu theo độ gần (đỏ ≤ 1 giờ, vàng ≤ 24 giờ, xanh ≤ 7 ngày).
- Gói nhiều phần **nối dần**, tắt máy giữa chừng vẫn làm tiếp.
- Tự kiểm tra mở lại bằng mật khẩu+keyfile **và** recovery trước khi coi là xong.
- App password Gmail lưu bằng **DPAPI** trên Windows.

> Dùng **mật khẩu ứng dụng Gmail 16 ký tự**, không dùng mật khẩu đăng nhập Gmail thường.

---

## 🛡️ TRI-CELL & BẠCH CẦU

| Tình huống | Kết quả |
|---|---|
| Sai mật khẩu / keyfile | Báo lỗi, **không** cách ly |
| Hỏng nhẹ (trong khả năng parity) | Tự sửa + cảnh báo |
| Can thiệp nặng / thiếu dữ liệu | **Quarantine** |
| Đang quarantine | Chỉ mở bằng `DNQR` + **xác nhận** |
| Hash hoặc `.seal` lệch / file mất | Cảnh báo hoặc quarantine |

---

## 🛡️ VỀ RANSOMWARE

Ransomware thường **không bẻ** phần mềm mã hóa của bạn. Chúng copy hoặc ghi đè file, rồi đòi tiền để “trả” khóa của chúng.

Với file `.dnq` của DNA Hyper Cipher:

- **Không có mật khẩu / keyfile / khóa phục hồi** → nội dung gốc **không đọc được** (đã là ciphertext chuẩn).
- File bị sửa nhẹ hoặc hỏng cục bộ → Tri-Cell / Turbo parity có thể **tự sửa** một phần; hỏng nặng → **cách ly**, không giải mã âm thầm.
- File bị **xóa hoặc ghi đè hoàn toàn** → giống mọi dữ liệu trên ổ: cần **bản sao** (USB, ổ rời, cloud có lịch sử phiên bản).

**Thực hành khuyến nghị:** mã hóa trước → cất `.dnq` và khóa **tách chỗ** → bật **Windows Controlled Folder Access** → sao lưu **3-2-1**.

### Bật Controlled Folder Access (Windows)

Tính năng của Windows giúp giảm rủi ro app lạ **ghi đè / xóa** file trong thư mục được bảo vệ (không thay thế mã hóa hay backup).

1. Mở **Windows Security** → **Virus & threat protection** → **Ransomware protection**.
2. Bật **Controlled folder access**.
3. **Protected folders** → thêm thư mục đang chứa file `.dnq` (nếu chưa nằm trong Documents / Desktop…).
4. Nếu lần mã hóa sau DNQ bị chặn: **Allow an app through Controlled folder access** → chọn `DNQ_HyperCipher.exe`.

Làm một lần là đủ; không cần bật lại sau mỗi lần mã hóa.

---

## 📥 CÀI ĐẶT & CHẠY

**Exe phát hành:** [DNQ_HyperCipher.exe](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t)

Bản phát hành chạy trực tiếp trên Windows 10 / 11 64-bit, không cần cài Python hoặc tài khoản. Dữ liệu mã hóa không cần Internet.

**Xác minh file phát hành:**

```powershell
Get-FileHash .\DNQ_HyperCipher.exe -Algorithm SHA256
```

| Mục | Giá trị |
|---|---|
| Phiên bản | **12.5** |
| Ngày phát hành | **23/12/2026** |
| Kích thước | **36.326.111 bytes** |
| SHA-256 | `1ccf598e4df365df20801a0b897dead8b77f0b4b1f3c1fafd2a06763f7e22c34` |

---

## 🗂️ CẤU TRÚC

```
DNAHyperCipher/
├── DNQ_App.py
├── dnq_auto.py
├── build.bat
├── README.md / README.en.md
└── core/
    ├── dnq_turbo.py          ← engine Turbo v22
    ├── dna_tri_cell.py
    ├── dna_hyper_cipher_qi.py
    ├── helix_stream.py
    ├── bach_cau.py
    └── …
```

Tùy chỉnh nén / parity: file settings của app (`~/.dnq92`), khóa `level` (`fast` | `balanced` | `max`) và `parity` (`8` | `16` | `32` | `64` | `0`).

---

## 🔐 GHI CHÚ BẢO MẬT

- Độ mạnh mật mã dựa trên **Argon2id + ChaCha20-Poly1305 + AES-256-GCM + HMAC**.
- Lớp ADN / HelixStream (khi bật) là lớp ngoài có khóa; không thay thế AEAD chuẩn.
- Tri-Cell và parity phục vụ **toàn vẹn và phục hồi hỏng nhẹ**, không làm mật khẩu khó đoán hơn.
- Mất đồng thời mật khẩu, keyfile và `DNQR-…` → không khôi phục được nội dung.
- Nên giữ keyfile và khóa phục hồi **tách** khỏi file `.dnq`.

---

## 🔧 LIÊN HỆ

- **Tác giả:** Thái Thông  
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)

**Vietcombank** `9898661918` — **NGUYỄN NGỌC THÁI THÔNG**

---

**Cảm ơn bạn đã sử dụng DNA Hyper Cipher!** 🧬  
Dữ liệu của bạn, trên máy của bạn, dưới sự kiểm soát của bạn.
