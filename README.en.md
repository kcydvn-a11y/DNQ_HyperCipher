# DNA HyperCipher

**Encrypt files and folders on Windows — no Internet, no server, no account.**

**Release:** 12.5  
**Platform:** Windows 10 / 11 · 64-bit  
**Format:** `.dnq` · legacy compatibility · directory structure preservation  
**Documentation update:** 2026-12-23

<div align="center">

[![Version](https://img.shields.io/badge/Version-12.5-blue?style=for-the-badge)](release_ready/version.json)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-installation)
[![Offline](https://img.shields.io/badge/100%25-Offline-green?style=for-the-badge)](#-security)
[![KDF](https://img.shields.io/badge/KDF-Argon2id-orange?style=for-the-badge)](#-cryptographic-stack)
[![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM-purple?style=for-the-badge)](#-cryptographic-stack)

</div>

**Language:** [Tiếng Việt](README.md) · **Portable release:** `DNQ_HyperCipher.exe`

![DNA HyperCipher main window](images/screenshot-main.png)

---

## Contents

- [Core features](#-core-features)
- [Loading files, folders and drag-and-drop](#-loading-files-folders-and-drag-and-drop)
- [Windows context menu](#-windows-context-menu)
- [Encryption profiles](#-encryption-profiles)
- [Turbo engine](#-turbo-engine)
- [Fast and safe decryption](#-fast-and-safe-decryption)
- [Keys and recovery](#-keys-and-recovery)
- [Scheduled encryption](#-scheduled-encryption)
- [Gmail and key packages](#-gmail-and-key-packages)
- [White cell and Tri-Cell](#-white-cell-and-tri-cell)
- [Ransomware and Controlled Folder Access](#-ransomware-and-controlled-folder-access)
- [Installation](#-installation)
- [Release information](#-release-information)
- [Security](#-security)
- [Contact](#-contact)

---

## ✨ Core features

- Encrypt one file or an entire folder into one `.dnq` package.
- Decrypt a `.dnq` file back to its original file or directory.
- Drag and drop files, folders or `.dnq` packages directly onto the app.
- Preserve directory structure and required relative metadata.
- Use password, optional keyfile and `DNQR-…` recovery key.
- Choose Balanced, Auto, Fast or Full encryption profiles.
- Stream large data through the Turbo engine with bounded RAM.
- Stream decryption and extraction without copying the full plaintext as an intermediate file.
- Optionally hide/randomize the original outer name.
- Vietnamese / English interface.
- Check keys, authentication and progress without blocking the UI.
- Detect light damage, repair parity and quarantine serious tampering.
- Open legacy packages from earlier generations.
- Run scheduled encryption through Windows Tasks.
- Send key packages through Gmail; encrypted data is never sent by email.
- Split and resume large jobs across repeated runs.

---

## 📂 Loading files, folders and drag-and-drop

You can provide data in several ways:

1. Choose a file with **File…**.
2. Choose a folder with **Folder…**.
3. Drag a file, folder or `.dnq` package into the source field.
4. Open `.dnq` from Windows Explorer or the context menu.

Large folders are processed as streams instead of loading the complete tree into RAM. If a run is interrupted, the scheduler or app keeps enough state for the next run to resume or rebuild according to its policy.

---

## 🖱️ Windows context menu

Release 12.5 supports direct actions from Windows Explorer:

| Action | File | Folder |
|---|---|---|
| **Quick encrypt (DNQ HyperCipher)** | Yes | Yes |
| **Full encrypt — configure password/options** | Yes | Yes |
| **Decrypt (DNQ HyperCipher)** | `.dnq` only | No |

![Context menu on a file](images/menu1.png)

![Context menu on a folder](images/menu.png)

The context menu opens the app and selects the target immediately. You can still review the source, destination, password/keyfile and profile before starting. If shell settings change, run the app as administrator and verify that `DNQ_HyperCipher.exe` is registered from the correct executable path.

---

## 🎯 Encryption profiles

| Profile | Priority | Best for |
|---|---|---|
| ⚖️ **Balanced** | Balance speed, size and key cost | Everyday use |
| 🧠 **Auto** | Select parameters from size/type | Users who do not want manual tuning |
| ⚡ **Fast** | Maximum throughput and short wait | Large files/folders, already-compressed data |
| 🏰 **Full** | Stronger Argon2id and denser parity | Sensitive data and long-term storage |

All profiles use the standard KDF/AEAD stack. Profiles change compression, frame, parity and Argon2id cost parameters; they do not bypass authentication or integrity checks.

---

## ⚡ Turbo engine

The DNQT Turbo engine processes packages through a streaming pipeline:

```text
Source -> pack metadata -> block compression -> split 1 MiB chunks
       -> ChaCha20-Poly1305 authentication -> AES-256-GCM authentication
       -> Tri-Cell/parity -> write .dnq
```

### Highlights

- No full-size temporary `.tar` or ciphertext copy.
- RAM stays bounded by block size rather than folder size.
- Zstandard is preferred when available, with zlib fallback.
- Uniform chunks make progress reporting and resume handling predictable.
- Blocks are authenticated while data is streamed.
- Final authentication completes before the real destination directory is accepted.
- Hard-to-compress data is handled without uncontrolled expansion.
- Temporary destination names are finalized only after successful verification.

### Capacity and compression

| Data | Compression level |
|---|---|
| `fast` | Prioritize speed |
| `balanced` | Balance speed and size |
| `max` | Prioritize size |

Real throughput depends on CPU, cache, compression type, core count and disk speed. The app should be benchmarked on the same machine, same files and same disk. HDD, network and slow USB storage can be the throughput bottleneck even if the engine is fast.

---

## 🔓 Fast and safe decryption

The 12.5 decryption flow is designed to:

- Read and authenticate one chunk at a time instead of loading the complete `.dnq` into RAM.
- Check the header, trailer and chunk state before extraction.
- Pipeline decompression, AEAD verification and disk writes.
- Keep a temporary output isolated and finalize the real directory name only after successful verification.
- Report wrong password/keyfile errors without false quarantine.
- Repair light damage within parity and show a warning.
- Quarantine serious tampering or missing data instead of silently decrypting suspicious input.

For the fastest decryption:

1. Extract to an SSD rather than slow network or USB storage.
2. Keep the complete `.dnq`; do not edit or open it while modifying storage.
3. Use **Fast** for already-compressed data; **Full** prioritizes security over throughput.
4. Use a local keyfile instead of a slow USB keyfile where practical.
5. Avoid multiple concurrent decrypt jobs on the same disk.

---

## 🔐 Keys and recovery

DNA HyperCipher supports three key components:

- **Password:** a secret chosen by the user.
- **Keyfile:** an optional random key file.
- **Recovery key `DNQR-…`:** shown once during encryption and should be stored separately.

Recommended practice:

- Do not store password, keyfile and `.dnq` together on the same disk or folder.
- Back up the recovery key offline.
- Delete the original only after opening the `.dnq` and confirming the data.
- If password, keyfile and recovery key are all lost, the content cannot be recovered.

---

## ⏰ Scheduled encryption

![Scheduled encryption window](images/screenshot-auto.png)

The scheduler supports:

- Cycles: 6 hours, 12 hours, 1–3 days, week, month, year or custom text.
- Fixed run time using `HH:MM`, for example `23:00`.
- Windows Tasks for exact-time execution while the app is closed.
- Periodic checks when the app is open.
- Multi-part packages that continue after a shutdown.
- Keeping 1 / 2 / 3 / all older encrypted copies.
- Remaining time, destination, full path and status display.
- Password, keyfile and recovery self-check before marking a run complete.

The schedule is anchored to the selected cycle and run time. When the time has passed, the app calculates the next occurrence instead of making an ambiguous immediate run.

---

## 📧 Gmail and key packages

A key package is a ZIP containing:

- The password, if stored.
- The keyfile.
- A `DNQR-…` recovery key.
- Recovery instructions.

Encrypted data is **never sent by email**. Key packages should use a separate channel or be stored away from `.dnq`.

For Gmail:

- Use a 16-character Gmail app password.
- Do not use the normal Gmail login password.
- Store the app password with Windows DPAPI.
- Follow Gmail account instructions for app-password setup.

---

## 🛡️ White cell and Tri-Cell

Integrity mechanisms combine detection, repair and quarantine:

| Situation | Result |
|---|---|
| Wrong password/keyfile | Error only; no quarantine |
| Light damage within parity | Self-repair and warning |
| Serious tampering or missing data | Quarantine |
| Quarantined package | Requires recovery key and confirmation |
| Hash or `.seal` mismatch | Alert or quarantine |
| Package deleted or fully overwritten | Restore from backup; parity cannot replace it |

Parity repairs light damage but does not increase password strength or replace backups.

---

## 🛡️ Ransomware and Controlled Folder Access

Ransomware usually does not break encryption. It overwrites or deletes files, or copies encrypted data and demands payment.

With a DNA HyperCipher `.dnq` package:

- Without password, keyfile and recovery key, original content cannot be read.
- Light damage may be repaired by Tri-Cell/parity.
- Serious damage or missing packages require an external copy.
- There is no “recover the original” mechanism for data removed entirely or fully overwritten.

### Enable Controlled Folder Access

1. Open **Windows Security**.
2. Select **Virus & threat protection** → **Ransomware protection**.
3. Turn on **Controlled folder access**.
4. Add folders containing `.dnq` or keys to **Protected folders**.
5. If the app is blocked: **Allow an app through Controlled folder access** → select `DNQ_HyperCipher.exe`.

Use the **3-2-1 backup model**: at least 3 copies, 2 storage types and 1 copy outside the computer.

---

## 📥 Installation

Download the release:

- Download the portable executable: [DNQ_HyperCipher.exe](DNQ_HyperCipher.exe)
- Run `DNQ_HyperCipher.exe` from the release directory.
- No separate Python runtime is required.
- No account, server or Internet connection is required.
- For a portable copy, keep configuration and package data in predictable locations and do not rename `.dnq` files while they are in use.

### Verify a release

The release directory provides:

- `release_ready/version.json`
- `release_ready/release_manifest.json`
- `release_ready/release_manifest.sig`

After download or copy:

1. Match the executable SHA-256 against the manifest.
2. Confirm `latest_version` is 12.5.
3. Do not run the file if the hash or release signature is invalid.

PowerShell:

```powershell
Get-FileHash .\DNQ_HyperCipher.exe -Algorithm SHA256
```

---

## 📦 Release information

| Item | Value |
|---|---|
| Application | DNQ_HyperCipher |
| Version | 12.5 |
| Release date | 2026-12-23 |
| Main file | `DNQ_HyperCipher.exe` |
| Size | 36,326,111 bytes (≈34.64 MiB) |
| SHA-256 | `1ccf598e4df365df20801a0b897dead8b77f0b4b1f3c1fafd2a06763f7e22c34` |

The authoritative release metadata is `release_ready/release_manifest.json`.

---

## 🧱 Architecture

```text
Cryptographic strength = Argon2id + ChaCha20-Poly1305 + AES-256-GCM + HMAC
Integrity              = Tri-Cell + parity + hash + .seal
Identity               = optional DNA/HelixStream in supported builds
Interaction            = desktop app + Windows shell + Task scheduler
```

```mermaid
flowchart TD
    A["File / folder"] --> B["Check keys"]
    B --> C["Pack metadata"]
    C --> D["Block compression"]
    D --> E["ChaCha20-Poly1305"]
    E --> F["AES-256-GCM"]
    F --> G["Parity + .seal"]
    G --> H[".dnq"]
    H --> I["White cell hash check"]
    I -->|"mismatch / tampering"| J["Quarantine"]
```

---

## 🔐 Security

- Security depends on a strong password, separate keyfile and separate recovery key.
- Never send password/keyfile/recovery key through the same channel as `.dnq`.
- Outer names can be hidden, but other metadata may still reveal information; this is not absolute anonymity.
- Tri-Cell/parity detects and repairs light damage; it does not replace Argon2id, AEAD or backup.
- Do not delete originals unless the user confirms; encryption does not automatically replace source data.
- Any benchmark in the documentation must be interpreted with the same machine/disk/configuration.

---

## 🔧 Contact

- **Author:** Thái Thông
- **Email:** [ThaiThongSJ@gmail.com](mailto:ThaiThongSJ@gmail.com)
- **Vietcombank:** `9898661918`
- **Account name:** NGUYỄN NGỌC THÁI THÔNG

---

**Thank you for using DNA HyperCipher!**  
Your data, on your machine, under your control.
