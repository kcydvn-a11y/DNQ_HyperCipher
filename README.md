<div align="center">

<img src="images/logo.png" width="140" alt="DNQ HyperCipher logo">

# 🧬 DNA HYPER CIPHER

**🌐 [English version](README.en.md)**

**Mã hóa file & thư mục ngay trên máy bạn — không cần Internet, không có máy chủ, không có tài khoản.**
Kiến trúc nhiều lớp lấy cảm hứng từ ADN · lõi mật mã chuẩn · tự phát hiện, tự sửa & tự cách ly khi file bị can thiệp.

![Version](https://img.shields.io/badge/Version-10.1-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![KDF](https://img.shields.io/badge/KDF-Argon2id-green?style=for-the-badge)
![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM--SIV-purple?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-Offline-orange?style=for-the-badge)

**[⬇️ Tải bản cài đặt (.exe)](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t)** · **[🛡️ Ransomware?](#-ransomware--virus-mã-hóa-tống-tiền--đọc-trước)** · **[✨ Tính năng](#-tính-năng-cốt-lõi)** · **[⏱️ Tự động mã hóa](#-tự-động-mã-hóa-theo-lịch--gửi-khóa-qua-gmail)** · **[🔐 Bảo mật thật](#-ghi-chú-bảo-mật-trung-thực)**

<br>

<img src="images/screenshot-main.png" width="760" alt="Giao diện chính DNA Hyper Cipher">

</div>

---

## 🛡️ RANSOMWARE / VIRUS MÃ HÓA TỐNG TIỀN — ĐỌC TRƯỚC

> Câu hỏi hay gặp: *“Máy dính ransomware thì file offline đã mã hóa bằng DNQ có bị đọc / xóa / nhiễm không?”*

### Ransomware thường làm gì?

Hầu hết **không** bẻ khóa phần mềm mã hóa của bạn. Chúng thường:

1. **Copy** file gốc  
2. **Mã hóa bản của chúng** bằng khóa *của chúng*  
3. **Xóa hoặc ghi đè** bản gốc → bạn không mở được nếu không trả tiền  

Chúng chạy **cùng quyền Windows của bạn** (hoặc cao hơn nếu bạn cấp quyền admin). Mọi app user-mode (kể cả DNQ) **không chặn tuyệt đối** việc xóa/ghi đè file trên ổ của chính bạn nếu malware có cùng quyền.

### DNA Hyper Cipher giúp gì — và không làm được gì?

| Tình huống | Với file `.dnq` của DNQ |
|---|---|
| Ransomware **cố đọc / “giải mã”** nội dung | **Không đọc được nội dung gốc.** Đã là ciphertext (Argon2id + hai lớp AEAD chuẩn). Không có mật khẩu / keyfile / `DNQR-…` thì chỉ là nhiễu. |
| Ransomware **mã hóa chồng** lên `.dnq` | Thường **phá hỏng gói** (Tri-Cell / Bạch cầu thấy hash–seal lệch → cách ly). **Nội dung gốc không lộ.** Cần bản `.dnq` còn nguyên + khóa của bạn để khôi phục. |
| Ransomware **xóa hoặc ghi đè** `.dnq` | **App không chặn 100%** nếu malware cùng (hoặc cao hơn) quyền với bạn. Giới hạn của mọi công cụ user-mode. |
| Bạn còn **bản sao offline** (USB, ổ khác, cloud có lịch sử) | **Khôi phục được** dù máy bị tống tiền. Đây là lớp quan trọng nhất. |

**Tóm tắt trung thực (để yên tâm đúng mức):**

- ✅ DNQ **không** tuyên bố “miễn nhiễm ransomware xóa file”.  
- ✅ DNQ làm dữ liệu **đã mã hóa trở nên vô dụng với kẻ tống tiền** — không có khóa của bạn thì không đọc được nội dung.  
- ✅ **Tri-Cell + Bạch cầu** phát hiện `.dnq` bị sửa / mất dấu niêm phong và **cách ly**, không giải mã âm thầm dữ liệu đáng ngờ.  
- ✅ **Cách đúng:** mã hóa bằng DNQ **trước** → cất `.dnq` + khóa **tách chỗ** → bật **Windows Controlled Folder Access** → sao lưu **3-2-1**.

> Không dùng “mã PIN trong app” để giả vờ chặn xóa: ransomware xóa được mọi thứ Explorer xóa được. Phòng thủ thật = **mã hóa chuẩn + backup + Controlled Folder Access**.

---

> Không chỉ “đặt mật khẩu cho file”. DNA Hyper Cipher kết hợp **mã hóa chuẩn công nghiệp** (Argon2id + hai lớp AEAD độc lập) với **hệ miễn dịch**: thẻ từng khối, tự sửa hỏng nhẹ, khe khóa mồi, Bạch cầu tuần tra và cách ly khi bị đụng.

---

## ✨ TÍNH NĂNG CỐT LÕI

- **Mã hóa file hoặc cả thư mục** → **một file `.dnq`**, streaming, RAM giới hạn.  
- **Mật khẩu + Keyfile + Khóa phục hồi `DNQR-…`** (hiện một lần khi mã hóa).  
- **4 chế độ** (cân bằng / tự động / nhanh / KDF mạnh hơn).  
- **Tự phát hiện + tự sửa + cách ly**; **Bạch cầu** theo dõi hash + `.seal`.  
- **Tự động mã hóa theo lịch + Gmail** — chọn **chu kỳ** và **giờ trong ngày** (vd `23:00`).  
- Giấu tên gốc, song ngữ Việt/English, khởi động nhanh, mở được file đời cũ.

---

## 🧱 KIẾN TRÚC NHIỀU LỚP

```
Bảo mật thật = Argon2id × (ChaCha20-Poly1305 ⊕ AES-256-GCM-SIV) × HMAC
Toàn vẹn     = Tri-Cell (phát hiện + tự sửa + cách ly) × Bạch cầu
Bản sắc      = ADN / Codon / Intron / HelixStream (có khóa, chồng ngoài)
```

```mermaid
flowchart TD
    A["📁 File / Thư mục"] --> B["📦 Gói + metadata (DNQA)"]
    B --> C["🧬 Lớp ADN"]
    C --> D["🔒 ChaCha20-Poly1305"]
    D --> E["🔒 AES-256-GCM-SIV"]
    E --> F["🌀 HelixStream"]
    F --> G["🛡️ Tri-Cell v21 Dual-Parity"]
    G --> H["💾 .dnq + .seal"]
    H -.-> I["⚪ Bạch cầu"]
    I -.->|"hash/seal lệch"| J["🚫 Quarantine"]
```

Lớp 1–5 = két sắt chuẩn quốc tế. 6–7 = lớp bản sắc (không làm yếu AEAD). 8–11 = báo động / tự vá / cách ly.

---

## 🎯 4 CHẾ ĐỘ MÃ HÓA

Cả 4 đều đi **đủ** mọi lớp. Khác nhau chủ yếu **frame** và (Đầy đủ) **Argon2id**.

| Chế độ | Frame | Argon2id | Dùng khi |
|---|---|---|---|
| ⚖️ **Quantum Immune – Cân bằng** *(mặc định)* | 16 KiB | 3 · 128 MiB | Hằng ngày |
| 🧠 **Tự động** | 4 KiB nếu &lt; 8 MB, không thì 64 KiB | 3 · 128 MiB | Để app chọn |
| ⚡ **Nhanh** | 64 KiB | 3 · 128 MiB | File lớn |
| 🏰 **Đầy đủ** | 4 KiB | **4 · 256 MiB** | Rất nhạy cảm |

“Nhanh” **không** cắt lớp bảo mật — chỉ frame lớn hơn.

---

## ⏰ TỰ ĐỘNG MÃ HÓA THEO LỊCH + GMAIL

<div align="center">
<img src="images/screenshot-auto.png" width="560" alt="Cửa sổ tự động mã hóa theo lịch">
</div>

### Cách đặt (đơn giản)

1. **Thư mục cần mã hóa**  
2. **Nơi lưu bản `.dnq`**  
3. **Lặp lại mỗi** — chọn hoặc gõ:  
   `6 giờ` · `12 giờ` · `1 ngày` · `3 ngày` · `tuần` · `tháng` · `năm`  
   (hoặc `8 giờ`, `10 ngày`…)  
4. **Giờ chạy** — chỉ **HH:MM** (vd **`23:00`**).  
   - Mốc = **hôm nay** đúng giờ đó; nếu giờ đã qua → **ngày mai**.  
   - Ví dụ: chu kỳ **tuần** + **23:00** ≈ mỗi tuần vào 23:00, bắt đầu từ lần hợp lệ đầu tiên.  
   - Vẫn nhận `YYYY-MM-DD HH:MM` nếu cần hẹn một ngày cụ thể.  
5. **Khóa để đâu** — Gmail / máy / cả hai  
6. **Bản mã cũ** — giữ 1 / 2 / 3 / tất cả  

Nút nhanh: **20:00 · 08:00 · 23:00** → **Tạo lịch mới**.

### Gói khóa

Zip: **mật khẩu + keyfile + 1 mã `DNQR-…`** + hướng dẫn. **Dữ liệu mã hóa không gửi email.**

### Điểm mạnh auto

- Tắt máy giữa chừng → làm tiếp phần ~50 MB  
- Task Scheduler Windows (~10 phút/lần), không cần mở app  
- Tự thử mở bằng mật khẩu+keyfile **và** recovery trước khi coi là xong  
- App password Gmail lưu **DPAPI**  

> Dùng **mật khẩu ứng dụng Gmail 16 ký tự**, không dùng mật khẩu Gmail thường.

---

## 🛡️ TRI-CELL & BẠCH CẦU

| Tình huống | Kết quả |
|---|---|
| Sai mật khẩu / keyfile | Lỗi thường, **không** cách ly |
| Vài khối hỏng | Tự sửa (≤ 2 khối/nhóm) + cảnh báo |
| Header / thẻ hỏng nặng | **Quarantine** |
| Đang quarantine | Chỉ `DNQR` + **xác nhận** |
| Hash/seal lệch hoặc file mất | Cảnh báo / quarantine |

---

## 📥 CÀI ĐẶT & CHẠY

**Exe:** [Releases](../../releases) → `DNQ_HyperCipher.exe`  

**Nguồn:**
```bash
pip install -r requirements.txt
python DNQ_App.py
```

**Build:** `build.bat` cạnh `DNQ_App.py`.

```text
cryptography >= 42
argon2-cffi  >= 23
numpy        >= 1.24   # tùy chọn
```

---

## 🗂️ CẤU TRÚC & FILE CẦN THAY

```
DNAHyperCipher/
├── DNQ_App.py
├── dnq_auto.py           ← lịch: chu kỳ giờ/ngày/tuần + giờ HH:MM  (thư mục GỐC)
├── build.bat
├── README.md / README.en.md
└── core/
    ├── dna_hyper_cipher_qi.py
    ├── dna_tri_cell.py
    ├── helix_stream.py
    ├── bach_cau.py
    └── …
```

| File (trong bản phát hành / artifacts) | Đặt vào đâu trên GitHub / máy build |
|---|---|
| `README.md` | Gốc repo (thay file cũ) |
| `README.en.md` | Gốc repo (thay file cũ) |
| `dnq_auto.py` | **Gốc** dự án, cùng cấp `DNQ_App.py` (không bỏ vào `core/`) |

Không cần PIN / khóa ACL đặc biệt cho tuyên bố chống ransomware — xem mục đầu trang.

---

## 🔐 GHI CHÚ BẢO MẬT TRUNG THỰC

- Độ mạnh thật: **Argon2id + ChaCha20-Poly1305 + AES-256-GCM-SIV + HMAC**.  
- ADN / HelixStream = lớp **tự thiết kế** chồng ngoài; **không** làm yếu AEAD. Tên “Quantum Immune” là tên kiến trúc, **không** phải chứng minh kháng lượng tử.  
- Tri-Cell **không** làm mật khẩu khó đoán hơn.  
- Mất mật khẩu **và** keyfile **và** `DNQR` = mất dữ liệu. Recovery offline; **đừng** để keyfile cạnh `.dnq`.  
- Ransomware: **mã hóa bảo vệ nội dung**; **backup + Controlled Folder Access** bảo vệ khỏi xóa.

**Hạn chế:** tên gốc trong metadata; file tạm; Python không xóa chắc mật khẩu trong RAM; Bạch cầu khi app/task chạy.

---

## 🔧 LIÊN HỆ & HỖ TRỢ

- **Tác giả:** Thái Thông  
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)

**Vietcombank** `9898661918` — **NGUYỄN NGỌC THÁI THÔNG**

---

<div align="center">

**Cảm ơn bạn đã sử dụng DNA Hyper Cipher!** 🧬  
Dữ liệu của bạn, trên máy của bạn, dưới sự kiểm soát của bạn.

</div>
