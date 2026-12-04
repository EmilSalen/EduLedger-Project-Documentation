# EduLedger — Issues, Corrections, and Improvement Record

**Compiled:** 2026-12-04 (covers the development period through release 0.1.0, commit `301ba5e`)
**Scope:** actual defects found and fixed during development, drawn from the development verification records of the System repository. Each entry states what was wrong, what was changed, and how the correction was verified. Issues arising **during the deployment period** will be appended as new entries when they occur — none is listed in advance.

---

## Format legend

Every entry: **What was wrong → What was changed → How verified.** Verification always means a named regression suite or explicit check run afterwards, against disposable databases (never the production database).

## 1. Design-stage and dependency issues

| # | Issue | Correction | Verification |
|---|---|---|---|
| 1-1 | better-sqlite3 13.x builds crash against Electron 33 (ABI 130) — the renderer fails to load the native module | Pinned better-sqlite3 to **12.11.1** (prebuilt for Electron ABI 130); version recorded in the technical overview as "pinned — do not upgrade casually" | Verified loading inside the packaged app; every subsequent packaged-build verification battery re-checks the native module |
| 1-2 | Original plan used a MySQL server, which requires a configured service and administrator on school computers with no database administrator | Migration off MySQL to embedded SQLite; 15-table schema ported with triggers; exact monetary arithmetic (INTEGER centavos, no floats) via `services/money.js` | Stage 2 review 78/0; Stage 3A/3B/3C conversion suites (37+23+22 checks, all 0 failures); schema-comparison review |
| 1-3 | MySQL trigger behaviour could not be ported verbatim to some sandbox environments (binlog/SUPER restrictions in other hosts' setups) | The application's own SQLite schema carries its triggers *inside the schema file*, so no host-level privileges are needed | Stage 2 review; trigger restoration checks in the v0 migration suite |

## 2. Schema and data-integrity issues

| # | Issue | Correction | Verification |
|---|---|---|---|
| 2-1 | **Blocking defect (Stage 3C):** `donors.js` used `SUM(amount)` monetary SQL — a monetary computation that violates the exact-arithmetic rule (must sum integer minor units only) | Rewrote the query to keep arithmetic in INTEGER minor units; flagged as the one Stage 3C blocker and fixed immediately | Stage 3C review suite re-run; monetary precision suite |
| 2-2 | Single-user consent design: the initial implementation resolved a consent staff name → a `users` foreign key, which conflicts with the single-actor reality (the name is informational, not an account) | Schema v2: `consent_recorded_by` became **TEXT** (the recorder's name), FK dropped; service stores the trimmed name with no users lookup; numeric ids rejected; empty name rejected when consent is recorded; real `migrateV1toV2` converts old integer ids to names, keeping unresolvable ids as text (nothing discarded) | Single-user consent regression 29/0 incl. live v1→v2 migration on a seeded old DB; 9 total suites green, 316/0 grand total at Stage 4 close |
| 2-3 | **Fresh-install defect (Phase A/B readiness review):** on a brand-new install the acting account row could be missing, causing foreign-key failures on the first writes | Added `ensureSingleActor()` in `src/main/database/index.js`: inside `BEGIN IMMEDIATE`, inserts the single acting account (`single-actor` / role `admin` / id 1) if missing, on every database open — idempotent | `single-actor-seed-regression.js`: fresh install, v1/v2 upgrade, and **two genuine simultaneous processes** — all pass |
| 2-4 | Legacy v0 databases (pre-release layout) needed a real upgrade path, not just v1→v2 | Implemented `migrateV0toV2()` (incl. trigger restoration) alongside `migrateV1toV2()`; boot-time `PRAGMA user_version` migration chain v0 → v1 → v2 | `test-v0-migration.js` — full legacy → v2 migration verified; production DB subsequently migrated and independently verified 19/19 + 9/9 |

## 3. Application defects (renderer / IPC / services)

| # | Issue | Correction | Verification |
|---|---|---|---|
| 3-1 | Transient renderer failures showed a **blank window** with no diagnosis | Added a router error card in `src/renderer/js/router.js` so a page failure renders a visible error instead of a blank screen | Nine-page visual verification incl. deliberate error-card test |
| 3-2 | Batch anchoring: batches **scope bug** in `anchorBatchFlow` — the anchoring flow could address the wrong batch scope | Fixed the scope selection in the anchoring flow and audited sibling handlers for the same class of bug | Focused regression on the anchoring path + re-ran available suites |
| 3-3 | Packaged app: wallet decryption failing at runtime (`DEV_WALLET_DECRYPT_FAILED` class) in the packaged environment while working unpackaged | Diagnosed the packaged-environment difference in wallet file access; wallet-store access corrected for the packaged path. (Wallet file itself remains dev infra, never packaged) | Packaged-app verification battery; wallet isolation audit (Stage 6B) — verdict: no key material in the package |
| 3-4 | Batch creation could, under specific inputs, select events outside the intended guard conditions | CLI batch-selection guard fix in `anchor-batch.js` | `test-cli-batch-guard` (33/0) |
| 3-5 | Stage 6B corrections: deploy-tooling predicate and anchoring receipt condition were too strict/loose in their edge cases | Corrected the predicate in `deploy.js` and the receipt-matching condition in `anchoring.js`; corresponding suite cases extended | `test-anchoring.js` + `test-deploy-tooling.js` predicate cases + double app-path rehearsal |
| 3-6 | Donations list **search did not actually filter** on the search input (approved Stage A correction finding) | Fixed the search predicate in `donations.list` service | New donations-search regression + full Stage A suite |
| 3-7 | Global search existed as a control but was not wired end-to-end | Wired the global-search IPC handler + results modal across donors/donations/items/beneficiaries/distributions | `test-stage-a-controls.js` real-renderer walk |
| 3-8 | Reports page carried **placeholder metrics** (honesty violation — numbers not computed from real data) | Reports page honesty cleanup: only computations derived from the database are displayed; placeholders removed | `test-stage-a-controls.js` honesty checks (the suite asserts no fabricated metrics) |
| 3-9 | A settings page edit once **swallowed a card-opening** interaction while remaining `node --check`-clean — the class of defect static checks cannot see | No code change needed beyond detection: this experience established `test-stage-a-controls.js` (driving the **real renderer window + preload + IPC**) as a release gate, because it is the only suite that catches template-structure defects | 53/0 after the account fix; catches template-structure regressions on every structural change |
| 3-10 | Dashboard buttons: some quick actions misbehaved in the packaged build (toast/status handling) | Toast/error handling corrected and rebuilt | Packaged dashboard verification |
| 3-11 | Topbar profile button did not open the account editor in some builds | Fixed the topbar control wiring | Live UI check through both rename paths (Settings → Account and topbar) |
| 3-12 | **Account identity placeholder:** the app displayed a hard-coded placeholder identity ("Maria Villanueva") instead of the actual database account | DB-driven identity in 5 files: sidebar/topbar load identity from the database (`data.account()`), rename via Settings → Account with validation, live re-apply after save via `window.__eduledgerApplyAccount(saved)` | `test-account-fix.js` (service + validation) and `ui-live-check.js` (live rename both paths); real-renderer walk 53/0; verified inside the packaged asar before release |
| 3-13 | Blockchain page lacked a way to reach the public evidence for an anchored batch | Added the **"View on BaseScan"** button in the batch rendering, linking to `https://sepolia.basescan.org/tx/<tx_hash>` (the one approved UI addition to the blockchain page) | BaseScan link audit + static checks + real-renderer status matrix |

## 4. Data-management improvements (new capability, not just fixes)

| # | Improvement | Verification |
|---|---|---|
| 4-1 | **Database backup & restore built into Settings:** native Windows dialogs, restore confirmation (path, size, integrity check, schema version, table count), pre-restore safety copy | Backup/restore IPC + workflow suites; user-performed manual dialog verification (2026-12-03); installed + portable validation batteries |
| 4-2 | **CSV export** from Settings with formula-injection guard (sanitises leading `=`, `+`, `-`, `@` cells) | `test-csv-export.js` (content, escaping/unicode, cancel, empty filter); 120-row export no-truncation check |
| 4-3 | **Activity Log page** (`#/activity-log`) — read-only audit view, zero new IPC channels | Stage B suites; real-renderer walk |
| 4-4 | **Anchor preflight** (Stage 6): network reachable, chain id, contract code, wallet, funds checked before any transaction is permitted; wired into both the app path and CLI | `test-stage6a` (9 scenarios incl. localhost stub); Stage 6B app-path rehearsal run twice to green |

## 5. Release-engineering lessons recorded

| # | Lesson | Practice adopted |
|---|---|---|
| 5-1 | The production build config hardcodes the output directory, so rebuilding in place would overwrite prior released artifacts | Every build since uses a **separate output directory per release** (`release-final-verified\`, `release-stagea-final\`, `release-accountfix\`); prior artifacts guarded by hash |
| 5-2 | NSIS installers ignore environment-path sandboxing (an installer test overwrote the real install location) | Installer validation is done in isolated stages with explicit pre/post hash baselines of the real database and wallet; production data verified untouched afterwards |
| 5-3 | Uninstall.exe semantics were uncertain | Verified explicitly: **uninstall keeps user data** (the `%APPDATA%\EduLedger` database survives) — documented so the school knows removing the program does not delete records |
| 5-4 | Asar content can silently drift from the source tree | Every release verifies the packaged `app.asar` is **byte-identical to the pushed source tree** (e.g. 36-check asar verification; final v0.1.0 re-verification of the account-fix build) |

## 6. Issues from the deployment period

**None recorded yet.** Entries will be appended here as the deployment at Don Emiliano L. Pabico Elementary School surfaces real issues — see [DEPLOYMENT-RECORDS](../06-deployment/DEPLOYMENT-RECORDS.md). Nothing has been pre-listed.
