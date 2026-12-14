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
