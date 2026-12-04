# EduLedger — Release Record: v0.1.0

**Release:** EduLedger 0.1.0 — published in the (private) EduLedger-System repository, release tag `v0.1.0`
**Release date:** first published 2026-12-02; artifacts superseded 2026-12-04 (see §3)
**Contents of the release:** the two Windows application artifacts only. No installer or portable executable is stored in git source history — binaries live only in GitHub releases.

---

## 1. Current release assets (as replaced 2026-12-04)

These are the artifacts currently attached to release `v0.1.0`. They were rebuilt from commit `301ba5e` and **supersede the 2026-12-02/03 artifacts** so that the download includes the account-identity fix. Sizes and SHA-256 hashes as published in the release body:

| Asset | Size (bytes) | SHA-256 |
|---|---|---|
| `EduLedger-Setup-0.1.0.exe` | 93,723,733 | `66feec671e296a358ef9165c8ea99298e025e44d937728b363f29711b863dec0` |
| `EduLedger-Portable-0.1.0.exe` | 84,794,812 | `9b83a800da3db6853c8afa8904cd4a0d7bce28a68da52c5bc6be1b83405ca03b` |
| `EduLedger-Setup-0.1.0.exe.blockmap` | 99,214 | `02f89445d78ee3804268dd866e3ea73dd902e99c5260f7bf29a98da15937e27a` |

## 2. Build and packaging facts

| Item | Value |
|---|---|
| Build command | `electron-builder --win --config electron-builder.production.json` (output directory overridden per build so prior artifacts are never overwritten) |
| Targets | NSIS Setup EXE + portable EXE, x64 |
| Code signing | None (unsigned; hash verification is the integrity mechanism) |
| Electron | 33.4.11 |
| better-sqlite3 | 12.11.1 (pinned; ABI-compatible with Electron 33) |
| Application version | 0.1.0 (`package.json`) |

## 3. Artifact history (all preserved by hash, never overwritten)

| Build | Date | Output directory | Setup SHA-256 (first 8) | Notes |
|---|---|---|---|---|
| Initial release build | 2026-12-02 | `release-final\` | `0C37BECF…` | Single-actor seed fix included; 70/70 release checks |
| Stage A–C corrections build | 2026-12-03 | `release-stagea-final\` | `B5D81CC8…` | Backup/restore, Activity Log, CSV export, donations search, global search, Reports honesty, BaseScan link |
| **Account-identity fix (current)** | 2026-12-04 | `release-accountfix\` | `66feec67…` | DB-driven sidebar/topbar identity + Settings rename; **these are the assets on release `v0.1.0` now** |

Release-body hashes were re-verified after each upload (and again after a partial-upload failure required asset replacement — both EXEs were confirmed present before the release body was edited).

## 4. Verification performed for the current assets

- Packaged `app.asar` verified **byte-identical to the pushed source tree** (commit `301ba5e`) before upload.
- Packaged smoke test: database open (disposable path) + `getAccount()`/`saveAccount()` behave correctly inside the packaged build.
- Real-renderer regression `test-stage-a-controls.js`: 53/0.
- Output directories separated per release; the two earlier released artifact sets remain byte-intact in their own directories, guarded by their recorded hashes.
- Repository-wide secret scan before push; wallet file, `.env`, and production database are excluded from the repository and are **not** in the application package.

## 5. Installer behaviour facts (useful for deployment day)

- The NSIS installer writes the program to the standard Windows location and creates a Start Menu entry; **uninstalling removes the program but keeps user data** at `%APPDATA%\EduLedger\eduledger.db`.
- First run on a fresh computer creates the database, applies schema v2, seeds the single acting account, and lands on the Dashboard with empty-state guidance.
- The portable EXE requires no installation; it behaves identically against the same `%APPDATA%` database location.
