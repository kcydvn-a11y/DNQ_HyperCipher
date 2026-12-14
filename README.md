<div align="center">

<img src="images/logo.png" width="140" alt="DNQ HyperCipher logo">

# 🧬 DNA HYPER CIPHER

**🌐 [English version](README.en.md)**

**Mã hóa file & thư mục ngay trên máy bạn — không cần Internet, không có máy chủ, không có tài khoản.**

![Version](https://img.shields.io/badge/Version-10.1%2B-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Offline](https://img.shields.io/badge/100%25-Offline-orange?style=for-the-badge)

**[⬇️ Tải bản .exe](../../releases)** · **[🛡️ Chống ransomware](#-chống-ransomware--nói-thẳng-cho-dễ-hiểu)** · **[✨ Tính năng](#-tính-năng-cốt-lõi)** · **[🔐 Bảo mật trung thực](#-ghi-chú-bảo-mật-trung-thực)**

<br>

<img src="images/screenshot-main.png" width="760" alt="Giao diện chính DNA Hyper Cipher">

</div>

---

## 🛡️ CHỐNG RANSOMWARE — NÓI THẲNG CHO DỄ HIỂU

### Virus tống tiền thường làm gì?

Hầu hết ransomware **không** “bẻ khóa” phần mềm mã hóa của bạn. Chúng làm 3 bước đơn giản:

1. **Copy** (sao chép) file của bạn  
2. **Mã hóa bản copy** bằng khóa *của chúng*  
3. **Xóa hoặc ghi đè file gốc** → bạn chỉ còn bản bị chúng khóa, rồi đòi tiền  

### File `.dnq` của DNA Hyper Cipher khác ở chỗ nào?

| Câu hỏi | Trả lời ngắn |
|--------|----------------|
| Ransomware **đọc trộm** nội dung trong `.dnq` được không? | **Không** (nếu không có mật khẩu + keyfile / recovery). File đã là bản mã chuẩn (Argon2id + 2 lớp AEAD). |
| Ransomware **mã hóa chồng** thêm lên `.dnq` thì sao? | Thường chỉ **phá hỏng gói** — vẫn **không** mở được nội dung gốc. Nguy hiểm thật là **xóa / ghi đè** file `.dnq`. |
| App **chặn 100%** xóa/copy trên máy không? | **Không dám nói 100%.** Không có driver kernel thì process **cùng tài khoản Windows** vẫn có thể mạnh hơn ACL. Đây là **cản trở mạnh + cảnh báo sớm**, không phải “miễn nhiễm tuyệt đối”. |

### App làm gì để **cản** ransomware? (bản 10.1+ / Bạch cầu v4)

1. **Khóa file `.dnq` sau khi mã hóa**  
   - Đặt **chỉ đọc (readonly)**  
   - Trên Windows: **ACL từ chối xóa / ghi** cho nhóm Users (best-effort)  
2. **Tuần tra Bạch cầu**  
   - So hash + dấu `.seal`  
   - File **bị sửa** hoặc **biến mất** → báo động + **cách ly (quarantine)**  
3. **PIN khóa file (tùy chọn, khuyến nghị)**  
   - 4–12 chữ số, lưu bằng DPAPI (Windows)  
   - Muốn **mở khóa tạm** để giải mã / xóa hợp lệ → nhập PIN trong app  
4. **Tri-Cell**  
   - Tự sửa hỏng nhẹ; nghi can thiệp nặng → **không giải mã** trừ recovery + xác nhận  

> **Để yên tâm hơn nữa (bắt buộc với dữ liệu quan trọng):**  
> - Bật **Windows Security → Controlled folder access** (chống ransomware của Microsoft)  
> - **Sao lưu 3-2-1** (máy + USB/ổ rời + bản offline / cloud có lịch sử phiên bản)  
> - **Không để keyfile cạnh** file `.dnq`  
> - Cất mã **DNQR-…** offline, tách khỏi máy chính  

**Tóm một câu:** App **không thay** backup + Controlled Folder Access; app **làm ransomware khó “ăn” file offline của bạn hơn** (khó đọc, khó xóa lén im lặng, có tuần tra và cách ly).

---

## 🆕 NÂNG CẤP 10.1+ — NÓI ĐƠN GIẢN

| Trước | Sau (nâng cấp) |
|-------|----------------|
| Bạch cầu chỉ **báo** khi file đổi | **Khóa** file + **báo + cách ly** khi đổi / mất |
| Lịch auto: ngày / tuần / tháng / năm | Thêm **mỗi 6 giờ / 12 giờ** (hoặc gõ `8 giờ`, `10 ngày`…) |
| Recovery / auto / tay nhiều kiểu mã | **Một mã recovery DNQR-** thống nhất |
| README ít nói ransomware | **Mục chống ransomware đặt đầu** + nói rõ giới hạn |

File cần ghép vào repo / bản build:

- `core/bach_cau.py` → **Bạch cầu v4** (khóa + PIN + tuần tra)  
- `dnq_auto.py` → lịch có **giờ**  
- (tuỳ chọn) `dnq_lock_hooks.py` → gợi ý gắn PIN vào GUI  

---

> Không chỉ “đặt mật khẩu cho file”. DNA Hyper Cipher kết hợp **mã hóa chuẩn công nghiệp** (Argon2id + hai lớp AEAD độc lập) với **hệ miễn dịch riêng**: mỗi khối có thẻ xác thực, parity để **tự sửa**, khe khóa mồi, và **bạch cầu** tuần tra / khóa file.

---

## ✨ TÍNH NĂNG CỐT LÕI

- **Mã hóa file hoặc cả thư mục** → **một file `.dnq`**, streaming, RAM giới hạn.  
- **Mật khẩu + Keyfile + Khóa phục hồi `DNQR-…`** (hiện một lần khi mã hóa).  
- **4 chế độ** (Cân bằng / Tự động / Nhanh / Đầy đủ) — cùng đủ lớp bảo mật; khác frame và (Full) chi phí Argon2id.  
- **Tri-Cell v21**: phát hiện · tự sửa đến 2 khối/nhóm · cách ly.  
- **Bạch cầu v4**: tuần tra + **khóa chống xóa/ghi (best-effort)** + PIN tùy chọn.  
- **Lịch auto + Gmail**: chu kỳ **giờ / ngày / tuần / tháng / năm**, resume khi tắt máy, Task Scheduler Windows.  
- **Giấu tên** `DNQ_<random>.dnq`, UI Việt/Anh, khởi động nhanh, tương thích file cũ.

---

## 🧱 KIẾN TRÚC (tóm tắt)

```
Bảo mật thật   = Argon2id + ChaCha20-Poly1305 + AES-256-GCM-SIV + HMAC
Toàn vẹn       = Tri-Cell v21 + Bạch cầu v4 (tuần tra + khóa file)
Bản sắc        = ADN / HelixStream (lớp có khóa, chồng ngoài)
```

Chi tiết từng lớp, bảng chế độ mã hóa, Gmail app password: xem các mục bên dưới trong bản đầy đủ hoặc file `SECURITY_NOTES.txt`.

---

## ⏰ LỊCH TỰ ĐỘNG (cập nhật)

Trong cửa sổ **Tự động**:

1. Chọn thư mục cần mã hóa  
2. Chọn nơi lưu bản `.dnq`  
3. **Lặp lại mỗi:** `6 giờ` · `12 giờ` · `1 ngày` · `3 ngày` · `tuần` · `tháng` · `năm`  
   (hoặc gõ: `8 giờ`, `10 ngày`…)  
4. Lần đầu chạy + nơi giữ khóa (máy / Gmail / cả hai)  
5. **Tạo lịch mới** — Windows tự chạy tiếp sau đăng nhập (~10 phút/lần kiểm tra)

<img src="images/screenshot-auto.png" width="560" alt="Cửa sổ tự động mã hóa theo lịch">

---

## 🛡️ HỆ MIỄN DỊCH (nhanh)

| Tình huống | Ứng xử |
|------------|--------|
| Sai mật khẩu | Lỗi thường, **không** cách ly |
| Hỏng nhẹ vài khối | **Tự sửa**, cảnh báo |
| Sửa header / can thiệp nặng | **Quarantine** |
| File đang cách ly | Chỉ recovery + **xác nhận** |
| Bạch cầu thấy đổi / mất file | Báo + đánh quarantine |

---

## 📥 CÀI ĐẶT & CHẠY

**Exe:** [Releases](../../releases) → `DNQ_HyperCipher.exe`  

**Mã nguồn:**
```bash
pip install -r requirements.txt
python DNQ_App.py
```

**Build:** đặt `build.bat` cạnh `DNQ_App.py` → bấm đúp (có precheck + selftest).

```text
cryptography >= 42
argon2-cffi  >= 23
numpy        >= 1.24   # tùy chọn, nhanh hơn
```

---

## 🗂️ CẤU TRÚC

```
DNAHyperCipher/
├── DNQ_App.py
├── dnq_auto.py              # lịch (có chu kỳ theo giờ)
├── build.bat
└── core/
    ├── dna_hyper_cipher_qi.py
    ├── dna_tri_cell.py
    ├── helix_stream.py
    ├── bach_cau.py          # Bạch cầu v4 (khóa + PIN + tuần tra)
    └── ...
```

---

## 🔐 GHI CHÚ BẢO MẬT TRUNG THỰC

- Độ mạnh **đoán mật khẩu** = mật khẩu + Argon2id + keyfile (không phải tên “Quantum”).  
- ADN / HelixStream = lớp **bổ sung**; an toàn cốt lõi vẫn ở AEAD chuẩn.  
- **Mất mật khẩu + keyfile + DNQR = mất dữ liệu.** Không cửa hậu.  
- Khóa file / PIN = **cản ransomware xóa lén**, **không** thay Controlled Folder Access + backup.  
- Hạn chế: metadata tên gốc; file tạm; RAM Python; Bạch cầu chỉ khi app/task chạy.

Xem thêm: `SECURITY_NOTES.txt`.

---

## 🔧 LIÊN HỆ

- **Tác giả:** Thái Thông  
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)

### 💰 Ủng hộ

**Vietcombank** `9898661918` — **NGUYỄN NGỌC THÁI THÔNG**

---

<div align="center">

**Cảm ơn bạn đã dùng DNA Hyper Cipher!** 🧬  
Dữ liệu của bạn · trên máy bạn · do bạn kiểm soát.

</div>
