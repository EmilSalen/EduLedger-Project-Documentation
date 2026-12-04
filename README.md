# EduLedger — Project Documentation Repository

**Project:** EduLedger — A Blockchain-Based School Donation and Distribution Management System
**Developer:** Emil Joy H. Salen — College of Computer Studies, Mabini Colleges, Inc.
**Partner school:** Don Emiliano L. Pabico Elementary School, Purok 2, Barangay Lag-on, Daet, Camarines Norte
**Academic term:** First Semester, AY 2026–2027 (Final Defense: November 25, 2026)
**System repository:** [EduLedger-System](https://github.com/EmilSalen/EduLedger-System) (private)
**Application version:** 0.1.0 (Electron 33.4.11 + SQLite + Base Sepolia)

This repository holds the project, technical, testing, and deployment documentation required by
Section XV-B of the Mabini Colleges *Application Development and Emerging Technologies* final
defense guidelines. It is maintained separately from the System repository, which contains the
source code.

---

## Table of contents

| Folder | Contents |
|---|---|
| [01-project-documents](01-project-documents/) | Approved project background material: database design document, data dictionary, letter of request to the partner school, final defense study guide |
| [02-system-design](02-system-design/) | System design and architecture documents (application structure, data flow, blockchain layer design) |
| [03-technical-documentation](03-technical-documentation/) | Technical reports produced during development: deployment readiness review, legacy-schema migration assessment |
| [04-manuals](04-manuals/) | User Manual and Administrator Manual |
| [05-testing](05-testing/) | System testing documentation and test-case records |
| [06-deployment](06-deployment/) | Ten-day post-defense deployment records and evidence |
| [07-feedback](07-feedback/) | User and stakeholder feedback records |
| [08-audit-trail](08-audit-trail/) | Audit-trail and activity-log documentation |
| [09-issues-and-improvements](09-issues-and-improvements/) | Issues, corrections, and improvement records |
| [10-appendices](10-appendices/) | Supporting appendices (release records, verification reports) |

---

## Document index

### 01 — Project documents

| Document | Source status |
|---|---|
| [EduLedger-Database-Design-and-Data-Dictionary.docx](01-project-documents/EduLedger-Database-Design-and-Data-Dictionary.docx) | Original approved document (v1.0). Written against the early MySQL design; the shipped application uses SQLite. The document itself carries a reconciliation note. See [03-technical-documentation](03-technical-documentation/) for the actual implemented schema. |
| [EduLedger-Letter-of-Request-…-Elementary-School.pdf](01-project-documents/EduLedger-Letter-of-Request-…-Elementary-School.pdf) | Original signed request letter for permission to conduct data gathering at the partner school |
| [EduLedger-Final-Defense-Study-Guide.pdf](01-project-documents/EduLedger-Final-Defense-Study-Guide.pdf) | Final defense preparation document (system flow and technical explanation) |

### 02 — System design and architecture

| Document | Source status |
|---|---|
| [SYSTEM-DESIGN-AND-ARCHITECTURE.md](02-system-design/SYSTEM-DESIGN-AND-ARCHITECTURE.md) | Describes the system as actually implemented and verified (Electron main/renderer architecture, SQLite schema v2, Merkle-batch blockchain layer, Base Sepolia deployment) |

### 03 — Technical documentation

| Document | Source status |
|---|---|
| [FINAL-DEPLOYMENT-READINESS-REPORT.md](03-technical-documentation/FINAL-DEPLOYMENT-READINESS-REPORT.md) | Final read-only deployment readiness review, 2026-12-02. Verdict: ready after documentation completion |
| [LEGACY-V0-TO-V2-MIGRATION-ASSESSMENT.md](03-technical-documentation/LEGACY-V0-TO-V2-MIGRATION-ASSESSMENT.md) | Assessment documenting schema-version migration from the legacy v0 database layout to v2 |
| [TECHNICAL-OVERVIEW.md](03-technical-documentation/TECHNICAL-OVERVIEW.md) | Stack, module map, IPC channel inventory, database schema summary, blockchain pipeline |

### 04 — Manuals

| Document | Source status |
|---|---|
| [EduLedger-User-Manual.docx](04-manuals/EduLedger-User-Manual.docx) | Original approved User Manual (v1.0). Written for the MySQL-design stage; supplementary [user-manual-supplement](04-manuals/user-manual-supplement.md) records what changed in the shipping application |
| [user-manual-supplement.md](04-manuals/user-manual-supplement.md) | Verified corrections and additions to the User Manual against the actual 0.1.0 application |
| [administrator-manual-supplement.md](04-manuals/administrator-manual-supplement.md) | Verified corrections and additions to the Administrator Manual (SQLite replaces MySQL; backup/restore is now built into the app) |

### 05 — Testing documentation

| Document | Source status |
|---|---|
| [EduLedger-System-Testing-Documentation.docx](05-testing/EduLedger-System-Testing-Documentation.docx) | Original approved testing plan (test cases TC-001…TC-032, DB-001…DB-008, BC-001…BC-019, UI-001…UI-006). The Test Execution Record sheet is intentionally blank pending the deployment-period test run |
| [TESTING-RECORDS.md](05-testing/TESTING-RECORDS.md) | Actual automated regression-suite record maintained during development (suite names and verified result counts) |

### 06 — Deployment

| Document | Source status |
|---|---|
| [DEPLOYMENT-RECORDS.md](06-deployment/DEPLOYMENT-RECORDS.md) | Ten-day deployment record structure with daily log templates — **PENDING: deployment days are recorded as they happen** |
| [evidence/screenshots-app-pages/](06-deployment/evidence/screenshots-app-pages/) | Actual application screenshots (all 9 pages + working modals), captured 2026-12-04 from the verified release build |

### 07 — Feedback

| Document | Source status |
|---|---|
| [FEEDBACK-RECORDS.md](07-feedback/FEEDBACK-RECORDS.md) | Feedback collection structure — **PENDING: to be filled with actual administrator and stakeholder feedback during deployment** |

### 08 — Audit trail

| Document | Source status |
|---|---|
| [AUDIT-TRAIL-DOCUMENTATION.md](08-audit-trail/AUDIT-TRAIL-DOCUMENTATION.md) | Documents the application's built-in audit surface: event catalogue, hash chain, Merkle batches, in-app Activity Log page, and how each maps to the fields the guidelines require to be auditable |

### 09 — Issues, corrections, and improvements

| Document | Source status |
|---|---|
| [ISSUES-AND-CORRECTIONS-RECORD.md](09-issues-and-improvements/ISSUES-AND-CORRECTIONS-RECORD.md) | Actual defects found and fixed during development, drawn from the development verification records (each with what was wrong, what was changed, and how it was verified) |

### 10 — Appendices

| Document | Source status |
|---|---|
| [RELEASE-RECORD.md](10-appendices/RELEASE-RECORD.md) | v0.1.0 release record: artifact names, sizes, SHA-256 hashes, and the verification performed |
| [VERIFY-README-CLAIMS.md](10-appendices/VERIFY-README-CLAIMS.md) | Scope note listing every claim in this README and where its evidence lives |

---

## Academic guideline mapping (Section XV-B)

| XV-B requirement | Where it is satisfied |
|---|---|
| Project documentation | [01-project-documents](01-project-documents/) |
| System design and architecture | [02-system-design](02-system-design/) |
| Technical documentation | [03-technical-documentation](03-technical-documentation/) |
| User and administrator manuals | [04-manuals](04-manuals/) (originals + verified supplements) |
| Testing documentation | [05-testing](05-testing/) |
| Deployment records | [06-deployment](06-deployment/) |
| User and stakeholder feedback | [07-feedback](07-feedback/) |
| Audit trail documentation | [08-audit-trail](08-audit-trail/) |
| Issues, corrections, improvement records | [09-issues-and-improvements](09-issues-and-improvements/) |
| Other relevant project documents | [10-appendices](10-appendices/) |

---

## Honesty policy for this repository

Every document here comes from an actual project artifact. No deployment day, no feedback entry,
no photograph, and no test execution record has been fabricated. Items the deployment has not yet
produced are marked **PENDING** with the structure ready to receive them. The originals preserved
in this repository were written at the MySQL design stage; wherever the shipping application
differs (SQLite instead of MySQL, built-in backup/restore, the single-actor model), the difference
is recorded openly in the supplement documents rather than silently rewriting the approved
originals.

---

## Related

- System source code and release binaries: **EduLedger-System** repository (private), release [v0.1.0](https://github.com/EmilSalen/EduLedger-System/releases/tag/v0.1.0)
- This documentation repository is private; the instructor can be granted access through the repository's Collaborators settings.
