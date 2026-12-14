<div align="center">

<img src="images/logo.png" width="140" alt="DNQ HyperCipher logo">

# 🧬 DNA HYPER CIPHER

**🌐 [Phiên bản tiếng Việt](README.md)**

**Encrypt files and folders on your own machine — no Internet, no server, no account.**
DNA-inspired multi-layer design · standard cryptographic core · detects, repairs and quarantines tampered files.

![Version](https://img.shields.io/badge/Version-10.1-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![KDF](https://img.shields.io/badge/KDF-Argon2id-green?style=for-the-badge)
![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM--SIV-purple?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-Offline-orange?style=for-the-badge)

**[⬇️ Download the .exe](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t)** · **[🛡️ Ransomware?](#-ransomware--read-this-first)** · **[✨ Features](#-core-features)** · **[⏰ Auto schedule](#-scheduled-auto-encryption--gmail-key-delivery)** · **[🔐 Honest security](#-honest-security-notes)**

<br>

<img src="images/screenshot-main.png" width="760" alt="DNA Hyper Cipher main window">

</div>

---

## 🛡️ RANSOMWARE — READ THIS FIRST

> Common question: *“If ransomware hits my PC, can it read, delete, or re-encrypt my offline DNQ files?”*

### What ransomware usually does

Most strains do **not** break your encryption app. Typical steps:

1. **Copy** your files  
2. **Encrypt their copy** with *their* key  
3. **Delete or overwrite** the originals so you cannot open them without paying  

They run with **your Windows privileges** (or higher if elevated). No ordinary user-mode app can **absolutely** block delete/overwrite on your own disk without OS features (Controlled Folder Access) or a kernel driver.

### What DNA Hyper Cipher does — and does not

| Situation | Outcome for a DNQ `.dnq` |
|---|---|
| Ransomware tries to **read / “decrypt”** content | **Cannot recover plaintext.** Already ciphertext (Argon2id + two standard AEAD layers). Without password / keyfile / `DNQR-…` it is noise. |
| Ransomware **encrypts again** on top of `.dnq` | Usually **corrupts the package** (Tri-Cell / white-cell → quarantine). **Content does not leak.** You need an intact `.dnq` plus *your* keys. |
| Ransomware **deletes or overwrites** `.dnq` | **The app cannot fully prevent this** under the same (or higher) rights. Limit of every user-mode tool. |
| You still have an **offline copy** | You **can recover**. This is the critical layer. |

**Honest summary:**

- ✅ DNQ is **not** “immune to ransomware deleting files.”  
- ✅ DNQ makes **encrypted data useless to the attacker** without your keys.  
- ✅ **Tri-Cell + white-cell** detect tampering / missing seals and **quarantine**.  
- ✅ **Real defense:** encrypt with DNQ first → keep `.dnq` + keys separate → enable **Windows Controlled Folder Access** → **3-2-1** backups.

> No in-app PIN pretends to stop ransomware deletes. Defense = **standard crypto + backups + Controlled Folder Access**.

---

> More than a password on a file: industry crypto plus an immune system (per-block tags, self-repair, decoy slots, white-cell quarantine).

---

## ✨ CORE FEATURES

- Encrypt files or folders into **one `.dnq`**, streamed.  
- Password + keyfile + recovery `DNQR-…` (shown once).  
- Four modes; detect / repair / quarantine; white-cell monitoring.  
- **Scheduled auto-encryption + Gmail** — **cycle** + **time of day** (e.g. `23:00`).  
- Random outer name, VI/EN UI, fast startup, backward compatible.

---

## 🧱 MULTI-LAYER ARCHITECTURE

```
Real security = Argon2id × (ChaCha20-Poly1305 ⊕ AES-256-GCM-SIV) × HMAC
Integrity     = Tri-Cell × White-cell patrol
Identity      = DNA / HelixStream (keyed outer layers)
```

```mermaid
flowchart TD
    A["📁 File / Folder"] --> B["📦 Pack + metadata"]
    B --> C["🧬 DNA layer"]
    C --> D["🔒 ChaCha20-Poly1305"]
    D --> E["🔒 AES-256-GCM-SIV"]
    E --> F["🌀 HelixStream"]
    F --> G["🛡️ Tri-Cell v21"]
    G --> H["💾 .dnq + .seal"]
    H -.-> I["⚪ White-cell"]
    I -.-> J["🚫 Quarantine"]
```

---

## 🎯 4 ENCRYPTION MODES

| Mode | Frame | Argon2id | When |
|---|---|---|---|
| ⚖️ Balanced *(default)* | 16 KiB | 3 · 128 MiB | Everyday |
| 🧠 Auto | 4 KiB if &lt; 8 MB else 64 KiB | 3 · 128 MiB | Let app choose |
| ⚡ Fast | 64 KiB | 3 · 128 MiB | Large files |
| 🏰 Full | 4 KiB | **4 · 256 MiB** | Highest KDF cost |

Fast does **not** drop security layers.

---

## ⏰ SCHEDULED AUTO-ENCRYPTION + GMAIL KEY DELIVERY

<div align="center">
<img src="images/screenshot-auto.png" width="560" alt="Schedule window">
</div>

### How to schedule

1. Folder to encrypt  
2. Where to save `.dnq` copies  
3. **Repeat every** — `6 hours` / `12 hours` / `1 day` / `3 days` / `week` / `month` / `year` (or type `8 hours`, `10 days`…)  
4. **Run at** — **time only `HH:MM`** (e.g. **`23:00`**).  
   - Anchor = **today** at that time; if already past → **tomorrow**.  
   - Example: cycle **week** + **23:00** ≈ weekly at 23:00 from the first valid run.  
   - Full `YYYY-MM-DD HH:MM` still accepted.  
5. Keys: Gmail / PC / both  
6. Old copies: keep 1 / 2 / 3 / all  

Quick buttons: **20:00 · 08:00 · 23:00** → **Create new schedule**.

Key zip: password + keyfile + one `DNQR-…`. **Encrypted data is never emailed.**

Resume after shutdown; Windows Task Scheduler (~10 min); self-check with password and recovery; Gmail app password via **DPAPI**.

---

## 🛡️ TRI-CELL & WHITE BLOOD CELL

| Situation | Result |
|---|---|
| Wrong password | Error only |
| Few bad blocks | Self-repair + warning |
| Severe tamper | Quarantine |
| Already quarantined | `DNQR` + confirm |
| Hash/seal mismatch / missing | Alert / quarantine |

---

## 📥 INSTALL

**Exe:** [Releases](../../releases)  
**Source:** `pip install -r requirements.txt` then `python DNQ_App.py`  
**Build:** `build.bat` next to `DNQ_App.py`

---

## 🗂️ LAYOUT & WHAT TO REPLACE

```
DNAHyperCipher/
├── DNQ_App.py
├── dnq_auto.py      ← root (cycles + HH:MM schedule)
├── README.md / README.en.md
└── core/ …
```

| Deliverable file | Put it here |
|---|---|
| `README.md` | Repo root |
| `README.en.md` | Repo root |
| `dnq_auto.py` | Project **root** (same folder as `DNQ_App.py`) |

No PIN-based anti-delete claim — see ransomware section above.

---

## 🔐 HONEST SECURITY NOTES

- Real strength: **Argon2id + ChaCha20-Poly1305 + AES-256-GCM-SIV + HMAC**.  
- DNA / HelixStream are custom **outer** layers; they cannot weaken AEAD. “Quantum Immune” is a name, not a proven post-quantum claim.  
- Tri-Cell does not raise password-guess cost.  
- Lose password **and** keyfile **and** `DNQR` = permanent loss.  
- Ransomware: crypto protects **content**; backups + Controlled Folder Access protect against **deletion**.

---

## 🔧 CONTACT

- **Author:** Thái Thông  
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)  
- **Vietcombank** `9898661918` — **NGUYỄN NGỌC THÁI THÔNG**

---

<div align="center">

**Thank you for using DNA Hyper Cipher!** 🧬  
Your data, on your machine, under your control.

</div>
