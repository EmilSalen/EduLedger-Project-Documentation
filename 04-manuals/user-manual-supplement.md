# EduLedger User Manual — Supplement (v1.1 additions to the approved v1.0 manual)

**Date:** 2026-12-04
**Applies to:** EduLedger 0.1.0 (release build, Electron 33.4.11 + SQLite + Base Sepolia)
**Relationship to the original:** [EduLedger-User-Manual.docx](EduLedger-User-Manual.docx) (v1.0) remains the approved manual. This supplement records, honestly, the places where the shipping 0.1.0 application differs from what the v1.0 manual describes. The original was written at the MySQL design stage, before the application was migrated to SQLite. Nothing in the original has been rewritten; read this supplement alongside it.

---

## 1. Database: SQLite replaces MySQL

The largest change. v1.0 says the application uses a MySQL database service; the shipping application does not.

| v1.0 manual says | Shipping 0.1.0 application |
|---|---|
| "MySQL database service" listed under System Requirements | **Remove this line.** No database service is installed, started, or configured. Storage is an embedded SQLite file. |
| "Check whether the MySQL service is running" (Troubleshooting) | There is no service to check. Data lives at `%APPDATA%\EduLedger\eduledger.db` (plus `-wal` and `-shm` helper files). The application creates and maintains it automatically. |
| Database credentials and host/port configuration | Not applicable. There are no database credentials. |

Everything else in the manual — donors, donations, inventory, beneficiaries, distributions, the approval workflow, batches, hashing — behaves as described.

## 2. Starting the application: no login screen

v1.0 section 3.1 says "If a login screen is displayed, enter the authorized account credentials." The shipping application has **no login screen**. It is designed for a single authorised school administrator, and it opens directly on the Dashboard.

The identity shown in the sidebar and topbar is the account stored in the application's database. It can be renamed (Settings → Account, or the topbar profile button); the username, role, and underlying credential row are fixed. Protect the computer itself with the Windows account — that is the access control.

## 3. Additional pages not present when v1.0 was written

The v1.0 main-feature table omits three page modules that exist in 0.1.0:

| Route | Purpose |
|---|---|
| `#/reports` | Reports computed honestly from the database (no placeholder charts or fake metrics). |
| `#/settings` | Organisation profile, appearance, database info, **database backup & restore**, **CSV export**, **account**, blockchain settings, sharing. |
| `#/activity-log` | Read-only view of the in-app event/audit log. |

The topbar also has **global search** across donors, donations, inventory items, beneficiaries, and distributions.

## 4. Backup and restore is built in

v1.0 section 13 says "Maintain appropriate database backups" without saying how. In 0.1.0 this is built into the application:

- Settings → Database backup & restore writes a verified SQLite file copy through native Windows save/open dialogs.
- Restore shows an in-app confirmation dialog (path, size, integrity check, schema version, table count) before overwriting anything.
- Before a restore overwrites the live database, the application keeps the pre-restore database file alongside, so the previous state is recoverable.

The Administrator Manual's `mysqldump` instructions are superseded; see the [administrator-manual-supplement](administrator-manual-supplement.md).

## 5. CSV export

Settings → Export CSV produces donor / donation / inventory / beneficiary / distribution files through the main process. Values are guarded against spreadsheet formula injection. This is the supported way to take data into Excel; do not open the raw database file with external tools while the application is running.

## 6. Blockchain workflow: verified behaviour in 0.1.0

The v1.0 description of the workflow (chapter 10) is accurate in structure: approve → event → hash → batch → Merkle root → anchor → confirm → verify. Shipping-specific facts to know:

- **Batch statuses** are exactly: `pending → anchored → confirmed`. Verify is always a local recompute; Anchor requires explicit authorisation and passes a preflight check (network reachable, chain id, contract code, wallet, funds) before a transaction is allowed; Confirm writes the receipt into `anchor_transactions`.
- **The wallet is configured, not popup-driven.** The v1.0 bullet "Follow the wallet authorization process … Review the blockchain transaction details in the wallet" describes a browser-wallet popup. In the desktop application the signing wallet is configured as operational infrastructure; the explicit authorisation step is the **Anchor** control in the app after reviewing the batch's root and event information. There is no separate wallet window to approve.
- **The Batch detail page shows a "View on BaseScan" link** to `https://sepolia.basescan.org/tx/<tx_hash>` for any anchored batch.
- Approved/confirmed events carry a **privacy-filtered snapshot**: personal fields stay in the local database; only hashes and Merkle roots go on-chain.

## 7. Corrections to Troubleshooting (chapter 12)

| v1.0 row | Correction for 0.1.0 |
|---|---|
| "Database connection unavailable — check whether the MySQL service is running" | Obsolete. There is no MySQL service. If records will not save, close and reopen the application; if it persists, use Settings → Database backup & restore to keep a copy and report the problem. |
| "Wallet does not connect — check the wallet extension" | There is no wallet extension. Anchoring needs internet connectivity and the configured wallet with testnet funds; the preflight check reports exactly what is missing before any transaction is attempted. |

Add these 0.1.0 rows:

- **Application window is blank** — close and reopen. (A router error card was added in 0.1.0 precisely so that a page failure shows a visible error instead of a blank window.)
- **Need to move data to another computer** — use Settings → Database backup & restore, not a copy of the program folder.

## 8. Corrections to Security and Best Practices (chapter 13)

- "Keep login credentials confidential" → there are no login credentials; protect the **Windows account** on the school computer.
- "Maintain appropriate database backups" → use the built-in Settings → Database backup & restore; keep backup copies on removable storage or a second location.

## 9. Unchanged facts worth repeating

The v1.0 manual's honesty in chapter 14 (System Limitations) still holds exactly:

- Base Sepolia is a test network, not mainnet.
- Approving a donation or completing a distribution does **not** automatically anchor anything; anchoring is a separate, explicit step.
- Donor registration alone does not create a blockchain event.
- A matching Merkle root proves the records are unchanged since anchoring; it does not prove the originally entered information was truthful.
- Only hashes and Merkle roots go on-chain; personal data stays in the local database.
