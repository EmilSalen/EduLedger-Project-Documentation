# EduLedger — System Design and Architecture

**Document version:** 1.0 (2026-12-04)
**Scope:** the system as actually implemented and verified in release 0.1.0
**Basis:** application source (`EduLedger-System` repository, commit `301ba5e`), packaged-build
verifications, and the deployment readiness review of 2026-12-02

---

## 1. System overview

EduLedger is a Windows desktop application for a single school to manage donations, inventory,
beneficiaries, and distributions, with a cryptographic verification layer that makes selected
activity history tamper-evident.

Two connected parts:

1. **Donation management** — operational records (donors, donations, inventory, beneficiaries,
   distributions) stored in a local embedded database.
2. **Blockchain verification** — eligible activity events are hashed (SHA-256), grouped into
   Merkle batches, and the batch Merkle roots are anchored to the Base Sepolia test network
   through a deployed smart contract.

The design principle is data minimisation on-chain: the blockchain stores only Merkle roots and
transaction hashes; all personal and operational detail stays in the local database.

---

## 2. Technology stack

| Layer | Technology | Version | Role |
|---|---|---|---|
| Desktop shell | Electron | 33.4.11 | Window, menu, file dialogs, IPC |
| Renderer | Plain HTML/CSS/JS (ES modules) | — | The entire UI; no framework, no bundler |
| Database | SQLite via better-sqlite3 | 12.11.1 (pinned) | Embedded local storage at `%APPDATA%\EduLedger\eduledger.db` |
| Cryptography | Node.js `crypto` (SHA-256) | — | Event hashing, Merkle tree construction |
| Blockchain client | ethers.js | 6.x | Read provider, contract calls, raw transaction submission |
| Smart contract | Solidity (`EduLedgerAnchor`) | — | Stores Merkle roots on Base Sepolia |
| Installer | electron-builder (NSIS + portable) | 26.18.0 | Windows packaging, code-signing-free |

Why better-sqlite3 is pinned to 12.11.1: 13.x builds crash against Electron 33's ABI; 12.11.1 has
a prebuilt binary for Electron ABI 130 and is verified loading inside the packaged app.

Why SQLite replaced the originally planned MySQL server: the application is deployed on school
computers with no database administrator. An embedded, zero-configuration, single-file database
removes the entire "is the MySQL service running" failure mode, and backups become copying one
file, which the app now does itself (Settings → Database backup & restore).

---

## 3. Process architecture

Electron's two-process model, with a strict IPC allowlist:

```
┌────────────────────────────────────────────────────────────────┐
│ MAIN PROCESS (src/main)                                        │
│   main.js          window creation, lifecycle                  │
│   preload.js       contextBridge exposing ONLY the 59 allowed  │
│                    channel names (READS + WRITES dictionaries) │
│   ipc/register.js  ipcMain.handle for each allowed channel     │
│   database/        openDatabase(), schema bootstrap, v0→v1→v2  │
│                    migrations, ensureSingleActor seed          │
│   services/        business logic, one module per domain:      │
│                    donors, donations, inventory, beneficiaries,│
│                    distributions, categoriess, dashboard,      │
│                    reports, events, event-catalogue, hashing,  │
│                    anchoring, anchor-data, anchor-workflows,   │
│                    backup-workflows, csv-export, money, ph-date│
│   blockchain/      provider, wallet-store, preflight, anchor,  │
│                    artifacts (contract ABI)                    │
└──────────────────────────┬─────────────────────────────────────┘
                           │ contextBridge.invoke (channel allowlist)
┌──────────────────────────▼─────────────────────────────────────┐
│ RENDERER PROCESS (src/renderer)                                │
│   index.html   app shell, CSP, sidebar/topbar                  │
│   js/app.js    boot, routing registration, identity loading    │
│   js/router.js hash router (#/dashboard, #/donors, …)          │
│   js/data/api.js  typed data layer over the IPC bridge         │
│   js/pages/    dashboard, donors, donations, inventory,        │
│                beneficiaries, distributions, reports,          │
│                blockchain, settings, activity-log              │
│   js/components/ui.js  cards, tables, modals, toasts, badges   │
└────────────────────────────────────────────────────────────────┘
```

Security properties, as built:

- `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true` on the window.
- The renderer can only invoke the 59 channel names enumerated in the preload `CHANNELS` array;
  anything else is rejected by Electron itself.
- State-changing channels (`WRITES`) are separate from read channels (`READS`) in `ipc/register.js`,
  and every write is stamped with the acting user id by the main process, not the renderer.

---

## 4. Database design (SQLite, schema version 2)

Single database file, schema-managed by `src/main/database/index.js`:

- `SCHEMA_VERSION = 2`; `PRAGMA user_version` drives boot-time migration (`v0 → v1 → v2` as needed).
- `database/schema-sqlite.sql` contains the full DDL (18 tables + triggering logic).
- All monetary values are stored as integer minor units (centavos) — no floating-point money.
- Timestamps are Philippine-time aware (`services/ph-date.js`).

Core entities (the operational domains):

```
users ─────────────┐ single-actor account row (id 1) seeds itself on open
donors             │
donations ─────────┤ donation belongs to donor; approval stamps status
inventory          │ physical stock; quantity moves in on eligible donations,
                   │ out on completed distributions
beneficiaries      │ children/groups; enrollments under children records
distributions ─────┘ belong to beneficiary; completion is the eligible blockchain event
```

Blockchain-domain entities:

```
events          one row per eligible activity (donation approved / distribution completed)
                carries event_type, SHA-256 event_hash, and a privacy-filtered JSON snapshot
batches         groups of events with the computed merkle_root, event_count, status
                (pending → anchored → confirmed)
anchor_transactions  tx_hash, block_number, contract_address for each anchored batch
```

Integrity mechanics:

- `hashing.js` computes canonical, privacy-filtered snapshot hashes; the hash covers a filtered
  projection of the record, so personal fields do not have to be revealed to prove integrity.
- Foreign keys are ON; the schema also ships with trigger logic that keeps derived aggregates
  (inventory quantity, batch event counts) consistent.
- `ensureSingleActor()` runs inside a `BEGIN IMMEDIATE` transaction on every database open, so a
  fresh install always has its acting account row (idempotent, concurrency-tested with two
  simultaneous processes).

### The single-actor model

The application is designed for one authorised school administrator. The `users` table has one
active row (id 1, username `single-actor`, role `admin`). The renderer displays this identity in
the sidebar and topbar, and it can be renamed (Settings → Account, or the topbar profile button);
the username, role, and credential row are fixed. Writes are stamped `user_id 1` by the main
process regardless of renderer state.

---

## 5. Blockchain verification pipeline

```
org record ──(approval / completion)──▶ event row
                                          │ canonical privacy-filtered snapshot
                                          ▼
                                     SHA-256 event_hash
                                          │ select eligible unbatched events
                                          ▼
                                  Merkle tree ──▶ merkle_root  (batch row, state pending)
                                          │ Verify   (local recompute, state check)
                                          │ Anchor   (wallet-signed tx via EduLedgerAnchor)
                                          ▼
                              anchor_transactions row (tx_hash, block)
                                          │ Confirm  (receipt matched)
                                          ▼
                                   batch state anchored/confirmed
```

Properties verified during development:

- Event → hash covers a privacy-filtered snapshot; raw personal data is never sent on-chain.
- Batch creation is local; nothing is submitted until an explicit Anchor with wallet authorisation.
- Anchoring goes through a preflight check (contract address, chain id, wallet present, funds)
  before a transaction is allowed.
- Verification recomputes the Merkle root from local data and compares it with the anchored root.
- The Batch detail page exposes a "View on BaseScan" link to `https://sepolia.basescan.org/tx/...`.
- The wallet file is dev-only infrastructure and is never embedded in the application package;
  the packaged app contains no private key material.

---

## 6. Application pages (verified, 9 routes + Activity Log)

| Route | Purpose |
|---|---|
| `#/dashboard` | Overview: totals, recent activity, quick actions |
| `#/donors` | Donor register, create/edit, per-donor history |
| `#/donations` | Donations list with search, approval workflow, create modal |
| `#/inventory` | Physical stock tracker, stock items, categories |
| `#/beneficiaries` | Beneficiary register, children, enrollment + consent records |
| `#/distributions` | Distribution records, completion workflow |
| `#/reports` | Reports computed honestly from the database (no placeholder charts) |
| `#/blockchain` | Event records, batches, verify/anchor/confirm controls, BaseScan links |
| `#/settings` | Organisation profile, appearance, database info, **backup/restore**, **CSV export**, **account**, blockchain settings, sharing |
| `#/activity-log` | Read-only view of the in-app event/audit log |

Global search across donors/donations/items/beneficiaries/distributions is available from the
topbar search control.

---

## 7. In-application data management

- **Backup/restore (built-in):** Settings → Database backup & restore writes a verified SQLite
  file copy through native Windows dialogs; restore shows an in-app confirmation (path, size,
  integrity check, schema version, table count) before overwriting, and keeps the pre-restore
  database file alongside for recovery.
- **CSV export:** Settings → Export CSV produces donor/donation/inventory/beneficiary/distribution
  files through the main process with formula-injection guarding.
- **Fresh-install path:** on first run the app creates the database, applies the schema, seeds the
  single actor, and lands on the Dashboard with empty-state guidance — no manual DB setup steps.

---

## 8. Version history of the design

| Stage | Date | Design change |
|---|---|---|
| Proposal | 2026-11 | MySQL server + Solidity contract on Base Sepolia approved at Title Defense |
| Wave 1 build | 2026-11-07…24 | Electron UI, service layer, UI fixes |
| SQLite migration | 2026-11-28 | MySQL replaced by embedded SQLite; exact monetary arithmetic; 15-table schema ported |
| Schema v2 | 2026-12-01 | Consent recorded as free text (single-actor redesign); v1→v2 migration |
| Single-actor seed | 2026-12-02 | ensureSingleActor fix for fresh installs; release v0.1.0 |
| Correction waves A–C | 2026-12-03 | Backup/restore, Activity Log page, CSV export, search and Reports honesty fixes |
| Account identity | 2026-12-04 | Sidebar/topbar identity from the database; rename via Settings |
