<div align="center">

<img src="images/logo.png" width="140" alt="DNQ HyperCipher logo">

# 🧬 DNA HYPER CIPHER

**🌐 [Phiên bản tiếng Việt](README.md)**

**Encrypt files and folders right on your own machine — no Internet, no server, no account.**
A multi-layer architecture inspired by DNA · a standard cryptographic core · it detects, repairs and quarantines tampered files by itself.

![Version](https://img.shields.io/badge/Version-10.1-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![KDF](https://img.shields.io/badge/KDF-Argon2id-green?style=for-the-badge)
![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM--SIV-purple?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-Offline-orange?style=for-the-badge)

**[⬇️ Download the .exe](../../releases)** · **[✨ Features](#-core-features)** · **[🧱 Architecture](#-multi-layer-architecture)** · **[⏰ Scheduled auto-encryption + Gmail](#-scheduled-auto-encryption--gmail-key-delivery)** · **[🔐 Honest security notes](#-honest-security-notes)**

<br>

<img src="images/screenshot-main.png" width="760" alt="DNA Hyper Cipher main window">

</div>

---

> This is more than "put a password on a file". DNA Hyper Cipher combines **industry-standard encryption** (Argon2id + two independent AEAD layers) with its **own immune system**: every data block carries a chained authentication tag, parity data lets it **self-repair damaged files**, decoy key slots mislead attackers, and a "white blood cell" patrol **quarantines files that were touched**.

---

## ✨ CORE FEATURES

- **Encrypts files or whole folders** — a folder is packed and encrypted into **one single `.dnq` file**. Processing is streamed with bounded RAM, so large files work fine.
- **Password + Keyfile + Recovery Key** — three independent ways to unlock:
  - 🔑 *Password* (at least 12 characters; a random password generator gives ~117 bits, plus a strength estimate).
  - 📄 *64-byte keyfile*, auto-generated and kept completely separate from the `.dnq` file.
  - 🆘 *Recovery key `DNQR-…`* — shown **only once** at encryption time; it opens the file if you forget the password or lose the keyfile.
- **4 encryption modes** to fit your needs (see the [table below](#-4-encryption-modes)).
- **Detect + repair + quarantine** — a corrupted or modified file is pinpointed down to the exact block; if it is within repair capacity it is **healed automatically**, and if tampering is suspected it is **quarantined**.
- **White-blood-cell patrol** — watches your encrypted files, compares hash + keyed seal (`.seal`), detects changes and proactively marks them as quarantined.
- **Scheduled auto-encryption + keys sent through Gmail** — pick a folder and a cycle; the app does the rest, even when it is not open ([details](#-scheduled-auto-encryption--gmail-key-delivery)).
- **Hide the original name** — optional: rename the output to `DNQ_<random>.dnq`.
- **Vietnamese / English UI**, adjustable font size `A–` / `A+`, dark theme with an animated DNA helix.
- **Fast startup** — the window appears instantly while the crypto core loads in the background.
- **Backward compatible** — opens files from earlier versions (DNQT v14 → v20, DNQQ v10 → v12).

---

## 🧱 MULTI-LAYER ARCHITECTURE

```
Real security   = Argon2id × (ChaCha20-Poly1305 ⊕ AES-256-GCM-SIV) × HMAC
Integrity       = Tri-Cell (detect + self-repair + quarantine) × White-blood-cell patrol
"Identity" layer = DNA / Codon / Intron / HelixStream (keyed scrambling, stacked on top)
```

```mermaid
flowchart TD
    A["📁 File / Folder"] --> B["📦 Pack + metadata (DNQA)"]
    B --> C["🧬 DNA layer: epigenetic bases → codons → introns → permutation matrix"]
    C --> D["🔒 ChaCha20-Poly1305 (per frame)"]
    D --> E["🔒 AES-256-GCM-SIV (outer AEAD, independent key)"]
    E --> F["🌀 HelixStream shell (custom ARX)"]
    F --> G["🛡️ Tri-Cell v21: Identity · Integrity · Guardian + Dual-Parity"]
    G --> H["💾 .dnq file + .seal"]
    H -.-> I["⚪ White-blood-cell patrol"]
    I -.->|"hash/seal mismatch"| J["🚫 Quarantine"]
```

### Layer by layer

| # | Layer | What it does | Type |
|---|---|---|---|
| 1 | **Argon2id** | Turns *password + keyfile* into a key; deliberately costs RAM/CPU to resist GPU cracking. Normal: 3 passes / 128 MiB · Full: 4 passes / 256 MiB | 🔐 Standard crypto |
| 2 | **HKDF-SHA512** | Splits one root key into independent sub-keys for each layer / frame | 🔐 Standard crypto |
| 3 | **ChaCha20-Poly1305** | Encrypts and authenticates every data frame | 🔐 Standard crypto |
| 4 | **AES-256-GCM-SIV** | Second AEAD layer with an **independent key** — if one layer ever had a flaw, the other still holds | 🔐 Standard crypto |
| 5 | **HMAC-SHA512** | Authentication tag over the whole header + manifest | 🔐 Standard crypto |
| 6 | **DNA layer** | 16 epigenetic states (A T C G · a t c g · M H E R · X Y Z W) → triplets = **4096 codons**, "protein folding", **intron** insertion, keyed matrix permutation | 🧬 Identity layer (keyed, reversible) |
| 7 | **HelixStream** | Custom ARX stream cipher (add–rotate–xor), 20 rounds, with a "complementary strand coupling" step like the two strands of DNA | 🧬 Extra layer, custom design |
| 8 | **Tri-Cell v21** | Three "cells": **Identity** (File ID) · **Integrity** (per-block chained links) · **Guardian** (final tag). Dual parity P/Q → **repairs up to 2 damaged blocks per group** | 🛡️ Integrity & self-repair |
| 9 | **Phantom Genome** | 2 real key slots + 4 random **decoy** slots, plus a *canary* — someone tampering with the header cannot tell which slot is real | 🛡️ Deception |
| 10 | **Immune Quarantine** | When tampering is suspected a hard quarantine mark is written. Only the recovery key can open it, and you must **confirm** first | 🛡️ Isolation |
| 11 | **White blood cell v3** | Background patrol: checks SHA-256 + keyed seal, detects changed / missing files, quarantines them automatically | ⚪ Monitoring |

> 💡 **In plain words:** layers 1-5 are the "real safe" (international standards). Layers 6-7 are an extra "padlock" that carries the project's own identity. Layers 8-11 are the "alarm, self-patching and lock-up system for intruders" — something ordinary encryption tools do not have.

---

## 🎯 4 ENCRYPTION MODES

All 4 modes go through **every layer** (DNA, both AEADs, HelixStream, Tri-Cell). The real differences are only the **frame size** and (for Full mode only) the **Argon2id cost**.

| Mode | Frame | Argon2id | When to use it |
|---|---|---|---|
| ⚖️ **Quantum Immune – Balanced** *(default)* | 16 KiB | 3 passes · 128 MiB | Everyday use — balance between speed and local self-repair |
| 🧠 **Auto – Adaptive** | 4 KiB if file < 8 MB, otherwise 64 KiB | 3 passes · 128 MiB | Don't want to think — the app picks by file size |
| ⚡ **Fast – High throughput** | 64 KiB | 3 passes · 128 MiB | Large files (video, photos, backups) needing high throughput |
| 🏰 **Full – Stronger KDF** | 4 KiB | **4 passes · 256 MiB** | Your most sensitive data. Costs more CPU/RAM when deriving the key, but makes password guessing twice as hard |

> **Honest note:** "Fast" mode does **not** drop any security layer — it only uses bigger frames. Smaller frames give finer-grained local error detection/repair but run slightly slower.

---

## ⏰ SCHEDULED AUTO-ENCRYPTION + GMAIL KEY DELIVERY

<div align="center">
<img src="images/screenshot-auto.png" width="560" alt="Scheduled auto-encryption window">
</div>

Pick a folder once — from then on the app **encrypts it on a cycle**, even when you are not running the app.

### How to use it

1. **Folder to encrypt** → click *Choose…*
2. **Save encrypted copies to** → the folder that will hold the `.dnq` copies
3. **Repeat every** → day / week / month / year, or type any number of days (for example `10`)
4. **First run** → type a time, or click *Today 20:00 · Tomorrow 08:00 · Next week*
5. **Where to keep the keys** → choose one of three:

   | Option | Meaning |
   |---|---|
   | 📨 **Send email** | The key package is sent to your Gmail and **not kept on the PC** |
   | 💻 **Save on this PC** *(default)* | The key package sits next to the encrypted copy; no Gmail needed |
   | 📨💻 **Gmail and PC** | Keep both places — safest if you lose one |

6. **Old copies** → *Keep only the newest / Keep 2 / Keep 3 / Keep all* — automatic cleanup so your disk doesn't fill up.

Click **Create new schedule** and you are done. There are also *Save changes · Delete schedule · Encrypt now · Send test* buttons.

### What is inside the email key package?

One zip containing the **password + keyfile + 1 recovery code `DNQR-…`** and an instruction file (`HUONG_DAN.txt` / `HOW_TO_OPEN.txt`). Your encrypted data is **never** emailed — it stays on your PC. An attacker needs *both*: the encrypted copy on your machine **and** the key package in your Gmail.

### Strengths of the automatic mode

- 🔁 **Resumes after a shutdown** — data is split into ~50 MB parts; a power cut only redoes the part in progress. The schedule table shows *"Resuming x/y parts"*.
- 🪟 **Runs with Windows** — uses Task Scheduler (checks at most every ~10 minutes). After you log in it continues by itself, **no need to open the app**.
- ✅ **Self-check before delivery** — after encrypting, the app reopens the file with *password + keyfile* **and** with the *recovery key*; it counts as success only if both work.
- 🗜️ **Smart compression** — already-compressed data (photos, video, zip…) uses light compression for speed; other data uses a balanced level.
- 🔒 **Secrets are protected** — the Gmail app password is stored with **Windows DPAPI**; the app never writes passwords or keys to its logs.
- 🪫 **Plays nice** — lowers its own priority while running in the background so your PC stays smooth.

> **Gmail app password (16 characters):** do not use your normal Gmail password. Turn on 2-step verification → create an *App password* in your Google account → paste it into the field. The app has a *"Show how to get an app password"* section with step-by-step help.

---

## 🛡️ THE IMMUNE SYSTEM: TRI-CELL & WHITE BLOOD CELL

```
.dnq file  =  [Header + real/decoy key slots + canary + Identity]
              [Block 1 + Bond tag] [Block 2 + Bond tag] ... [Block n + Bond tag]
              [Final Guardian tag] [P/Q parity strand]
```

| Situation | What happens |
|---|---|
| Wrong password / keyfile | A normal error. **No** quarantine (a wrong guess is not evidence of an attack) |
| A few damaged blocks (disk error, bit rot) | The exact blocks are found → **self-repaired** from parity (up to 2 blocks per group) → a warning is logged and you are advised to re-encrypt |
| Header modified, canary mismatch, Bond mismatch beyond repair | **Quarantine** level 2–3, no decryption |
| File already quarantined | Opens only with the `DNQR` recovery key, and you must **confirm** because the data may be unsound |
| White blood cell sees a hash/seal mismatch | Automatically marks it quarantined; the next open is blocked |

---

## 📥 INSTALL & RUN

### Option 1 — Use the `.exe` (easiest)
1. Go to **[Releases](../../releases)** → download `DNQ_HyperCipher.exe`
2. Double-click to run. No Python needed.

> Some antivirus tools may falsely flag `.exe` files packed with PyInstaller. The project is fully open source — you can read it and build it yourself (Option 3).

### Option 2 — Run from source
```bash
pip install -r requirements.txt
python DNQ_App.py
```

### Option 3 — Build the `.exe` yourself
Put `build.bat` next to `DNQ_App.py` and double-click it. The script installs the libraries, **runs a real encrypt/decrypt check**, packages the app and test-runs the exe (`--selftest`).

### Requirements
```text
cryptography >= 42
argon2-cffi  >= 23
numpy        >= 1.24   # optional: makes HelixStream much faster
```

---

## 🗂️ PROJECT STRUCTURE

```
DNAHyperCipher/
├── DNQ_App.py            # Main GUI (tkinter)
├── dnq_auto.py           # Scheduled auto-encryption + Gmail
├── build.bat             # Package the .exe
└── core/
    ├── dna_hyper_cipher_qi.py   # Engine: DNA + Argon2id + 2 AEAD layers
    ├── dna_tri_cell.py          # Tri-Cell v21 (Dual-Parity, Quarantine)
    ├── helix_stream.py          # HelixStream shell (ARX)
    ├── bach_cau.py              # White-blood-cell patrol v3
    ├── tri_cell_v14.py / tri_cell_legacy.py        # Open older files
    ├── dna_hyper_cipher_qi_v10/v11/v12.py          # Open older files
    └── dnq_theme.py / dnq_support.py               # UI & helpers
```

---

## 🔐 HONEST SECURITY NOTES

This project does **not** oversell what it does. Please read this before using it for important data:

- ✅ **The real cryptographic strength** comes from *Argon2id + ChaCha20-Poly1305 + AES-256-GCM-SIV + HMAC* — all standard algorithms that the community has analysed for years.
- 🧬 The **DNA / HelixStream** layers are **custom designs** that have not been reviewed by the cryptography community. They are only an *extra layer stacked on top*: if they were weak, overall security would still rest on the two standard AEAD layers, and they **cannot reduce** that security. Names such as "Quantum Immune" and "Wormhole" are architecture names, **not** a claim of proven resistance to quantum computers.
- 🛡️ Tri-Cell **does not make passwords harder to guess** — it helps *detect, repair and quarantine*. The cost of guessing depends only on the password + Argon2id + keyfile.
- 🔑 **Losing the password + keyfile + recovery key = losing the data for good.** There is no back door. Keep the recovery key **offline**, apart from the `.dnq` file, and **never store the keyfile next to the encrypted file**.

**Known limitations:**
- The original file name lives inside the package metadata (even if the outer file name is randomised).
- Temporary files exist while processing.
- Python cannot reliably wipe the password from RAM.
- The white-blood-cell patrol only runs while the app is open.
- The recovery key can open the file — guard it like a safe key.

---

## 🔧 CONTACT & SUPPORT

- **Author:** Thái Thông
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)

### 💰 Support the project

**Vietcombank account**
`9898661918` — **NGUYỄN NGỌC THÁI THÔNG**

---

<div align="center">

**Thank you for using DNA Hyper Cipher!** 🧬
Your data, on your machine, under your control.

</div>
