# EduLedger — Automated Testing Records (During-Development Regression Record)

**Date compiled:** 2026-12-04
**Applies to:** EduLedger 0.1.0 (source at commit `301ba5e` in the System repository)
**Relationship to the approved testing plan:** [EduLedger-System-Testing-Documentation.docx](EduLedger-System-Testing-Documentation.docx) defines the planned test-case catalogue (TC-001…TC-032, DB-001…DB-008, BC-001…BC-019, UI-001…UI-006). Its Test Execution Record sheet is **intentionally blank** pending the deployment-period test run at the partner school; that execution will be recorded in the sheet itself and in [DEPLOYMENT-RECORDS](../06-deployment/DEPLOYMENT-RECORDS.md). This document instead records the **automated regression suites actually written and run during development**, so the deployment-period run can be distinguished from development-time verification.

---

## 1. How the suites work

- Every suite runs against a **disposable database** via the `EDULEDGER_DB_PATH` environment-variable override — regression runs never touch the production database at `%APPDATA%\EduLedger\eduledger.db`.
- Suites are run with `npx electron scripts/<suite>.js` (database suites need Electron's Node for the pinned better-sqlite3 native module).
- The static preload-vs-registry channel comparison is the modern equivalent of the retired MySQL-era `scripts/test-ipc.js` (kept for history; it targets a database driver that no longer exists and must not be run as a gate).

## 2. Verified suite record (as of 2026-12-04)

| Date | Suite | Scope | Verified result |
|---|---|---|---|
| 2026-11-27…28 | `test-stage2-*` review suites | Schema layer review (78 checks) | 78/0 |
| 2026-11-28 | `test-stage3a` | dashboard + distributions SQLite conversion (37 checks) | 37/0 |
| 2026-11-28 | `test-stage3b` | donations + inventory conversion, monetary precision (23 checks) | 23/0 |
| 2026-11-28 | `test-stage3c-review` + `test-stage3c-smoke` | remaining service conversions + end-to-end smoke | 22/0 |
| 2026-11-28 | `test-cli-batch-guard` | batch selection guard (33 checks) | 33/0 |
| 2026-11-28 | `test-stage4-app-validation` | IPC application validation over 12 areas (71 checks) | 71/0 |
| 2026-11-28 | `test-stage4-ui-harness` | real Electron window + 9 routes + consent flow (22 checks) | 22/0 |
| 2026-11-28 | `test-consent-*` single-user consent regression | v1→v2 migration + consent storage (29 checks) | 29/0 |
| — | *(subtotal, Stage 4 close-out)* | | **316/0** |
| 2026-12-01…02 | `test-v0-migration.js` | legacy v0 → v2 migration incl. trigger restoration | pass |
| 2026-12-02 | `single-actor-seed-regression.js` | fresh install, v1/v2 upgrade, two-process concurrency | pass |
| 2026-12-03 | `test-stage-a-controls.js` | **REAL renderer walk** (real Electron window + preload + IPC): all pages, modals, honesty checks | **53/0** after the account fix |
| 2026-12-03 | backup/restore suites | backup/restore IPC + workflows | pass |
| 2026-12-03 | `test-csv-export.js` | export content, formula-injection guard | pass |
| 2026-12-03 | `test-anchoring.js`, `test-hashing.js`, `test-blockchain.js` | Merkle/hash/anchor behaviour | pass |
| 2026-12-03…04 | `stage6a/b/c` suites | preflight, app-path rehearsal, packaged integrity | pass |
| 2026-12-04 | `test-account-fix.js` (in `../acct-fix-check/`) | getAccount/saveAccount service + validation on disposable DB | pass |
| 2026-12-04 | `ui-live-check.js` (in `../acct-fix-check/`) | live UI rename through both paths against the real production database with restore | pass |

Final pre-release battery (2026-12-03): release verification 42/42, installed-app 14/14, portable 14/14, asar integrity 36 checks — all passing with zero failures.

## 3. What the automated suites deliberately did NOT cover

Honest scope statement:

- **No blockchain transaction was submitted** during any automated run. Anchoring tests use local/stub transports; the real Base Sepolia transaction evidence in the production database comes only from the explicitly authorised manual anchoring performed during development.
- **No production database was ever modified** by a suite; production verification used read-only copies.
- **Manual dialog verification** (the native Windows save/open dialogs for backup/restore and CSV export) was performed by the user by hand, not automatable from the harness — recorded as approved 2026-12-03.
- **No deployment-period testing at the partner school has happened yet.** The Test Execution Record sheet in the approved testing documentation is therefore still blank — correctly.

## 4. Planned: deployment-period execution

During the ten-day deployment at Don Emiliano L. Pabico Elementary School, the test-case catalogue from the approved plan (TC/DB/BC/UI series) will be executed **in the real environment** against real usage, and results recorded in:

1. The Test Execution Record sheet inside [EduLedger-System-Testing-Documentation.docx](EduLedger-System-Testing-Documentation.docx) (currently blank, by intent), and
2. The daily log in [DEPLOYMENT-RECORDS](../06-deployment/DEPLOYMENT-RECORDS.md).

No execution entries will be added before the deployment actually produces them.
