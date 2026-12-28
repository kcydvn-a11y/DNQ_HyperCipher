# 🧬 DNA HYPER CIPHER

<div align="center">
<img src="images/logo.png" alt="DNA Hyper Cipher logo" width="96">
</div>

**🌐 [Phiên bản tiếng Việt](README.md)** · Encrypt files and folders on your own machine — no Internet, no server, no account

![Version](https://img.shields.io/badge/Version-12.5-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![KDF](https://img.shields.io/badge/KDF-Argon2id-green?style=for-the-badge)
![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM-purple?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-Offline-orange?style=for-the-badge)

> DNA-inspired multi-layer design · standard cryptographic core · detect, repair & quarantine · **Turbo streaming engine** for large folders.

**[⬇️ Download the .exe](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t)** · **[💽 Virtual drive](#-password-protected-virtual-drive-new)** · **[📦 GitHub](https://github.com/kcydvn-a11y/DNQ_HyperCipher)** · **[✨ Features](#-core-features)** · **[🖱️ Context menu](#-windows-context-menu)** · **[⚡ Turbo](#-turbo-engine-v22)** · **[⏰ Schedule](#-scheduled-auto-encryption--gmail)** · **[🛡️ Ransomware](#-about-ransomware)** · **[🔐 Security](#-security-notes)**

![DNA Hyper Cipher main window](images/screenshot-main.png)

---

## 💽 Password-protected virtual drive (new)

Unlock once, then work as on any ordinary drive: open, edit and save files directly, **with no manual encrypting or decrypting**. Data on disk stays encrypted; locking the drive closes it.

### Strengths

- **Faster daily work:** no decrypt, edit and re-encrypt cycle.
- **Chunked encryption (AES-256-GCM, key derived from your password with scrypt):** editing a large file does not rewrite all of it.
- **Per-program password prompt:** when enabled, an unknown program needs your confirmation before reading files.
- **Encrypted recycle bin:** recover deleted files or overwritten versions.
- **One-button backup:** move the whole vault to another PC, still encrypted.

### Requirements

- Install [WinFsp](https://winfsp.dev/rel/) once on each PC (required to create and open drives).
- Use a password of at least 12 characters and keep it safe. Forgetting it can mean losing everything on the drive.

### Create a drive

- **New drive:** click “+ New drive”, choose where data is stored, set a password.
- **From a folder:** click “Create from an existing folder”. Originals are kept by default; with “Move into the drive” they are deleted only after verification. Remaining originals are not protected.

### Unlock and lock

- Unlock with your password and the drive appears in This PC. When done, click “Lock” or “Lock all”.
- Optional auto-lock when you are away (drives with open files stay unlocked). Shutting down locks the drive.
- “Remember on this PC” is convenient, but anyone using your Windows account can then open the drive.

### Recover files

- Unlock → “Options” → “Drive recycle bin” → select files → Restore.
- Old copies are kept 7 days. Above 2 GB the oldest are dropped if the disk is nearly full. Deleting does not free space until you empty the bin.

### Back up and move

- “Options” → “Back up drive to USB / elsewhere…”.
- On the new PC: install WinFsp and DNQ, copy the DNQ_Kho_… folder to disk, click “Open an existing vault” and enter the password. The two copies do not sync.

> ⚠️ Limits: this is not an antivirus. Malware that hijacks an allowed program can still read or damage files. Copies taken out and temp files on C: are not protected. The drive does not replace backups, or BitLocker if the computer is lost.

---

## ✨ CORE FEATURES

- **Encrypt a file or an entire folder** into one `.dnq`, streamed with bounded RAM.
- **Password + keyfile + recovery key `DNQR-…`** (shown once at encrypt time).
- **Turbo engine (DNQT v22)** — many times faster than the previous generation, near 1× size on already-compressed data.
- **Detect, self-repair light damage, quarantine** on serious tampering; **white-cell** watches hash and `.seal`.
- **Scheduled auto-encryption + Gmail** — pick a cycle and a time of day (e.g. `23:00`).
- Optional random outer filename, Vietnamese / English UI, fast startup, opens legacy packages (v14–v21).
- **Windows context menu** — quick encrypt, full encrypt and direct `.dnq` decrypt.
- **Stream decryption** — bounded RAM, chunk authentication and reduced waiting time.
- **Separate key management** — password, keyfile and recovery key can remain outside the `.dnq` package.
- **Stable processing for large jobs** — 1 MiB chunks, bounded RAM and part-by-part scheduling.
- **Portable executable** — the release needs no Python runtime or account.

---

## 🖱️ WINDOWS CONTEXT MENU

Release 12.5 supports direct actions from Windows Explorer:

| Action | File | Folder |
|---|:---:|:---:|
| **Quick encrypt (DNQ HyperCipher)** | Yes | Yes |
| **Full encrypt — configure in the app** | Yes | Yes |
| **Decrypt (DNQ HyperCipher)** | `.dnq` only | No |

<div align="center">
<img src="images/menu1.png" alt="File context menu" width="49%">
<img src="images/menu.png" alt="Folder context menu" width="49%">
</div>

The shell menu opens the app and loads the selected target. Password, keyfile, profile and destination are still shown for review before execution.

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

![Schedule window](images/screenshot-auto.png)

1. Choose the **folder to encrypt** and **where to store** `.dnq` copies.
2. **Repeat every** — `6 hours` · `12 hours` · `1 day` · `3 days` · `week` · `month` · `year` (or type `8 hours`, `10 days`…).
3. **Run at** — time only `HH:MM` (e.g. `23:00`). Anchor = today at that time; if already past → tomorrow. Week + `23:00` ≈ weekly at 23:00.
4. **Where keys go** — Gmail / this PC / both. **Old copies** — keep 1 / 2 / 3 / all.

Quick buttons: **20:00 · 08:00 · 23:00**.

**Key package** (zip): password + keyfile + one `DNQR-…` + how-to. **Encrypted data is never emailed.**

**Scheduler improvements (12.5)**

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

**Release executable:** [DNQ_HyperCipher.exe](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t)

The release runs directly on Windows 10 / 11 64-bit. No Python or account is required. Internet is not required for encrypt/decrypt operations.

**Verify the executable:**

```powershell
Get-FileHash .\DNQ_HyperCipher.exe -Algorithm SHA256
```

| Item | Value |
|---|---|
| Version | **12.5** |
| Release date | **2026-12-23** |
| Size | **36,326,111 bytes** |
| SHA-256 | `1ccf598e4df365df20801a0b897dead8b77f0b4b1f3c1fafd2a06763f7e22c34` |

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

**Thank you for using DNA Hyper Cipher!** 🧬  
Your data, on your machine, under your control.
