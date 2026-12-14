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

**[⬇️ Tải bản .exe](../../releases)** · **[✨ Tính năng](#-tính-năng-cốt-lõi)** · **[🧱 Kiến trúc](#-kiến-trúc-nhiều-lớp)** · **[⏱️ Tự động mã hóa + Gmail](#-tự-động-mã-hóa-theo-lịch--gửi-khóa-qua-gmail)** · **[🔐 Bảo mật thật](#-ghi-chú-bảo-mật-trung-thực)**

<br>

<img src="images/screenshot-main.png" width="760" alt="Giao diện chính DNA Hyper Cipher">

</div>

---

> Không chỉ "đặt mật khẩu cho file". DNA Hyper Cipher kết hợp **mã hóa chuẩn công nghiệp** (Argon2id + hai lớp AEAD độc lập) với **hệ miễn dịch riêng**: mỗi khối dữ liệu có thẻ xác thực liên kết chuỗi, có dữ liệu chẵn lẻ để **tự sửa file hỏng**, có khe khóa mồi để đánh lừa kẻ tấn công, và có "bạch cầu" tuần tra để **cách ly file bị đụng vào**.

---

## ✨ TÍNH NĂNG CỐT LÕI

- **Mã hóa file hoặc cả thư mục** — thư mục được gói lại, mã hóa thành **một file `.dnq` duy nhất**. Xử lý theo dòng (streaming), RAM giới hạn nên file lớn vẫn chạy ổn.
- **Mật khẩu + Keyfile + Khóa phục hồi** — ba cách mở khóa độc lập:
  - 🔑 *Mật khẩu* (tối thiểu 12 ký tự, có nút tạo mật khẩu ngẫu nhiên ~117 bit và ước lượng độ mạnh).
  - 📄 *Keyfile 64 byte* tự tạo — tách rời hoàn toàn khỏi file `.dnq`.
  - 🆘 *Khóa phục hồi `DNQR-…`* — hiện **một lần duy nhất** khi mã hóa, mở được file khi quên mật khẩu hoặc mất keyfile.
- **4 chế độ mã hóa** để chọn theo nhu cầu (xem [bảng bên dưới](#-4-chế-độ-mã-hóa)).
- **Tự phát hiện + tự sửa + cách ly** — file bị hỏng/bị sửa sẽ được phát hiện đúng khối bị lỗi; nếu nằm trong khả năng sửa thì **tự khôi phục**, nếu nghi can thiệp thì **cách ly (Quarantine)**.
- **Bạch cầu tuần tra** — theo dõi các file đã mã hóa, đối chiếu mã băm + dấu niêm phong (`.seal`), phát hiện thay đổi và đánh dấu cách ly chủ động.
- **Tự động mã hóa theo lịch + gửi khóa qua Gmail** — chọn thư mục, chọn chu kỳ, phần còn lại app tự làm, kể cả khi bạn không mở app ([xem chi tiết](#-tự-động-mã-hóa-theo-lịch--gửi-khóa-qua-gmail)).
- **Giấu tên gốc** — tùy chọn đổi tên file mã hóa thành `DNQ_<ngẫu-nhiên>.dnq`.
- **Song ngữ Việt / English**, chỉnh cỡ chữ `A–` / `A+`, giao diện tối với chuỗi xoắn DNA chuyển động.
- **Khởi động nhanh** — cửa sổ hiện ngay, lõi mật mã nạp nền phía sau.
- **Tương thích ngược** — mở được các file mã hóa từ phiên bản cũ (DNQT v14 → v20, DNQQ v10 → v12).

---

## 🧱 KIẾN TRÚC NHIỀU LỚP

```
Bảo mật thật = Argon2id × (ChaCha20-Poly1305 ⊕ AES-256-GCM-SIV) × HMAC
Bảo vệ toàn vẹn = Tri-Cell (phát hiện + tự sửa + cách ly) × Bạch cầu tuần tra
Lớp "bản sắc" = ADN / Codon / Intron / HelixStream (xáo trộn có khóa, chồng thêm bên ngoài)
```

```mermaid
flowchart TD
    A["📁 File / Thư mục"] --> B["📦 Gói + metadata (DNQA)"]
    B --> C["🧬 Lớp ADN: base biểu sinh → codon → intron → ma trận hoán vị"]
    C --> D["🔒 ChaCha20-Poly1305 (từng frame)"]
    D --> E["🔒 AES-256-GCM-SIV (lớp AEAD ngoài, khóa độc lập)"]
    E --> F["🌀 Vỏ HelixStream (ARX tự thiết kế)"]
    F --> G["🛡️ Tri-Cell v21: Identity · Integrity · Guardian + Dual-Parity"]
    G --> H["💾 file .dnq + .seal"]
    H -.-> I["⚪ Bạch cầu tuần tra"]
    I -.->|"hash/seal lệch"| J["🚫 Quarantine"]
```

### Chi tiết từng lớp

| # | Lớp | Làm gì | Loại |
|---|---|---|---|
| 1 | **Argon2id** | Biến *mật khẩu + keyfile* thành khóa; cố tình tốn RAM/CPU để chống dò mật khẩu bằng GPU. Thường: 3 vòng / 128 MiB · Full: 4 vòng / 256 MiB | 🔐 Mật mã chuẩn |
| 2 | **HKDF-SHA512** | Tách một khóa gốc thành nhiều khóa con độc lập cho từng lớp / từng frame | 🔐 Mật mã chuẩn |
| 3 | **ChaCha20-Poly1305** | Mã hóa + xác thực từng frame dữ liệu | 🔐 Mật mã chuẩn |
| 4 | **AES-256-GCM-SIV** | Lớp AEAD thứ hai, **khóa độc lập** — nếu một lớp có lỗ hổng, lớp kia vẫn giữ được | 🔐 Mật mã chuẩn |
| 5 | **HMAC-SHA512** | Dấu xác thực toàn bộ tiêu đề + manifest | 🔐 Mật mã chuẩn |
| 6 | **Lớp ADN** | 16 trạng thái biểu sinh (A T C G · a t c g · M H E R · X Y Z W) → bộ ba **4096 codon**, gấp "protein", chèn **intron**, hoán vị ma trận theo khóa | 🧬 Lớp bản sắc (có khóa, đảo ngược được) |
| 7 | **HelixStream** | Mật mã dòng ARX (cộng–xoay–xor) riêng, 20 vòng, có bước "ghép sợi bù" như hai sợi ADN | 🧬 Lớp bổ sung, tự thiết kế |
| 8 | **Tri-Cell v21** | Ba "tế bào": **Identity** (File ID) · **Integrity** (chuỗi liên kết từng khối) · **Guardian** (thẻ cuối). Dữ liệu chẵn lẻ kép P/Q → **sửa được đến 2 khối hỏng mỗi nhóm** | 🛡️ Toàn vẹn & tự sửa |
| 9 | **Phantom Genome** | 2 khe khóa thật + 4 khe **mồi** trộn lẫn ngẫu nhiên, cộng một *canary* — kẻ phá header không biết khe nào thật | 🛡️ Đánh lừa |
| 10 | **Immune Quarantine** | Nghi can thiệp → ghi dấu cách ly cứng. Chỉ khóa phục hồi mới mở được, và phải **xác nhận** trước khi mở | 🛡️ Cách ly |
| 11 | **Bạch cầu v3** | Tuần tra nền: đối chiếu SHA-256 + seal có khóa, phát hiện file bị đổi / biến mất, tự đánh quarantine | ⚪ Giám sát |

> 💡 **Nói cho dễ hiểu:** lớp 1-5 là "két sắt thật" (chuẩn quốc tế). Lớp 6-7 là "ổ khóa phụ" mang bản sắc riêng của dự án. Lớp 8-11 là "hệ thống báo động, tự vá và nhốt kẻ lạ" — thứ mà phần mềm mã hóa thông thường không có.

---

## 🎯 4 CHẾ ĐỘ MÃ HÓA

Cả 4 chế độ đều đi qua **đầy đủ mọi lớp** (ADN, 2 AEAD, HelixStream, Tri-Cell). Điểm khác nhau thật sự chỉ là **kích thước frame** và (riêng chế độ Đầy đủ) **chi phí Argon2id**.

| Chế độ | Frame | Argon2id | Khi nào nên dùng |
|---|---|---|---|
| ⚖️ **Quantum Immune – Cân bằng** *(mặc định)* | 16 KiB | 3 vòng · 128 MiB | Dùng hằng ngày, cân bằng giữa tốc độ và khả năng tự sửa |
| 🧠 **Tự động – Thích ứng** | 4 KiB nếu file < 8 MB, ngược lại 64 KiB | 3 vòng · 128 MiB | Không muốn nghĩ — app tự chọn theo dung lượng |
| ⚡ **Nhanh – Tốc độ cao** | 64 KiB | 3 vòng · 128 MiB | File lớn (video, ảnh, backup), cần thông lượng cao |
| 🏰 **Đầy đủ – KDF mạnh hơn** | 4 KiB | **4 vòng · 256 MiB** | Dữ liệu nhạy cảm nhất. Tốn CPU/RAM lúc tạo khóa, nhưng mật khẩu bị dò khó gấp đôi |

> **Lưu ý trung thực:** chế độ "Nhanh" **không** cắt bớt lớp bảo mật nào — nó chỉ dùng frame lớn hơn. Frame nhỏ thì phát hiện/sửa lỗi cục bộ mịn hơn nhưng chậm hơn một chút.

---

## ⏰ TỰ ĐỘNG MÃ HÓA THEO LỊCH + GỬI KHÓA QUA GMAIL

<div align="center">
<img src="images/screenshot-auto.png" width="560" alt="Cửa sổ tự động mã hóa theo lịch">
</div>

Chọn thư mục một lần — từ đó app **tự mã hóa theo chu kỳ**, kể cả khi bạn không mở app.

### Cách dùng

1. **Thư mục cần mã hóa** → bấm *Chọn…*
2. **Lưu bản mã vào** → thư mục chứa các bản `.dnq`
3. **Lặp lại mỗi** → ngày / tuần / tháng / năm, hoặc gõ số ngày tùy ý (ví dụ `10`)
4. **Lần đầu chạy** → nhập giờ, hoặc bấm nhanh *Hôm nay 20:00 · Ngày mai 08:00 · Tuần sau*
5. **Khóa để ở đâu** → chọn một trong ba:

   | Lựa chọn | Ý nghĩa |
   |---|---|
   | 📨 **Gửi email** | Gói khóa được gửi vào Gmail của bạn, **không giữ lại trên máy** |
   | 💻 **Lưu trên máy** *(mặc định)* | Gói khóa nằm cạnh bản mã, không cần Gmail |
   | 📨💻 **Cả Gmail và máy** | Giữ cả hai nơi — an toàn nhất khi lỡ mất một bên |

6. **Bản mã cũ** → *Chỉ giữ bản mới nhất / Giữ 2 / Giữ 3 / Giữ tất cả* — tự dọn để ổ đĩa không đầy.

Bấm **Tạo lịch mới** là xong. Có thêm các nút *Lưu thay đổi · Xóa lịch · Mã hóa ngay · Gửi thử*.

### Gói khóa trong email chứa gì?

Một file zip gồm **mật khẩu + keyfile + 1 mã phục hồi `DNQR-…`** và một tệp hướng dẫn mở (`HUONG_DAN.txt` / `HOW_TO_OPEN.txt`). Dữ liệu mã hóa **không** được gửi qua email — nó nằm trên máy bạn. Kẻ xấu muốn mở được phải có *cả hai*: bản mã trên máy **và** gói khóa trong Gmail.

### Điểm mạnh của chế độ tự động

- 🔁 **Tiếp tục khi tắt máy giữa chừng** — dữ liệu chia thành các phần ~50 MB; mất điện chỉ làm lại phần đang dở. Bảng lịch hiện *"Đang làm tiếp x/y phần"*.
- 🪟 **Chạy cùng Windows** — dùng Task Scheduler (tối đa ~10 phút/lần kiểm tra). Đăng nhập xong là tự làm tiếp, **không cần mở app**.
- ✅ **Tự kiểm tra trước khi giao** — mã hóa xong, app thử mở lại file bằng *mật khẩu + keyfile* **và** bằng *khóa phục hồi*; chỉ khi cả hai đều đúng mới coi là thành công.
- 🗜️ **Nén thông minh** — ảnh, video, zip… (đã nén sẵn) nén mức nhẹ cho nhanh; dữ liệu khác nén mức cân bằng.
- 🔒 **Bí mật được bảo vệ** — mật khẩu ứng dụng Gmail được lưu bằng **DPAPI của Windows**; app không bao giờ ghi mật khẩu/khóa vào nhật ký.
- 🪫 **Nhường tài nguyên** — hạ độ ưu tiên khi chạy nền để không làm chậm máy.

> **Mật khẩu ứng dụng Gmail (16 ký tự):** không dùng mật khẩu Gmail thường. Bật xác minh 2 bước → tạo *App password* trong tài khoản Google → dán vào ô. Trong app có mục *"Hiện hướng dẫn lấy mật khẩu ứng dụng"* chỉ từng bước.

---

## 🛡️ HỆ MIỄN DỊCH: TRI-CELL & BẠCH CẦU

```
File .dnq  =  [Header + khe khóa thật/mồi + canary + Identity]
              [Khối 1 + thẻ Bond] [Khối 2 + thẻ Bond] ... [Khối n + thẻ Bond]
              [Thẻ Guardian cuối] [Dải chẵn lẻ P/Q]
```

| Tình huống | Điều gì xảy ra |
|---|---|
| Sai mật khẩu / sai keyfile | Báo lỗi bình thường. **Không** cách ly (đoán sai không phải bằng chứng xâm nhập) |
| Vài khối bị hỏng (ổ cứng lỗi, bit rot) | Phát hiện đúng khối → **tự sửa** từ dữ liệu chẵn lẻ (tối đa 2 khối/nhóm) → ghi cảnh báo, khuyên mã hóa lại |
| Header bị sửa, canary lệch, Bond lệch quá khả năng sửa | **Quarantine** mức 2–3, không giải mã |
| File đang quarantine | Chỉ mở được bằng khóa phục hồi `DNQR`, và phải **xác nhận** vì dữ liệu có thể không toàn vẹn |
| Bạch cầu thấy hash/seal lệch | Tự đánh dấu quarantine, lần mở sau bị chặn |

---

## 📥 CÀI ĐẶT & CHẠY

### Cách 1 — Dùng file `.exe` (dễ nhất)
1. Vào mục **[Releases](../../releases)** → tải `DNQ_HyperCipher.exe`
2. Bấm đúp để chạy. Không cần cài Python.

> Một số phần mềm diệt virus có thể báo nhầm file `.exe` đóng gói bằng PyInstaller. Mã nguồn mở hoàn toàn — bạn có thể tự đọc và tự build (Cách 3).

### Cách 2 — Chạy từ mã nguồn
```bash
pip install -r requirements.txt
python DNQ_App.py
```

### Cách 3 — Tự build `.exe`
Đặt `build.bat` cạnh `DNQ_App.py` rồi bấm đúp. Script sẽ cài thư viện, **kiểm tra mã hóa/giải mã thật**, đóng gói và tự chạy thử file exe (`--selftest`).

### Yêu cầu
```text
cryptography >= 42
argon2-cffi  >= 23
numpy        >= 1.24   # tùy chọn: HelixStream nhanh hơn rất nhiều
```

---

## 🗂️ CẤU TRÚC DỰ ÁN

```
DNAHyperCipher/
├── DNQ_App.py            # Giao diện chính (tkinter)
├── dnq_auto.py           # Tự động mã hóa theo lịch + Gmail
├── build.bat             # Đóng gói .exe
└── core/
    ├── dna_hyper_cipher_qi.py   # Engine: ADN + Argon2id + 2 lớp AEAD
    ├── dna_tri_cell.py          # Tri-Cell v21 (Dual-Parity, Quarantine)
    ├── helix_stream.py          # Vỏ HelixStream (ARX)
    ├── bach_cau.py              # Bạch cầu tuần tra v3
    ├── tri_cell_v14.py / tri_cell_legacy.py        # Mở file đời cũ
    ├── dna_hyper_cipher_qi_v10/v11/v12.py          # Mở file đời cũ
    └── dnq_theme.py / dnq_support.py               # Giao diện & phụ trợ
```

---

## 🔐 GHI CHÚ BẢO MẬT TRUNG THỰC

Dự án này **không** nói quá về những gì nó làm. Đọc kỹ trước khi dùng cho dữ liệu quan trọng:

- ✅ **Độ bảo mật mật mã thật** nằm ở *Argon2id + ChaCha20-Poly1305 + AES-256-GCM-SIV + HMAC* — đều là thuật toán chuẩn, đã được cộng đồng phân tích nhiều năm.
- 🧬 Các lớp **ADN / HelixStream** là phần **tự thiết kế**, chưa qua thẩm định của cộng đồng mật mã. Chúng chỉ là lớp *bổ sung chồng thêm bên ngoài*: nếu chúng yếu, độ an toàn tổng thể vẫn do hai lớp AEAD chuẩn đảm nhiệm; chúng **không thể làm giảm** độ an toàn đó. Tên gọi "Quantum Immune", "Wormhole"… là tên kiến trúc, **không phải** tuyên bố đã chứng minh kháng máy tính lượng tử.
- 🛡️ Tri-Cell **không làm mật khẩu khó đoán hơn** — nó giúp *phát hiện, sửa và cách ly*. Chi phí dò mật khẩu chỉ phụ thuộc vào mật khẩu + Argon2id + keyfile.
- 🔑 **Mất mật khẩu + keyfile + khóa phục hồi = mất dữ liệu vĩnh viễn.** Không có cửa hậu. Hãy cất khóa phục hồi **offline**, tách khỏi file `.dnq`, và **đừng để keyfile cạnh file mã hóa**.

**Hạn chế đã biết:**
- Tên file gốc nằm trong metadata của gói (kể cả khi đã đổi tên ngẫu nhiên bên ngoài).
- Có file tạm trong lúc xử lý.
- Python không thể xóa chắc chắn mật khẩu khỏi RAM.
- Bạch cầu chỉ tuần tra khi app đang mở.
- Khóa phục hồi mở được file — hãy giữ nó như chìa khóa két.

---

## 🔧 LIÊN HỆ & HỖ TRỢ

- **Tác giả:** Thái Thông
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)

### 💰 Ủng hộ dự án

**Tài khoản Vietcombank**
`9898661918` — **NGUYỄN NGỌC THÁI THÔNG**

---

<div align="center">

**Cảm ơn bạn đã sử dụng DNA Hyper Cipher!** 🧬
Dữ liệu của bạn, trên máy của bạn, dưới sự kiểm soát của bạn.

</div>
