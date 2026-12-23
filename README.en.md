# 🧬 DNA HyperCipher

<div align="center">

**Encrypt files and folders on your own machine — no Internet, no server, no account**

[![Version](https://img.shields.io/badge/Version-12.5-blue?style=for-the-badge)](release_ready/version.json)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-installation--usage)
[![Offline](https://img.shields.io/badge/100%25-Offline-green?style=for-the-badge)](#-security-notes)
[![KDF](https://img.shields.io/badge/KDF-Argon2id-orange?style=for-the-badge)](#-architecture)
[![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM-purple?style=for-the-badge)](#-architecture)

**🌐 [Phiên bản tiếng Việt](README.md)** · **[⬇️ Download DNQ_HyperCipher.exe](DNQ_HyperCipher.exe)** · **[✨ Features](#-features)** · **[⚡ Turbo](#-turbo-engine)** · **[⏱️ Scheduler](#-scheduled-encryption--gmail)** · **[🛡️ Security](#-security-notes)**

</div>

![DNA HyperCipher main window](images/screenshot-main.png)

---

## ✨ Features

- **Encrypt a file or an entire folder** into one `.dnq` package.
- **Stream-based decryption** with bounded RAM and no full-size ciphertext/plaintext copies.
- **Password + keyfile + `DNQR-…` recovery key**.
- **Four profiles:** Balanced, Auto, Fast and Full.
- **Turbo compression:** Zstandard with zlib fallback; suitable for difficult-to-compress data.
- **1 MiB processing chunks:** stable progress and resumable/multi-part jobs.
- **Windows context menu:** quick encrypt, full encrypt and decrypt `.dnq`.
- **Drag-and-drop:** drop files, folders or `.dnq` packages directly onto the app.
- **Scheduled runs:** Windows Tasks, configurable cycles and fixed `HH:MM` times.
- **Gmail:** send key ZIP packages without emailing encrypted data.
- **Tri-Cell & parity:** detect light damage, repair where possible and quarantine serious tampering.
- **Legacy support:** open older Turbo/standard packages.
- **Vietnamese / English interface** and optional randomized outer name.

---

## 🖱️ Windows context menu

| Windows Explorer action | File | Folder |
|---|:---:|:---:|
| 🟦 **Quick Encrypt (DNQ HyperCipher)** | ✅ | ✅ |
| 🔷 **Full Encrypt / configure options** | ✅ | ✅ |
| 🔓 **Decrypt (DNQ HyperCipher)** | `.dnq` only | — |

<div align="center">
<img src="images/menu1.png" alt="File context menu" width="49%">
<img src="images/menu.png" alt="Folder context menu" width="49%">
</div>

The shell menu opens the app and loads the selected target. Source, destination, key material and profile are still shown for review before execution.

---

## ⚡ Turbo engine

DNQT Turbo uses a streaming pipeline instead of processing the whole folder in RAM:

```mermaid
flowchart LR
    A["📁 File / Folder"] --> B["📦 Metadata"]
    B --> C["🗜️ Block compression"]
    C --> D["✂️ 1 MiB chunks"]
    D --> E["🔐 ChaCha20-Poly1305"]
    E --> F["🔐 AES-256-GCM"]
    F --> G["🛡️ Tri-Cell + parity"]
    G --> H["💾 .dnq package"]
```

| Highlight | Description |
|---|---|
| **End-to-end streaming** | No full-size temporary tar/ciphertext copy |
| **Bounded RAM** | Memory depends on block size, not entire folder size |
| **Selectable compression** | `fast` · `balanced` · `max` |
| **Parity repair** | Repairs light damage within capability and quarantines serious tampering |
| **Stream decryption** | Authenticates chunks and finalizes the destination after final verification |
| **Hard-to-compress data** | Avoids uncontrolled expansion from the older pipeline |

> Real throughput depends on CPU, core count, cache, compression and disk speed. HDD, USB and network storage may be the bottleneck; benchmark on the same machine, files and disk for a fair comparison.

---

## 🎯 Encryption profiles

| Profile | Priority | Use when |
|---|---|---|
| ⚖️ **Balanced** *(default)* | Balance speed / size / security | Everyday use |
| 🧠 **Auto** | Select parameters from size | Let the app decide |
| ⚡ **Fast** | Maximum throughput | Large or already-compressed data |
| 🏰 **Full** | Strong Argon2id + denser parity | Sensitive data and long-term storage |

All profiles use the standard KDF/AEAD stack. Profiles change compression, frame, parity and key-cost parameters.

---

## 🔓 Fast & safe decryption

The 12.5 decryption flow:

1. Read `.dnq` in chunks instead of loading the complete file into RAM.
2. Check header, trailer, hash, `.seal` and chunk state.
3. Authenticate, decompress and write in a pipeline.
4. Wrong password/keyfile → error only, **no false quarantine**.
5. Light damage within parity → repair and warning.
6. Serious tampering or missing data → quarantine, not silent decryption.

**Tips for faster decryption:**

- Extract to SSD instead of slow network or USB storage.
- Keep the full `.dnq` and do not modify storage while a run is active.
- Use **Fast** for already-compressed data.
- Use a local keyfile rather than a slow USB keyfile where practical.
- Avoid several concurrent jobs on the same disk.

---

## 🔐 Keys & recovery

DNA HyperCipher supports three key components:

- **Password** chosen by the user.
- **Optional keyfile**.
- **One-time `DNQR-…` recovery key** shown during encryption.

> Do not store the password, keyfile, recovery key and `.dnq` together on the same disk or folder.

If password, keyfile and `DNQR-…` are all lost, the content cannot be recovered.

---

## ⏰ Scheduled encryption + Gmail

![Scheduled encryption window](images/screenshot-auto.png)

1. Choose the source folder and `.dnq` destination.
2. Select a cycle: `6 hours`, `12 hours`, `1–3 days`, week, month, year or custom text.
3. Select a run time using `HH:MM`, for example `23:00`.
4. Choose where keys are kept: PC, Gmail or both.
5. Keep 1 / 2 / 3 / all older encrypted copies.

**Scheduler improvements (12.5)**

- Windows Tasks run at the exact scheduled time; open app checks periodically.
- The table shows folder names and full paths on hover.
- **Time left** uses red ≤ 1 h, yellow ≤ 24 h and cyan ≤ 7 days.
- Multi-part packages continue after a shutdown.
- Password + keyfile + recovery self-check before marking a run complete.
- Gmail app password stored with Windows DPAPI.

### Gmail key package

The ZIP contains password, keyfile, `DNQR-…` recovery key and recovery instructions. **Encrypted data is not emailed.**

> Use a **16-character Gmail app password**, not your normal Gmail login password.

---

## 🛡️ Tri-Cell & White Cell

| Situation | Result |
|---|---|
| Wrong password / keyfile | Error only — **no quarantine** |
| Light damage within parity | Self-repair + warning |
| Serious tampering / missing data | **Quarantine** |
| Already quarantined | Recovery key only + confirmation |
| Hash or `.seal` mismatch | Alert or quarantine |
| File deleted / fully overwritten | Requires a backup copy |

---

## 🛡️ Ransomware

Ransomware usually does not break encryption software. It overwrites or deletes files, or copies encrypted data and then demands payment.

With `.dnq` packages:

- Missing password / keyfile / recovery key means original content cannot be read.
- Light damage may be repaired by parity.
- Serious damage causes quarantine instead of silent decryption.
- A deleted or fully overwritten `.dnq` requires a backup; parity cannot replace it.

**Recommended practice:** encrypt → keep `.dnq` and keys apart → enable Windows Controlled Folder Access → use **3-2-1 backups**.

---

## 🧱 Architecture

```text
Cryptographic strength = Argon2id + ChaCha20-Poly1305 + AES-256-GCM + HMAC
Integrity              = Tri-Cell + parity + hash + .seal
Data processing        = streaming + block compression + 1 MiB chunks
Interaction            = desktop app + Windows context menu + Task Scheduler
```

---

## 📥 Installation & usage

**Run the release:**

- Download [DNQ_HyperCipher.exe](DNQ_HyperCipher.exe).
- Run directly on Windows 10 / 11 64-bit.
- No Python, account or server required.
- Internet is not required for encrypt/decrypt operations.

**Verify the release**

```powershell
Get-FileHash .\DNQ_HyperCipher.exe -Algorithm SHA256
```

| Item | Value |
|---|---|
| Version | **12.5** |
| Release date | **2026-12-23** |
| Size | **36,326,111 bytes** |
| SHA-256 | `1ccf598e4df365df20801a0b897dead8b77f0b4b1f3c1fafd2a06763f7e22c34` |

Authoritative release metadata is maintained in [`release_ready/release_manifest.json`](release_ready/release_manifest.json).

---

## 🔐 Security notes

- Real security depends on a strong password, separate keyfile and separate recovery key.
- The outer name can be hidden optionally; this is not absolute anonymity.
- Tri-Cell/parity provides integrity and light repair; it does not replace strong keys or backup.
- Do not delete source files until the `.dnq` package has been opened and verified.

---

## 🔧 Contact

- **Author:** Thái Thông
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)
- **Vietcombank:** `9898661918`
- **Account name:** NGUYỄN NGỌC THÁI THÔNG

---

<div align="center">

**Thank you for using DNA HyperCipher!** 🧬

*Your data, on your machine, under your control.*

</div>
