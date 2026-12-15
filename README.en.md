<div align="center">

<img src="images/logo.png" width="140" alt="DNQ HyperCipher logo">

# 🧬 DNA HYPER CIPHER

**🌐 [Phiên bản tiếng Việt](README.md)**

**Encrypt files and folders on your own machine — no Internet, no server, no account.**  
DNA-inspired multi-layer design · standard cryptographic core · detect, repair & quarantine · **Turbo streaming engine** for large folders.

![Version](https://img.shields.io/badge/Version-11.0-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![KDF](https://img.shields.io/badge/KDF-Argon2id-green?style=for-the-badge)
![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM-purple?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-Offline-orange?style=for-the-badge)

**[⬇️ Download the .exe](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t)** · **[✨ Features](#-core-features)** · **[⚡ Turbo](#-turbo-engine-v22)** · **[⏰ Schedule](#-scheduled-auto-encryption--gmail)** · **[🛡️ Ransomware](#-about-ransomware)** · **[🔐 Security](#-security-notes)**

<br>

<img src="images/screenshot-main.png" width="760" alt="DNA Hyper Cipher main window">

</div>

---

## ✨ CORE FEATURES

- **Encrypt a file or an entire folder** into one `.dnq`, streamed with bounded RAM.
- **Password + keyfile + recovery key `DNQR-…`** (shown once at encrypt time).
- **Turbo engine (DNQT v22)** — many times faster than the previous generation, near 1× size on already-compressed data.
- **Detect, self-repair light damage, quarantine** on serious tampering; **white-cell** watches hash and `.seal`.
- **Scheduled auto-encryption + Gmail** — pick a cycle and a time of day (e.g. `23:00`).
- Optional random outer filename, Vietnamese / English UI, fast startup, opens legacy packages (v14–v21).

---

## ⚡ TURBO ENGINE (v22)

The previous engine (v21) was too slow for very large folders because of pure-Python format layers and heavy parity. **Turbo keeps the real security stack** (Argon2id + ChaCha20-Poly1305 + AES-256-GCM) and rewrites the pipeline as a stream.

| | Previous (v21) | Turbo (v22) |
|---|---|---|
| Encrypt | ~1.5 MB/s | ~320 MB/s * |
| Decrypt | ~1.6 MB/s | ~480 MB/s * |
| Hard-to-compress data | ×3.76 size | ~×1.03 |

\* Measured on a single-CPU test machine with data in cache; real disks are slower. Multi-core: compression and encryption run in parallel.

**What Turbo adds**

- **End-to-end streaming:** folder tar → block compression → 1 MiB chunks → dual AEAD → write. No full-size temp files; no old 20 GiB / 100k-file limits.
- **Decrypt and extract folders as a stream** — the real output folder is renamed only after the final authentication check passes.
- **Selectable compression:** `fast` / `balanced` / `max` (app settings). Example 62 MB source tree: tar.gz 15.2 MB · Turbo balanced 15.9 MB · Turbo max 12.0 MB.
- **Parity repair:** default 1 chunk per 32 (+~3% size). Full mode uses denser parity. Header and trailer are mirrored at the end of the file.
- **Legacy v21 files still open normally.**

For ~1 TB trees, wall-clock speed is usually disk-bound (HDD ~100–150 MB/s, SSD much faster). The scheduler splits work into ~32 GiB parts so a shutdown only redoes the unfinished part.

---

## 🧱 ARCHITECTURE

```
Cryptographic strength = Argon2id × (ChaCha20-Poly1305 ⊕ AES-256-GCM) × HMAC
Integrity              = Tri-Cell (detect + repair + quarantine) × white-cell
Identity layer         = DNA / HelixStream (optional outer keyed layers)
```

```mermaid
flowchart TD
    A["📁 File / Folder"] --> B["📦 Pack + metadata"]
    B --> C["🗜️ Block compression"]
    C --> D["🔒 ChaCha20-Poly1305"]
    D --> E["🔒 AES-256-GCM"]
    E --> F["🛡️ Tri-Cell + parity"]
    F --> G["💾 .dnq + .seal"]
    G -.-> I["⚪ White-cell"]
    I -.->|"hash/seal mismatch"| J["🚫 Quarantine"]
```

---

## 🎯 ENCRYPTION PROFILES

All four profiles use the full standard crypto stack. They differ mainly in frame / parity and (Full) Argon2id cost.

| Profile | Notes | Use when |
|---|---|---|
| ⚖️ **Balanced** *(default)* | Turbo balanced, standard parity | Everyday |
| 🧠 **Auto** | App picks parameters from size | Let the app decide |
| ⚡ **Fast** | Throughput-oriented | Large files / folders |
| 🏰 **Full** | Stronger Argon2id + denser parity | Highly sensitive data |

---

## ⏰ SCHEDULED AUTO-ENCRYPTION + GMAIL

<div align="center">
<img src="images/screenshot-auto.png" width="560" alt="Schedule window">
</div>

1. Choose the **folder to encrypt** and **where to store** `.dnq` copies.
2. **Repeat every** — `6 hours` · `12 hours` · `1 day` · `3 days` · `week` · `month` · `year` (or type `8 hours`, `10 days`…).
3. **Run at** — time only `HH:MM` (e.g. `23:00`). Anchor = today at that time; if already past → tomorrow. Week + `23:00` ≈ weekly at 23:00.
4. **Where keys go** — Gmail / this PC / both. **Old copies** — keep 1 / 2 / 3 / all.

Quick buttons: **20:00 · 08:00 · 23:00**.

**Key package** (zip): password + keyfile + one `DNQR-…` + how-to. **Encrypted data is never emailed.**

**Scheduler improvements (11.0)**

- Windows task fires at the **exact** scheduled time (plus a 5-minute safety grid); an open app also checks about every 20 seconds.
- Table shows **folder names**; hover for full path, save location, status. **Time left** column + color by urgency (red ≤ 1 h, amber ≤ 24 h, cyan ≤ 7 days).
- Multi-part packages **append incrementally**; resume after power loss.
- Self-check with password+keyfile **and** recovery before treating a run as done.
- Gmail app password stored with **DPAPI** on Windows.

> Use a **16-character Gmail app password**, not your normal Gmail login password.

---

## 🛡️ TRI-CELL & WHITE BLOOD CELL

| Situation | Result |
|---|---|
| Wrong password / keyfile | Error only — **no** quarantine |
| Light damage (within parity) | Self-repair + warning |
| Serious tamper / truncated data | **Quarantine** |
| Already quarantined | `DNQR` only + **confirmation** |
| Hash or `.seal` mismatch / missing file | Alert or quarantine |

---

## 🛡️ ABOUT RANSOMWARE

Ransomware usually does **not** break your encryption software. It copies or overwrites files, then demands money for *its* keys.

With a DNA Hyper Cipher `.dnq` file:

- **Without password / keyfile / recovery key** → original content **cannot be read** (standard ciphertext).
- Light local corruption → Tri-Cell / Turbo parity may **repair**; severe damage → **quarantine**, no silent decrypt of suspicious data.
- File **deleted or fully overwritten** → same as any other data on disk: you need an **offline copy** (USB, external drive, cloud with version history).

**Recommended practice:** encrypt first → keep `.dnq` and keys **apart** → enable **Windows Controlled Folder Access** → use **3-2-1** backups.

### Enable Controlled Folder Access (Windows)

A Windows feature that reduces the risk of unknown apps **overwriting or deleting** files in protected folders (it does not replace encryption or backups).

1. Open **Windows Security** → **Virus & threat protection** → **Ransomware protection**.
2. Turn on **Controlled folder access**.
3. Under **Protected folders**, add the folder that holds your `.dnq` files (if it is not already under Documents / Desktop…).
4. If DNQ is blocked on a later encrypt: **Allow an app through Controlled folder access** → select `DNQ_HyperCipher.exe`.

You only need to do this once; it is not required after every encryption.

---

## 📥 INSTALL

**Exe:** [Releases](../../releases) → `DNQ_HyperCipher.exe`

**From source:**
```bash
pip install -r requirements.txt
python DNQ_App.py
```

**Build:** run `build.bat` next to `DNQ_App.py`.

```text
cryptography >= 42
argon2-cffi  >= 23
numpy        >= 1.24   # optional
zstandard    >= 0.22   # recommended (falls back to zlib)
```

**Manual Turbo update:** put `DNQ_App.py` and `dnq_auto.py` in the project root; put `dnq_turbo.py`, `dna_tri_cell.py`, and `bach_cau.py` under `core/`.

---

## 🗂️ LAYOUT

```
DNAHyperCipher/
├── DNQ_App.py
├── dnq_auto.py
├── build.bat
├── README.md / README.en.md
└── core/
    ├── dnq_turbo.py          ← Turbo engine v22
    ├── dna_tri_cell.py
    ├── dna_hyper_cipher_qi.py
    ├── helix_stream.py
    ├── bach_cau.py
    └── …
```

Compression / parity: app settings (`~/.dnq92`), keys `level` (`fast` | `balanced` | `max`) and `parity` (`8` | `16` | `32` | `64` | `0`).

---

## 🔐 SECURITY NOTES

- Cryptographic strength comes from **Argon2id + ChaCha20-Poly1305 + AES-256-GCM + HMAC**.
- DNA / HelixStream (when enabled) are keyed outer layers; they do not replace the standard AEADs.
- Tri-Cell and parity serve **integrity and light repair**; they do not raise password-guessing cost.
- Losing password, keyfile, **and** `DNQR-…` together means the content cannot be recovered.
- Keep the keyfile and recovery key **separate** from the `.dnq` file.

---

## 🔧 CONTACT

- **Author:** Thái Thông  
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)

**Vietcombank** `9898661918` — **NGUYỄN NGỌC THÁI THÔNG**

---

<div align="center">

**Thank you for using DNA Hyper Cipher!** 🧬  
Your data, on your machine, under your control.

</div>
