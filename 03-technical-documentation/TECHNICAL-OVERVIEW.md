# EduLedger — Technical Overview

**Document version:** 1.0 (2026-12-04)
**Basis:** application source at commit `301ba5e`, packaged asar verification, and the regression
suites in the System repository's `scripts/` directory

This is the developer-facing companion to the System Design and Architecture document. It records
the concrete technical facts that testing documentation and future maintenance depend on.

---

## 1. Runtime facts

| Item | Value |
|---|---|
| Application version | 0.1.0 (`package.json`) |
| Electron | 33.4.11 |
| better-sqlite3 | 12.11.1 **pinned** (13.x crashes Electron 33 ABI 130) |
| ethers | ^6.17.0 |
| electron-builder | 26.18.0 |
| Database location | `%APPDATA%\EduLedger\eduledger.db` (+ `-wal`, `-shm`) |
| Schema version | 2 (`PRAGMA user_version`, set in `src/main/database/index.js`) |
| IPC channels | 59 total (READS + WRITES dictionaries; `settings:get-account` and `settings:save-account` added 2026-12-04) |
| Window security | contextIsolation ON, nodeIntegration OFF, sandbox ON |
| Packaging | NSIS installer + portable EXE, x64, no code signing |

## 2. Database schema (SQLite)

Defined in `database/schema-sqlite.sql`; bootstrap, migration, and seeding in
`src/main/database/index.js`.

- 18 tables covering: users, donors, donations, donations_items, inventory (items/categories),
  beneficiaries, children, enrollments, consent records, distributions, distribution_items,
  events (blockchain), snapshots, batches, batch_items, anchor_transactions, settings, and the
  activity-log/event-catalogue support tables.
- Monetary columns are INTEGER minor units (centavos). Services never use floating-point money;
  `services/money.js` is the single conversion point.
- Triggers maintain derived state (inventory quantity movement, batch counters) at the database
  level; these triggers were ported from the original MySQL design and are part of schema v2.
- Migration chain: `v0 (legacy pre-release layout) → v1 → v2` implemented in
  `migrateV0toV2()` / `migrateV1toV2()`; v2 stores `consent_recorded_by` as TEXT (the recorder's
  name) rather than a user id foreign key.
- `ensureSingleActor()`: inside `BEGIN IMMEDIATE`, inserts the single acting account
  (`single-actor` / role `admin` / id 1) if missing. Verified idempotent and safe against two
  concurrent processes.

## 3. Inter-process communication contract

`src/main/preload.js` exposes exactly one object: `window.eduLedgerAPI` with `READS` and `WRITES`
methods. The channel name arrays:

- are enumerated in preload;
- must match the keys registered in `src/main/ipc/register.js` `READS`/`WRITES` maps.

A regression harness verifies preload channels vs registered handlers stay in lockstep (the
static equivalent of the retired MySQL-era `test-ipc.js`). Adding a channel touches exactly three
places: `ipc/register.js`, `preload.js`, and the renderer data layer (`js/data/api.js`).

Write channels stamp `DEV_ACTOR = 1` onto records; the renderer cannot choose the acting user.

## 4. Services layer (`src/main/services/`)

| Module | Responsibility |
|---|---|
| `dashboard.js` | Dashboard aggregates; `getAccount()`/`saveAccount()` for the displayed account |
| `donors.js`, `donations.js`, `inventory.js`, `beneficiaries.js`, `distributions.js`, `categories.js`, `codes.js` | Domain CRUD + workflows (approval, completion, stock movement) |
| `reports.js` | Honest report computations (removed placeholder metrics) |
| `events.js`, `event-catalogue.js` | Eligible-event recording and the catalogue of event types |
| `hashing.js` | Canonical privacy-filtered snapshot + SHA-256 |
| `anchor-data.js`, `anchor-workflows.js`, `anchoring.js` | Batch selection, Merkle tree, verify/anchor/confirm workflows |
| `backup-workflows.js` | Backup/restore through native dialogs with pre-restore safety copy |
| `csv-export.js` | CSV export with formula-injection guard |
| `money.js`, `ph-date.js` | Money minor-unit helpers; Philippines timezone helpers |

## 5. Blockchain layer (`src/main/blockchain/`)

| Module | Responsibility |
|---|---|
| `provider.js` | ethers `JsonRpcProvider` against the configured Base Sepolia endpoint |
| `wallet-store.js` | Dev wallet file access (operational infrastructure; **not packaged**) |
| `preflight.js` | Pre-anchor checks: network reachable, chain id, contract code, wallet, funds |
| `anchor.js` | Transaction construction/submission for EduLedgerAnchor |
| `artifacts/EduLedgerAnchor.abi.json` | Deployed contract ABI |
| Contract | Base Sepolia, existing deployment preserved (address and wallet are project credentials, never committed) |

Pipeline states for each batch: `pending → anchored → confirmed`. Verify is always local
(recompute); Anchor requires explicit authorisation; Confirm writes the receipt into
`anchor_transactions`.

## 6. Renderer architecture (`src/renderer/`)

- No framework, no bundler: ES modules directly in the browser context.
- `js/router.js` hash router; page modules export `render(target)` functions.
- `js/data/api.js` is the single typed surface over `window.eduLedgerAPI`; it degrades to inert
  sample-free empty states when the bridge is missing (browser preview).
- `js/components/ui.js` shared builders (card, table, modal, toast, badge, helpers such as
  `initialsFor()` and `roleLabel()`).
- Identity in the sidebar/topbar is loaded from the database (`data.account()`) and re-applied
  live after a rename via `window.__eduledgerApplyAccount(saved)`.
- Modal and toast flows are used for all destructive or dialog-affirming actions (restore
  confirm, delete confirm, account rename, global search results).

## 7. Verified regression suites (scripts/)

All suites run against disposable databases (`EDULEDGER_DB_PATH` override) except where noted.
Verified status as of 2026-12-04:

| Suite | Covers |
|---|---|
| `test-stage-a-controls.js` | REAL renderer walk (real Electron window + preload + IPC): all pages, modals, honesty checks — 53/0 after the account fix |
| `test-account-fix.js` (in `../acct-fix-check/`) | getAccount/saveAccount service + validation on a disposable DB |
| `ui-live-check.js` (in `../acct-fix-check/`) | Live UI rename through both paths against the real production DB with restore |
| `test-v0-migration.js` | Legacy v0 → v2 migration incl. trigger restoration |
| `single-actor-seed-regression.js` | Fresh install, v1/v2 upgrade, concurrency |
| `test-backup-restore.js` | Backup/restore IPC + workflows |
| `test-csv-export.js` | Export content + injection guard |
| `test-anchoring.js`, `test-hashing.js`, `test-blockchain.js` | Merkle/hash/anchor behaviour |
| `stage6a/b/c` suites | Preflight, app-path rehearsal, packaged integrity |

Notes for maintainers:

- `scripts/test-ipc.js` is a retired MySQL-era suite (`database.getPool` no longer exists); it is
  kept for history and must not be run as a release gate. Its modern equivalent is the static
  preload-vs-register channel comparison.
- Service tests bootstrap the database with `await database.ping()`; `database.openDatabase()` is
  not an exported function.
- `test-stage-a-controls.js` drives the real renderer and is the only suite that catches
  template-structure defects in page modules (a settings.js edit once swallowed a card opening
  while remaining `node --check`-clean — only this suite caught it).

## 8. Release engineering

- Build: `electron-builder --win --config electron-builder.production.json` → NSIS Setup EXE,
  portable EXE, blockmap.
- Output directories are separated per release (`release-final-verified\`, `release-stagea-final\`,
  `release-accountfix\`) so prior artifacts are never overwritten by later builds.
- Every release was hash-verified (SHA-256) after build and the published release body updated
  with matching sizes/hashes. v0.1.0 assets were replaced on 2026-12-04 to include the account
  identity fix, with re-download hash verification.
- The packaged `app.asar` was verified byte-identical to the pushed source tree before upload.
- No installer/portable EXE is stored in source history; binaries live only in GitHub releases.
