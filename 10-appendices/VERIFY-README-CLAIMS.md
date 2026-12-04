# Verify README Claims — scope note

**Date:** 2026-12-04
**Purpose:** every factual claim in the repository [README](../README.md) is listed here together with where its evidence lives, so the instructor can check any statement against its source. This is the honesty-policy appendix.

---

| # | README claim | Evidence location |
|---|---|---|
| 1 | Application version 0.1.0, Electron 33.4.11 + SQLite + Base Sepolia | [TECHNICAL-OVERVIEW](../03-technical-documentation/TECHNICAL-OVERVIEW.md) §1 runtime-facts table; `package.json` in the EduLedger-System repository at commit `301ba5e` |
| 2 | Approved original documents exist (Database Design & Data Dictionary, Letter of Request, Final Defense Study Guide, both manuals, testing documentation) | The actual `.docx`/`.pdf` files in [01-project-documents](../01-project-documents/) and [04-manuals](../04-manuals/) and [05-testing](../05-testing/) are the originals |
| 3 | Original documents are MySQL-era; the shipped application uses SQLite | Compare the manual originals ("MySQL" throughout) with the [user-manual-supplement](../04-manuals/user-manual-supplement.md) §1 and [administrator-manual-supplement](../04-manuals/administrator-manual-supplement.md) §1 |
| 4 | The shipping schema has 18 tables, schema version 2, integer centavos | [TECHNICAL-OVERVIEW](../03-technical-documentation/TECHNICAL-OVERVIEW.md) §2; `database/schema-sqlite.sql` and `src/main/database/index.js` in the System repository |
| 5 | System design document describes the system as actually implemented | [SYSTEM-DESIGN-AND-ARCHITECTURE](../02-system-design/SYSTEM-DESIGN-AND-ARCHITECTURE.md), based on commit `301ba5e` + packaged-build verification |
| 6 | Two technical reports exist (deployment readiness; legacy migration assessment) | [03-technical-documentation](../03-technical-documentation/) — the reports themselves, written 2026-12-02 |
| 7 | 59 IPC channels; preload allowlist; DEV-side actor stamping | [TECHNICAL-OVERVIEW](../03-technical-documentation/TECHNICAL-OVERVIEW.md) §3; `src/main/preload.js` + `src/main/ipc/register.js` in the System repository |
| 8 | Automated regression suites were written and run with the recorded results (e.g. 316/0 at Stage 4 close-out; 53/0 real-renderer walk) | [TESTING-RECORDS](../05-testing/TESTING-RECORDS.md) with suite names and dates; suites themselves are in the System repository `scripts/` directory |
| 9 | The Test Execution Record sheet is intentionally blank pending deployment-period testing | Stated on the sheet itself in [EduLedger-System-Testing-Documentation.docx](../05-testing/EduLedger-System-Testing-Documentation.docx); restated in [TESTING-RECORDS](../05-testing/TESTING-RECORDS.md) §3 |
| 10 | 12 real application screenshots captured 2026-12-04 from the verified release build | [06-deployment/evidence/screenshots-app-pages/](../06-deployment/evidence/screenshots-app-pages/) — the PNG files themselves |
| 11 | These screenshots document the application, **not** the deployment | [DEPLOYMENT-RECORDS](../06-deployment/DEPLOYMENT-RECORDS.md) §3 note — deployment has not started |
| 12 | Deployment days are PENDING and will be recorded as they happen | [DEPLOYMENT-RECORDS](../06-deployment/DEPLOYMENT-RECORDS.md) — ten empty day templates, honesty statement in §4 |
| 13 | Feedback is PENDING and will be recorded during deployment | [FEEDBACK-RECORDS](../07-feedback/FEEDBACK-RECORDS.md) — structure only, no entries |
| 14 | Audit-trail documentation describes the built-in audit surface | [AUDIT-TRAIL-DOCUMENTATION](../08-audit-trail/AUDIT-TRAIL-DOCUMENTATION.md) — event catalogue, hash chain, Merkle batches, Activity Log page |
| 15 | Issues/corrections records are actual defects from development verification records, each with verification | [ISSUES-AND-CORRECTIONS-RECORD](../09-issues-and-improvements/ISSUES-AND-CORRECTIONS-RECORD.md) — every entry cites the suite or check that verified it |
| 16 | Release artifacts, sizes, SHA-256 hashes as published | [RELEASE-RECORD](../10-appendices/RELEASE-RECORD.md); cross-checkable against the release body of tag `v0.1.0` in the (private) EduLedger-System repository |
| 17 | v0.1.0 assets were replaced 2026-12-04 to include the account-identity fix, with re-download hash verification | [RELEASE-RECORD](../10-appendices/RELEASE-RECORD.md) §1+§3; the current asset hashes in the release body match |
| 18 | The packaged `app.asar` was verified byte-identical to the pushed source tree before upload | [RELEASE-RECORD](../10-appendices/RELEASE-RECORD.md) §4; verification performed 2026-12-04 |
| 19 | No installer/portable EXE is stored in source history; binaries only in GitHub releases | EduLedger-System repository history contains no EXE artifacts; [RELEASE-RECORD](../10-appendices/RELEASE-RECORD.md) header |
| 20 | No deployment day, feedback entry, photograph, or test execution record has been fabricated | Every PENDING marker in [DEPLOYMENT-RECORDS](../06-deployment/DEPLOYMENT-RECORDS.md), [FEEDBACK-RECORDS](../07-feedback/FEEDBACK-RECORDS.md), [TESTING-RECORDS](../05-testing/TESTING-RECORDS.md) §4; the empty evidence checklist |
| 21 | The System repository and this Documentation repository are private; instructor access via Collaborators settings | Both repositories' GitHub settings (private); note in [README](../README.md) |
| 22 | Blockchain layer stores only Merkle roots + tx hashes (privacy) | [SYSTEM-DESIGN-AND-ARCHITECTURE](../02-system-design/SYSTEM-DESIGN-AND-ARCHITECTURE.md) §5; [AUDIT-TRAIL-DOCUMENTATION](../08-audit-trail/AUDIT-TRAIL-DOCUMENTATION.md) §5 |
| 23 | Single-actor model: one admin (id 1), main-process stamping, rename via Settings | [SYSTEM-DESIGN-AND-ARCHITECTURE](../02-system-design/SYSTEM-DESIGN-AND-ARCHITECTURE.md) §4 single-actor model; [administrator-manual-supplement](../04-manuals/administrator-manual-supplement.md) §3 |
| 24 | Wallet/dev credentials are never committed or packaged | EduLedger-System repository (wallet file excluded + secret-scanned); [RELEASE-RECORD](../10-appendices/RELEASE-RECORD.md) §4; Stage 6B wallet-isolation audit verdict noted in [ISSUES-AND-CORRECTIONS-RECORD](../09-issues-and-improvements/ISSUES-AND-CORRECTIONS-RECORD.md) entry 3-3 |

Claims 2, 8, 16, 18, 19, 21, and 22 are additionally verifiable directly inside the (private) EduLedger-System repository, which retains the source, suites, scripts, and release.

---

**Verification method used when compiling this repository:** original source documents were captured from the real project files; technical claims were compiled from the verified development record of 2026-11-07 → 2026-12-04 and cross-checked against the packaged build; all hashes quoted were taken from the actual artifact files at build time. Where a statement could not be evidenced (deployment days, feedback, school-site photographs), the README and the relevant file say PENDING instead of asserting it.
