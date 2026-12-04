# EduLedger — Deployment Records

**Deployment target:** Don Emiliano L. Pabico Elementary School, Purok 2, Barangay Lag-on, Daet, Camarines Norte
**Application deployed:** EduLedger 0.1.0 (Electron 33.4.11 + SQLite + Base Sepolia), from the verified release artifacts (see [RELEASE-RECORD](../10-appendices/RELEASE-RECORD.md))
**Deployment window:** ten days, following the 2026-11-25 final defense — **PENDING: days are recorded here as they happen**
**Status of this document:** structure with daily-log templates. **No deployment day entry has been fabricated.** Sections below are templates awaiting actual events; they will be filled with real dates, real observations, and real test results during the deployment period.

---

## 1. Deployment plan (prepared in advance)

| Item | Plan |
|---|---|
| Installation | Run `EduLedger-Setup-0.1.0.exe` on the school's administrator computer; verify the SHA-256 hash against [RELEASE-RECORD](../10-appendices/RELEASE-RECORD.md) before running |
| Initial configuration | Set the displayed account name (Settings → Account), organisation profile (Settings), and confirm Windows-timezone correctness (application uses Philippine-time helpers) |
| Baseline backup | Take a Settings → Database backup immediately after configuration, before any real data entry |
| Training | Walk the school administrator through the User Manual ([04-manuals](../04-manuals/)): donor registration → donation → approval → inventory → distributions, plus backup/restore and CSV export in Settings |
| Test execution | Run the approved test-case catalogue (TC/DB/BC/UI series from [05-testing](../05-testing/)) in the real environment; record results in the Test Execution Record sheet |
| Daily routine | One log entry per day in §2 below, written the same day |
| Feedback | Structured feedback from the administrator and stakeholder(s) recorded in [FEEDBACK-RECORDS](../07-feedback/FEEDBACK-RECORDS.md) |
| Evidence | Screenshots only of pages with synthetic demonstration data; no real pupil/beneficiary personal data in any evidence file |

## 2. Daily log (to be filled during the deployment period)

> One entry per day. Format: date, what was done, what was observed, issues raised, issues resolved.

### Day 1 — PENDING
- Date:
- Done:
- Observed:
- Issues raised:
- Issues resolved:

### Day 2 — PENDING
- Date:
- Done:
- Observed:
- Issues raised:
- Issues resolved:

### Day 3 — PENDING
- Date:
- Done:
- Observed:
- Issues raised:
- Issues resolved:

### Day 4 — PENDING
- Date:
- Done:
- Observed:
- Issues raised:
- Issues resolved:

### Day 5 — PENDING
- Date:
- Done:
- Observed:
- Issues raised:
- Issues resolved:

### Day 6 — PENDING
- Date:
- Done:
- Observed:
- Issues raised:
- Issues resolved:

### Day 7 — PENDING
- Date:
- Done:
- Observed:
- Issues raised:
- Issues resolved:

### Day 8 — PENDING
- Date:
- Done:
- Observed:
- Issues raised:
- Issues resolved:

### Day 9 — PENDING
- Date:
- Done:
- Observed:
- Issues raised:
- Issues resolved:

### Day 10 — PENDING
- Date:
- Done:
- Observed:
- Issues raised:
- Issues resolved:

## 3. Verification evidence checklist

To be attached as evidence as each item actually occurs (files under [evidence/](evidence/)):

- [ ] Screenshot of the installed application on the school computer (hash-verified installer first run)
- [ ] Completed Test Execution Record (from the approved testing documentation's blank sheet)
- [ ] Signed feedback form(s) — originals in [07-feedback](../07-feedback/)
- [ ] photographs of the deployment activity, if the school permits
- [ ] Any correction arising during deployment, logged as an entry in [ISSUES-AND-CORRECTIONS-RECORD](../09-issues-and-improvements/ISSUES-AND-CORRECTIONS-RECORD.md)

What is **already** in [evidence/screenshots-app-pages/](evidence/screenshots-app-pages/) (captured 2026-12-04 from the verified release build, before deployment): 12 application screenshots covering all 9 main pages plus working modals. These document the application; they do **not** document the deployment itself, which has not yet occurred.

## 4. Honesty statement

Nothing in this file is pre-filled. Deployment days, test executions at the school, feedback, and photographs will be added only as they actually happen during the deployment period. If an item above never occurs, it will remain unchecked and unstated.
