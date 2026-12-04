# EduLedger Administrator Manual — Supplement (v1.1 additions to the approved v1.0 manual)

**Date:** 2026-12-04
**Applies to:** EduLedger 0.1.0 (release build, Electron 33.4.11 + SQLite + Base Sepolia)
**Relationship to the original:** [EduLedger-Administrator-Manual.docx](EduLedger-Administrator-Manual.docx) (v1.0) remains the approved manual. This supplement records the places where the shipping 0.1.0 application differs from what the v1.0 manual describes. The original was written at the MySQL design stage. Nothing in the original has been rewritten; read this supplement alongside it.

---

## 1. Database administration: SQLite replaces MySQL

The v1.0 manual's chapter 5 (Database Administration) assumes a MySQL server with credentials, host/port configuration, and MySQL Workbench. The shipping application uses an **embedded SQLite** database instead. The whole "is the MySQL service running" failure mode has been removed by design.

What an administrator actually needs to know:

| Item | Fact |
|---|---|
| Database file | `%APPDATA%\EduLedger\eduledger.db` (+ `eduledger.db-wal`, `eduledger.db-shm` helper files) |
| Storage engine | SQLite via better-sqlite3 (pinned to 12.11.1) |
| Credentials | None. There is nothing to configure or leak. |
| Schema version | 2 (`PRAGMA user_version`); boot-time migration v0 → v1 → v2 is automatic |
| Tables | 18, including users, donors, donations, donations_items, inventory, beneficiaries, children, enrollments, consent records, distributions, distribution_items, events, snapshots, batches, batch_items, anchor_transactions, settings, and activity-log support |
| Money | Stored as INTEGER minor units (centavos); never floating point |
| Concurrency seed | On every open, `ensureSingleActor()` guarantees the acting account row exists (idempotent, concurrency-tested) |

Superseded v1.0 items: 5.1 Database Connectivity (no service/credentials exist), 5.2 MySQL Workbench inspection (replace "MySQL Workbench" with any SQLite viewer, read-only, and only while the app is closed), and the "check username and password configuration" steps.

## 2. Backup and restore (chapter 9) — now built into the application

v1.0's `mysqldump` instructions no longer apply. Backup/restore is built into Settings:

- **Backup:** Settings → Database backup & restore → save the database through the native Windows save dialog. The result is an ordinary, verified SQLite file — copyable to removable storage.
- **Restore:** choose a backup through the native open dialog. The application then shows an in-app confirmation (path, size, integrity check, schema version, table count) before overwriting. The pre-restore live database is kept alongside as a safety copy.
- **Recommended schedule:** unchanged in spirit from v1.0 — daily during active use, before application updates, before major maintenance. Now it takes one in-app action instead of a command line.
- **Blockchain reconciliation after restore (v1.0 §9.4):** still valid and important. A restore does not reverse transactions already submitted to Base Sepolia; after restoring, check batch statuses against `https://sepolia.basescan.org/` before anchoring anything new, to avoid duplicate anchoring.

## 3. User and access management (chapter 6) — the single-actor model

The shipping application implements a **single-actor** design for the one authorised school administrator:

- The `users` table has one active row (id 1, username `single-actor`, role `admin`), which seeds itself if missing.
- The displayed identity (sidebar/topbar) comes from the database and can be renamed via Settings → Account or the topbar profile button; the username, role, and credential row are fixed.
- **Every state-changing operation is stamped with the acting user id by the main process** (not the renderer) — the UI cannot attribute a write to anyone else.
- There is no multi-user login, no role picker, and no account-administration screen to remove users. Access control is the Windows account on the school computer.
- v1.0 §6's note "if the application supports account administration" is now answered definitively: it does not, by design.

## 4. System architecture (chapter 3) — corrections

| v1.0 component | Shipping reality |
|---|---|
| "MySQL — stores operational records" | **SQLite (embedded)** — same role, zero configuration |
| "JavaScript Backend — application logic and database operations" | Electron **main process**: a services layer (one module per domain: donors, donations, inventory, beneficiaries, distributions, categories, dashboard, reports, events, event-catalogue, hashing, anchoring, anchor-data, anchor-workflows, backup-workflows, csv-export, money, ph-date), an IPC registry of 59 allowlisted channels, and a blockchain layer (provider, preflight, anchor, wallet-store) |
| "Electron — desktop application interface" | Electron **renderer process**: plain HTML/CSS/JS ES modules (no framework, no bundler), hash router, typed data layer, pages for dashboard, donors, donations, inventory, beneficiaries, distributions, reports, blockchain, settings, activity log |
| Safety properties | `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`; the renderer can invoke only the 59 channel names enumerated in the preload allowlist |

Add to §3.1 data flow: every write is stamped with the acting user id by the main process; eligible events store a SHA-256 hash over a **privacy-filtered snapshot**, so personal fields never have to be revealed in verification.

## 5. Blockchain administration (chapter 8) — notes for 0.1.0

§8.1–8.5 of the v1.0 manual are structurally accurate. Shipping-specific facts:

- The configured network is **Base Sepolia**, contract `EduLedgerAnchor` (existing deployment preserved; address and wallet are project credentials kept outside the source repository and never packaged).
- **Anchor runs a preflight check first**: network reachable, chain id matches, contract code present, wallet present, funds available. Missing items are reported before any transaction is attempted.
- Pipeline states per batch: `pending → anchored → confirmed`. Verify is always a local recompute ("Verify Batch" in v1.0 §8.3 = the app's Verify control); Confirm matches the transaction receipt and writes it to `anchor_transactions`.
- The Batch detail page exposes a **"View on BaseScan"** link to `https://sepolia.basescan.org/tx/<tx_hash>`.
- §8.5 (failed transactions) guidance holds: do not re-anchor blindly; check the explorer, the batch's status, and wallet funds first.

## 6. Application updates (chapter 4.3) — verified practice from this project

The v1.0 update checklist is realistic. What was actually done on this project, as a worked example:

1. Database backup (built-in, Settings).
2. Build installers with `electron-builder --win --config electron-builder.production.json` into a **separate output directory per release** so prior artifacts are never overwritten.
3. Verify SHA-256 hashes of the produced Setup/portable EXEs.
4. Upgrade-test on a disposable copy of the database (the boot-time migration chain v0→v1→v2 has its own regression suite).
5. Smoke-test the packaged build (database open, dashboard load, the specific fixes under test).
6. Only then distribute, with hashes published alongside the artifacts.

## 7. Maintenance and troubleshooting chapters — quick corrections

- §11 row "MySQL connection fails — check MySQL service and connection settings" → obsolete; there is no service. Substitute: "Database errors on open — close the app, keep a backup copy of the `.db` file, report the problem."
- §11 row "Wallet connection fails — check wallet configuration and network selection" → no wallet extension exists; anchor preflight reports what is missing (connectivity, chain id, contract, wallet, funds).
- §12 maintenance list is otherwise directly usable, with backups done in-app.

## 8. What did not change

The v1.0 manual's security posture is unchanged and worth repeating: never disclose wallet private keys or recovery phrases; restrict access to the computer; keep backups secure; do not publish confidential beneficiary information; review blockchain transactions before authorising them; report suspected security incidents.
