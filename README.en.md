# 🧬 DNA HYPER CIPHER

<div align="center">

**Encrypt files and folders locally — no account, no server, no Internet dependency**

![Version](https://img.shields.io/badge/Version-12.6-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Engine](https://img.shields.io/badge/Engine-DNQT%20v24-green?style=for-the-badge)
![AEAD](https://img.shields.io/badge/AEAD-ChaCha20--Poly1305%20%2B%20AES--256--GCM-purple?style=for-the-badge)
![Offline](https://img.shields.io/badge/Encryption-Local-orange?style=for-the-badge)

**🌐 [Tiếng Việt](README.md)** ·
[⬇️ Download DNQ_HyperCipher.exe](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t) ·
[📦 GitHub](https://github.com/kcydvn-a11y/DNQ_HyperCipher) ·
[🔐 Hardware key](HARDWARE_KEY.md) ·
[🧱 Format](docs/FORMAT.md)

</div>

---

## ✨ Features verified in 12.6

- Encrypt one file or an entire folder into a `.dnq` package.
- Decrypt `.dnq` files and open DNQT v22/v23/v24 plus recognized legacy formats.
- No account, server or activation is required for encryption/decryption.
- Data is not sent to the Internet. Update checks fetch metadata only and do not transfer encrypted files.
- Vietnamese / English UI with font sizing and dark theme.
- Password, selected/generated keyfile and `DNQR-…` recovery key support.
- Optional FIDO2/hardware security key support.
- Create a key ZIP containing password, keyfile, recovery key and opening instructions.
- Key ZIPs can use WinZip AES-256; encrypted data is never attached to Gmail.
- Windows Explorer context menu for quick encrypt, Full encrypt and `.dnq` decrypt.
- Drag and drop one file or folder into the window; dropping does not start an operation automatically.
- Change password/keyfile in GUI or CLI without decrypting/re-encrypting the payload.
- Copy passwords manually; clear the current clipboard after 60 seconds if it still contains the password.
- Scheduled folder encryption, Windows Tasks, Gmail delivery, resumable jobs and multi-part packages.
- Retain 1, 2, 3 or all older encrypted copies.

---

## 🖱️ Windows context menu

DNQ installs shell entries under `HKCU`; Administrator privileges are not required.

| Action | File | Folder | `.dnq` |
|---|:---:|:---:|:---:|
| Quick encrypt | Yes | Yes | No |
| Full encrypt – choose password in app | Yes | Yes | No |
| Decrypt | No | No | Yes |

- Multiple selected files are queued in `~/.dnq92/queue`.
- One worker processes queue items sequentially.
- Unexpected errors go to `~/.dnq92/shell.log` and a visible dialog.
- Disable with `"shell_menu": false` in `~/.dnq92/settings.json`.
- Uninstall with `python dnq_shell.py uninstall`.

---

## ⚡ DNQT v24 / Turbo engine

DNQT v24 streams data and does not create a full-size temporary TAR or ciphertext copy.

```mermaid
flowchart TD
    A["File or folder"] --> B["Streaming TAR / FileSource"]
    B --> C["4 MiB compression blocks"]
    C --> D["1 MiB data chunks"]
    D --> E["AONT v24"]
    E --> F["HelixStream"]
    F --> G["ChaCha20-Poly1305"]
    G --> H["AES-256-GCM"]
    H --> I["Tri-Cell + parity"]
    I --> J["PQ Cell"]
    J --> K[".dnq package"]
```

### Processing

- Files are streamed directly.
- Folders are TARed straight into the engine queue; no temporary full TAR file is written.
- 4 MiB compression blocks.
- 16 KiB sample probing for incompressible data.
- 1 MiB encryption chunks.
- `fast` uses zlib-1, `balanced` uses zstd-3 or zlib-6, `max` uses LZMA-6.
- If compression is insufficient, RAW frames preserve data instead of uncontrolled expansion.
- Blocks run on a bounded worker queue and results are emitted in order.

### No advertising benchmarks

Real throughput depends on CPU, RAM, compression, disk/USB/network speed and system load. README no longer presents old MB/s figures as guarantees.

---

## 🎯 Encryption profiles

| Profile | Code parameters | Use |
|---|---|---|
| **Balanced / Qi** | DNQT, folder parity 32, HelixStream, all six layers | Everyday default |
| **Auto** | Adaptive frame selection | Let the app choose |
| **Fast** | Throughput-oriented, default `quick` verification | Large files/folders |
| **Full** | Argon2id 4 passes/256 MiB, folder parity 8, default `full` verification | Sensitive data |

Profiles change frame/parity and key cost, not AEAD integrity or the full security pipeline.

### Verification after encryption

`verify_after_encrypt` supports:

- `full`: reread and authenticate payload, including the final authentication check.
- `quick`: check header/key slots and structure/trailer without scanning all payload.
- `none`: skip the reread.

Fast defaults to `quick`; Balanced/Auto/Full default to `full`. Override with `~/.dnq92/settings.json`.

---

## 🧱 Six real protection layers in DNQT

1. **Argon2id**: password/keyfile key derivation; Balanced uses 3 passes/128 MiB, Full uses 4 passes/256 MiB.
2. **ChaCha20-Poly1305**: authenticated encryption with an independent key.
3. **AES-256-GCM**: second AEAD layer; nonce uses File ID and chunk index.
4. **HelixStream + AONT v24**: outer keyed shell and per-chunk All-or-Nothing Transform.
5. **Tri-Cell + parity + Guardian**: damage detection, XOR parity repair and mirrored header/trailer plus HMAC Guardian.
6. **PQ Cell**: X25519 + ML-KEM-768 bind the data key through a shared secret; it does not make weak passwords strong.

`dnq_turbo.layers()` lists the protection layers present in a file. v22 has no AONT/PQ tail, v23 has PQ tail, and v24 has both AONT and PQ tail.

---

## 🔐 FIDO2 / YubiKey hardware factor

This optional factor is **off by default**.

### It is not a normal USB drive

A dedicated FIDO2 key with `hmac-secret/PRF` support is required. A normal USB storage stick cannot produce the FIDO2 secret and does not replace keyfile/hardware-key usage.

### How it works

- Enrollment creates a credential ID and salt.
- The key returns PRF/hmac-secret.
- A 32-byte secret never leaves the authenticator.
- HKDF-SHA512 derives a hardware secret, then it is mixed into the effective keyfile before Argon2id.
- The `DNQR-…` recovery key also requires the same hardware factor.
- A protected file is named `*.hw.dnq`.
- Password/keyfile or recovery key alone cannot open the file after hardware protection is enabled.

> ⚠️ Losing the hardware key for a `.hw.dnq` file means the file cannot be opened; recovery key alone is not enough.

### FIDO/phone

- USB/NFC or hybrid/QR requires Windows, WebAuthn and the phone/platform to support PRF/hmac-secret.
- This build does not assume phone/passkey support unless the platform reaches that flow.
- The app returns a clear error if the key is missing or unsupported.

See [HARDWARE_KEY.md](HARDWARE_KEY.md).

---

## 🔄 Change password / keyfile

Password/keyfile rewrapping supports DNQT v22/v23/v24:

1. Select a `.dnq` file.
2. Enter the current password.
3. Select the current keyfile if the file uses one.
4. Press **CHANGE PASSWORD/KEYFILE**.
5. Enter a new password of at least 12 characters.
6. Choose a new keyfile or leave it blank to keep the old keyfile.

DNQ fully verifies the file before changing key slots. It preserves encrypted data and the recovery slot; for FIDO2 files, the hardware factor remains bound. Temporary free space roughly equal to the file size is required.

CLI:

```powershell
python core\dnq_cli.py rewrap <file.dnq> [--old-keyfile <file>] [--new-keyfile <file>]
```

The recovery key cannot replace the current password for rewrapping.

---

## ⏰ Scheduled encryption + Gmail

The scheduler supports:

- Cycles: 6 hours, 12 hours, 1–3 days, week, month, year or custom interval text.
- Fixed run time using `HH:MM`, for example `23:00`.
- Windows Tasks for exact-time execution and a 5-minute task grid for resuming interrupted jobs.
- A source snapshot before splitting work.
- About 32 GiB per scheduled part.
- New/changed source files are deferred to the next cycle.
- Multi-part packages resume after reboot or interruption.
- One shared recovery code for a multi-part encrypted job.
- Store keys locally, email them through Gmail or use both.
- 16-character Gmail app password.
- Gmail app password stored with Windows DPAPI.
- Keep 1/2/3/all older encrypted copies.
- Point the save folder at Google Drive/OneDrive/Dropbox/USB for an off-host copy.

Gmail receives only key ZIP data. Encrypted source data is not attached.

---

## 🧱 Format and metadata

### DNQX

New DNQ v12 files begin with wrapper `DNQX`, followed by the DNQT v24 magic.

- Original name, file/folder type and original length stay in encrypted metadata.
- Regular files receive random padding to the next 64 KiB boundary.
- Maximum padding is under 64 KiB; exact multiples receive no extra padding.
- Padding does not completely conceal size or compression characteristics.
- Folders are not padded because TAR size varies.
- Regular files use parity 1/64; folders default to 1/32.

### DNQW

Hardware-key files begin with `DNQW` and a DNQHW1 descriptor before DNQT.

### Legacy

- DNQT v22/v23/v24 are recognized.
- Old DNQA metadata wrappers are supported.
- Legacy files are not converted in place.
- `tests/golden_v22.dnq` and `tests/golden_v23.dnq` are required compatibility fixtures.

---

## 🛡️ Tri-Cell, quarantine and integrity

| Situation | Result |
|---|---|
| Wrong password/keyfile | Error only; no false quarantine |
| Light damage within parity | Repair and continue verification |
| Missing data or serious tampering | Quarantine |
| Quarantined file | Recovery requires confirmation before opening |
| Hash/seal mismatch | Alert or quarantine |
| File deleted or fully overwritten | Requires an external backup; parity cannot replace it |

Tri-Cell and parity detect, repair light damage or quarantine suspicious packages. They do not strengthen passwords, replace backup or restore deleted source blocks.

---

## 🧯 Ransomware and Controlled Folder Access

Ransomware can overwrite or delete `.dnq`, keyfiles or backups even if it cannot break the encryption.

Recommended practice:

1. Encrypt first.
2. Keep `.dnq`, keyfile and recovery in separate places.
3. Use 3-2-1 backups.
4. Enable Windows Controlled Folder Access.
5. If DNQ is blocked, allow `DNQ_HyperCipher.exe` through the Windows Security setting.

Windows:

1. Open **Windows Security** → **Virus & threat protection**.
2. Open **Ransomware protection**.
3. Turn on **Controlled folder access**.
4. Add `.dnq`, key and output folders if needed.
5. Use **Allow an app through Controlled folder access** for DNQ.

---

## 📥 Installation & build

### Run the release

Download [DNQ_HyperCipher.exe](https://drive.usercontent.google.com/download?id=1VPBL7JFdhJRiGPGkrM0Nq6xmwCa9XPuy&export=download&confirm=t).

Windows 10/11 can run the packaged executable directly. No account is required for encrypt/decrypt operations.

### Build from source

```powershell
cd D:\MH\DNQ_v12.7\DNQ_v12.6\DNQ_build
.\build.bat
```

The build creates a venv, verifies imports and encryption/decryption, creates a PyInstaller one-file EXE, runs self-test and signs release metadata with Ed25519.

Results:

```text
DNQ_build\dist\DNQ_HyperCipher.exe
DNQ_build\dist\selftest.log
DNQ_build\release_ready\version.json
DNQ_build\release_ready\release_manifest.json
DNQ_build\release_ready\release_manifest.sig
```

### Test

```powershell
python tests\dnq_tests.py
python tests\test_tri_cell.py
python tests\test_update.py
python tests\test_release_signing.py
python tests\test_large_file_streaming.py
python tests\test_helix_bach.py
python tests\test_hwkey.py
python tests\test_shell_progress.py
```

Format details: [docs/FORMAT.md](docs/FORMAT.md).
Hardware details: [HARDWARE_KEY.md](HARDWARE_KEY.md).

---

## 🔄 Release updates

- The app checks `version.json`, `release_manifest.json` and `release_manifest.sig` in the background.
- Metadata is accepted only when `app_id` is correct and version is newer.
- Download URL is accepted only for the DNQ GitHub release path or the expected Google Drive pattern.
- Release manifest is Ed25519-signed and binds the version JSON hash.
- Manifest binds SHA-256 and size for every EXE/ZIP artifact.
- The app opens the download page after confirmation; it does not download or execute the EXE.

The signing private key stays at `release_keys/release_ed25519.key` and must not be uploaded.

---

## 🔐 Security notes

- Strong passwords are required; UI strength estimates are approximate and do not replace random long passwords.
- Keyfile material is mixed with password derivation; keep `.dnq` and keyfile separate.
- PQ Cell does not turn a weak password into a strong password.
- HelixStream does not replace ChaCha20-Poly1305 or AES-256-GCM.
- Tri-Cell/parity do not replace AEAD or backup.
- Python/Windows cannot guarantee physical zeroization; DNQ removes secret worker references and provides a 60-second clipboard clearing behavior.
- Losing password, keyfile and recovery key together means the data cannot be recovered.
- Losing the FIDO2 key for a `.hw.dnq` file means no independent recovery path remains.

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
