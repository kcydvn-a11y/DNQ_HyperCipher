<div align="center">

<img src="images/logo.png" width="140" alt="DNQ HyperCipher logo">

# 🧬 DNA HYPER CIPHER

**🌐 [Phiên bản tiếng Việt](README.md)**

**Encrypt files and folders on your own machine — no Internet, no server, no account.**

![Version](https://img.shields.io/badge/Version-10.1%2B-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Offline](https://img.shields.io/badge/100%25-Offline-orange?style=for-the-badge)

**[⬇️ Download the .exe](../../releases)** · **[🛡️ Anti-ransomware](#-anti-ransomware--plain-english)** · **[✨ Features](#-core-features)** · **[🔐 Honest security](#-honest-security-notes)**

<br>

<img src="images/screenshot-main.png" width="760" alt="DNA Hyper Cipher main window">

</div>

---

## 🛡️ ANTI-RANSOMWARE — PLAIN ENGLISH

### What does ransomware usually do?

Most ransomware does **not** crack your encryption app. It does three simple steps:

1. **Copy** your files  
2. **Encrypt its own copies** with *its* keys  
3. **Delete or overwrite the originals** → you only have files locked by the attacker, then a ransom note  

### How is a DNA Hyper Cipher `.dnq` different?

| Question | Short answer |
|----------|----------------|
| Can ransomware **read** the data inside a `.dnq`? | **No** (without your password + keyfile / recovery). It is already standard AEAD ciphertext (Argon2id + two AEAD layers). |
| What if ransomware **encrypts the `.dnq` again**? | Usually it only **damages the package** — it still **cannot** recover your original content. The real danger is **delete / overwrite** of the `.dnq` file. |
| Does the app **block 100%** of delete/copy on the PC? | **We do not claim 100%.** Without a kernel driver, a process running as **the same Windows user** can still override ACLs. This is a **strong obstacle + early warning**, not absolute immunity. |

### What does the app do to **hinder** ransomware? (10.1+ / White-cell v4)

1. **Lock `.dnq` files after encryption**  
   - **Read-only** attribute  
   - On Windows: **ACL deny delete/write** for the Users group (best-effort)  
2. **White-blood-cell patrol**  
   - Checks hash + keyed `.seal`  
   - File **changed** or **missing** → alert + **quarantine**  
3. **Optional file-lock PIN (recommended)**  
   - 4–12 digits, stored with DPAPI on Windows  
   - Temporary unlock for legitimate decrypt/delete only after entering the PIN in the app  
4. **Tri-Cell**  
   - Self-repairs light damage; heavy tampering → **no decrypt** except recovery + confirmation  

> **For important data, also do this:**  
> - Enable **Windows Security → Controlled folder access**  
> - **3-2-1 backups** (PC + offline disk + versioned cloud)  
> - **Never keep the keyfile next to** the `.dnq`  
> - Store the **DNQR-…** recovery code offline, away from the main PC  

**One sentence:** The app does **not** replace backups + Controlled Folder Access; it makes your offline encrypted files **harder for ransomware to “eat”** (hard to read, harder to silent-delete, with patrol and quarantine).

---

## 🆕 10.1+ UPGRADE — SIMPLE SUMMARY

| Before | After |
|--------|--------|
| White-cell only **reported** changes | **Locks** files + **alerts + quarantines** on change / missing |
| Auto schedule: day / week / month / year | Also **every 6 / 12 hours** (or type `8 hours`, `10 days`…) |
| Multiple recovery styles | **One unified DNQR-** recovery code |
| README barely mentioned ransomware | **Anti-ransomware section first** + honest limits |

Files to merge into the repo / build:

- `core/bach_cau.py` → **White-cell v4** (lock + PIN + patrol)  
- `dnq_auto.py` → schedules with **hours**  
- (optional) `dnq_lock_hooks.py` → GUI PIN integration hints  

---

> More than “put a password on a file”. DNA Hyper Cipher combines **industry-standard crypto** (Argon2id + two independent AEAD layers) with its **own immune system**: per-block tags, parity **self-repair**, decoy key slots, and a **white-cell** that patrols and can lock files.

---

## ✨ CORE FEATURES

- **Encrypt files or whole folders** → **one `.dnq`**, streaming, bounded RAM.  
- **Password + keyfile + `DNQR-…` recovery** (shown once at encryption).  
- **4 modes** (Balanced / Auto / Fast / Full) — same security layers; differ by frame size and (Full) Argon2id cost.  
- **Tri-Cell v21**: detect · repair up to 2 blocks/group · quarantine.  
- **White-cell v4**: patrol + **best-effort anti-delete/write lock** + optional PIN.  
- **Scheduled auto + Gmail**: cycles in **hours / days / weeks / months / years**, resume after reboot, Windows Task Scheduler.  
- Random output names, VI/EN UI, fast startup, backward compatible.

---

## 🧱 ARCHITECTURE (short)

```
Real crypto     = Argon2id + ChaCha20-Poly1305 + AES-256-GCM-SIV + HMAC
Integrity       = Tri-Cell v21 + White-cell v4 (patrol + file lock)
Identity layer  = DNA / HelixStream (keyed outer layers)
```

---

## ⏰ AUTO SCHEDULE (updated)

1. Folder to encrypt  
2. Where to save `.dnq` copies  
3. **Repeat every:** `6 hours` · `12 hours` · `1 day` · `3 days` · `week` · `month` · `year`  
   (or type `8 hours`, `10 days`…)  
4. First run time + where keys go (PC / Gmail / both)  
5. **New schedule** — continues after Windows sign-in (~10 min check interval)

<img src="images/screenshot-auto.png" width="560" alt="Scheduled auto-encryption window">

---

## 🛡️ IMMUNE SYSTEM (quick)

| Situation | Behaviour |
|-----------|-----------|
| Wrong password | Normal error, **no** quarantine |
| Light block damage | **Self-repair**, warning |
| Header / heavy tamper | **Quarantine** |
| Already quarantined | Recovery key + **confirm** only |
| White-cell: change / missing | Alert + quarantine mark |

---

## 📥 INSTALL & RUN

**Exe:** [Releases](../../releases) → `DNQ_HyperCipher.exe`  

**From source:**
```bash
pip install -r requirements.txt
python DNQ_App.py
```

**Build:** put `build.bat` next to `DNQ_App.py` and double-click.

```text
cryptography >= 42
argon2-cffi  >= 23
numpy        >= 1.24   # optional, faster
```

---

## 🗂️ LAYOUT

```
DNAHyperCipher/
├── DNQ_App.py
├── dnq_auto.py              # schedule (hour cycles supported)
├── build.bat
└── core/
    ├── dna_hyper_cipher_qi.py
    ├── dna_tri_cell.py
    ├── helix_stream.py
    ├── bach_cau.py          # White-cell v4 (lock + PIN + patrol)
    └── ...
```

---

## 🔐 HONEST SECURITY NOTES

- Password-guessing strength = password + Argon2id + keyfile (not marketing names).  
- DNA / HelixStream are **extra** layers; core safety remains standard AEAD.  
- **Lose password + keyfile + DNQR = data gone forever.** No back door.  
- File lock / PIN **hinders silent delete**; it does **not** replace Controlled Folder Access + backups.  
- Limits: original name in metadata; temp files; Python RAM; white-cell only while app/task runs.

See also: `SECURITY_NOTES.txt`.

---

## 🔧 CONTACT

- **Author:** Thái Thông  
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)

### 💰 Support

**Vietcombank** `9898661918` — **NGUYỄN NGỌC THÁI THÔNG**

---

<div align="center">

**Thank you for using DNA Hyper Cipher!** 🧬  
Your data · on your machine · under your control.

</div>
