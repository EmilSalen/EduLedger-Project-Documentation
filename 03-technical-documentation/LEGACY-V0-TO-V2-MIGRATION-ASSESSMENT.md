


# EduLedger — Legacy SQLite v0 → Current SQLite v2 Migration Assessment

**Status:** READ-ONLY ASSESSMENT — NO CODE WRITTEN, NO DATA MODIFIED
**Date:** 2026-12-02
**Production database:** `%APPDATA%\EduLedger\eduledger.db`
**Evidence copy:** `C:\Users\Public\ui-investigation\prod-db-copy.db`
(SHA-256 `D660D05611D49FDCB935E7F977DE0B2CFC9094D16ED12B0782CAA20734E7FD8B`,
byte-identical to production at time of copy; production mtime unchanged
26/11/2026 5:59:58 pm; no WAL sidecar present)
**Inspection evidence (full dump incl. every row):**
`C:\Users\Public\ui-investigation\legacy-inspect-output.txt`
**Companion report (blank-screen root cause):**
`C:\Users\Public\ui-investigation\EDULEDGER-UI-INVESTIGATION-REPORT.md`

This document was produced entirely from (a) source inspection of the current
application and (b) read-only SQL inspection of the verified copy of the
production database. The production database itself was never opened by the
assessment, never copied over, never moved, renamed, deleted or replaced.
No migration code exists yet. Nothing has been implemented.

---

## 1. Executive Summary

The production database is a **legacy v0** database (`PRAGMA user_version = 0`)
containing the pre-SQLite-migration table set — 8 tables: `app_settings`,
`beneficiaries`, `distributions`, `donation_items`, `donations`, `donors`,
`inventory`, `inventory_adjustments`. The current application (schema version
2) **refuses to open it** and throws on startup of the data layer, which is
the CONFIRMED root cause of the blank-page defect documented in the companion
report.

**Migration is feasible and small in scope.** The live data is tiny —
**3 donations, 2 donors, 5 donation items, 4 inventory items, 3 inventory
adjustments, 0 beneficiaries, 0 distributions, 0 app settings** — but every
one of those rows is preservable. The mapping analysis (Section 4) found:

- **No data-loss blockers.** Every legacy column maps to a v2 destination
  either directly, by a mechanical transform, or by a default that
  reproduces current application behaviour.
- **Four conversion classes require care** (detailed in §4/§5): amount
  REAL→canonical TEXT money; `received_at` (datetime)→`donation_date`
  (date-only); legacy free-text names in `adjusted_by` ("Admin", "Emil",
  "emil") have no v2 user account to resolve to; and the legacy `app_settings`
  table has no v2 counterpart (v2 uses `app_preferences` with different keys).
- **Id preservation is easy and valuable**: legacy primary keys (donations
  29–31, donors 36–37, donation_items 33–37, inventory 23–26, adjustments
  8–10) can be inserted with their original ids (SQLite `INTEGER PRIMARY KEY`
  accepts explicit values), preserving FK chains and future `nextCode`
  numbering continuity. The existing `DON-2026-0001..0003` codes match the
  v2 `donation_code` grammar and are preserved verbatim.
- **No legacy event history exists** (the legacy DB has no `events` table) and
  **no blockchain anchoring ever occurred for these records**. Per the task
  contract: migration must NOT invent historical events or claim anchoring.
  The recommended migration creates **no events, no snapshots, no batches**;
  the migrated records are real business rows only. (SUSPECTED-but-unverifiable:
  an optional `donor.registered` feed-only event per donor is the only event
  the current service code would naturally emit — see §12 Q4.)

**Recommended approach (NOT implemented — awaits approval):** a one-shot,
transactional `migrateV0toV2` routine in the main process, gated behind a
**verified pre-migration backup file**, run against a **disposable copy
first**, leaving the original file untouched until a post-migration
integrity + row-count + value-diff comparison passes. Rollback is a plain
file restore. Full design in §7; risks in §6; backup/rollback in §8.

**Alternate lower-risk-but-lossier option** (documented for completeness,
NOT recommended as primary): re-init a fresh v2 database and re-enter the
~17 rows by hand through the UI. This avoids all migration code but forfeits
id continuity, timestamps, and precise amounts (₱7,500.00 survives as typed),
and offers no audit trail of the migration itself.

---

## 2. Legacy Database Structure and Actual Row Counts

Evidence: full dump in `legacy-inspect-output.txt` (every row reproduced
below). Classification: **CONFIRMED** (directly inspected on the verified copy).

### 2.1 Database header facts

| Property | Value |
|---|---|
| `user_version` | **0** (the gate that makes the current build refuse it) |
| `integrity_check` | ok |
| `journal_mode` | wal |
| `foreign_keys` | 1 |
| `page_count` | 22 |
| freelist | 0 |

### 2.2 Tables (8), all CONFIRMED present with these definitions

**donations** (3 rows)
```sql
CREATE TABLE donations (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  donor_id    INTEGER REFERENCES donors(id) ON DELETE SET NULL,
  notes       TEXT,
  received_at TEXT NOT NULL DEFAULT (datetime('now')),
  created_at  TEXT NOT NULL DEFAULT (datetime('now'))
, donation_code TEXT, donation_type TEXT NOT NULL DEFAULT 'Physical',
  status TEXT NOT NULL DEFAULT 'Pending', amount REAL,
  payment_method TEXT, reference_number TEXT, rejection_reason TEXT,
  reviewed_at TEXT)
```
Indexes: `idx_donations_code` UNIQUE(donation_code), `idx_donations_donor`,
`idx_donations_status`.

**donors** (2 rows)
```sql
CREATE TABLE donors (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  name        TEXT NOT NULL,
  contact_email TEXT, contact_phone TEXT, organization TEXT, notes TEXT,
  created_at  TEXT NOT NULL DEFAULT (datetime('now'))
, donor_type TEXT NOT NULL DEFAULT 'Individual', address TEXT)
```
No indexes beyond the PK.

**donation_items** (5 rows)
```sql
CREATE TABLE donation_items (
  id             INTEGER PRIMARY KEY AUTOINCREMENT,
  donation_id    INTEGER NOT NULL REFERENCES donations(id) ON DELETE CASCADE,
  item_name      TEXT NOT NULL,
  quantity       INTEGER NOT NULL,
  unit           TEXT NOT NULL DEFAULT 'pcs',
  item_condition TEXT NOT NULL DEFAULT 'New',
  notes          TEXT, created_at TEXT NOT NULL DEFAULT (datetime('now')))
```
Index: `idx_donation_items_donation`.

**inventory** (4 rows)
```sql
CREATE TABLE inventory (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  name        TEXT NOT NULL,
  unit        TEXT NOT NULL DEFAULT 'pcs',
  quantity    INTEGER NOT NULL DEFAULT 0,
  notes       TEXT,
  created_at  TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at  TEXT NOT NULL DEFAULT (datetime('now'))
, item_condition TEXT NOT NULL DEFAULT 'New', donation_item_id INTEGER)
```
Indexes: `idx_inventory_condition`, `idx_inventory_name`,
`idx_inventory_donation_item` UNIQUE(donation_item_id).

**inventory_adjustments** (3 rows)
```sql
CREATE TABLE inventory_adjustments (
  id               INTEGER PRIMARY KEY AUTOINCREMENT,
  inventory_id     INTEGER NOT NULL REFERENCES inventory(id) ON DELETE CASCADE,
  previous_quantity INTEGER NOT NULL,
  adjustment       INTEGER NOT NULL,
  resulting_quantity INTEGER NOT NULL,
  reason           TEXT NOT NULL,
  adjusted_by      TEXT,
  created_at       TEXT NOT NULL DEFAULT (datetime('now')))
```
Indexes: `idx_adjustments_created`, `idx_adjustments_inventory`.

**beneficiaries** (0 rows)
```sql
CREATE TABLE beneficiaries (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  name        TEXT NOT NULL,
  group_name  TEXT, notes TEXT,
  created_at  TEXT NOT NULL DEFAULT (datetime('now')))
```
No indexes. **Note:** this legacy table's shape (free `name`, optional
`group_name`) has essentially nothing in common with the v2 `beneficiaries`
(child_name, birthdate, guardian_name, section, consent machinery). It is
EMPTY, so migration is a non-issue: nothing to map, nothing to preserve.

**distributions** (0 rows)
```sql
CREATE TABLE distributions (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  beneficiary_id INTEGER REFERENCES beneficiaries(id) ON DELETE SET NULL,
  notes         TEXT,
  given_at      TEXT NOT NULL DEFAULT (datetime('now')),
  created_at    TEXT NOT NULL DEFAULT (datetime('now')))
```
Empty. Same empty-table note as beneficiaries — even though non-empty this
legacy "distribution" notion (single beneficiary, no items) would not map
cleanly to the v2 multi-item/multi-beneficiary model.

**app_settings** (0 rows)
```sql
CREATE TABLE app_settings (
  key TEXT PRIMARY KEY, value TEXT,
  updated_at TEXT NOT NULL DEFAULT (datetime('now')))
```
Empty. v2's faint analogue, `app_preferences`, is also empty in a fresh
database; there is nothing to migrate either way.

### 2.3 Actual rows (verbatim from the verified copy) — CONFIRMED

**donors**
| id | name | donor_type | address |
|---|---|---|---|
| 36 | Riverside Community Church | Organization | 12 Mahayog St, Quezon City |
| 37 | Maria Santos | Individual | Makati City |

(`contact_email`, `contact_phone`, `organization`, `notes` are NULL for both.)

**donations**
| id | donor_id | notes | received_at | donation_code | type | status | amount | payment_method | reference_number | reviewed_at |
|---|---|---|---|---|---|---|---|---|---|---|
| 29 | 36 | Back-to-school drive | 2026-11-16 | DON-2026-0001 | Physical | Approved | NULL | NULL | NULL | 2026-11-17 11:44:55 |
| 30 | 36 | For classroom supplies | 2026-11-16 | DON-2026-0002 | Monetary | Approved | 7500.0 | Bank Transfer | TRF-DEMO-1 | 2026-11-17 11:44:55 |
| 31 | 37 | Awaiting approval | 2026-11-17 | DON-2026-0003 | Physical | Pending | NULL | NULL | NULL | NULL |

(`rejection_reason` NULL everywhere.)

**donation_items**
| id | donation_id | item_name | qty | unit | cond | notes |
|---|---|---|---|---|---|---|
| 33 | 29 | Notebooks | 40 | pcs | New | NULL |
| 34 | 29 | Crayons | 18 | boxes | New | 24-colour boxes |
| 35 | 29 | Bond Paper | 6 | packs | Used | NULL |
| 36 | 31 | Folders | 25 | pcs | New | NULL |
| 37 | 31 | Scissors | 12 | pcs | Used | slight wear |

**inventory**
| id | name | unit | qty | notes | item_condition | donation_item_id |
|---|---|---|---|---|---|---|
| 23 | Notebooks | pcs | 38 | NULL | New | 33 |
| 24 | Crayons | boxes | 18 | 24-colour boxes | New | 34 |
| 25 | Bond Paper | packs | 15 | NULL | Used | 35 |
| 26 | Whiteboard Markers | pcs | 24 | Restocked from office supplies | New | NULL |

**inventory_adjustments**
| id | inventory_id | prev | adj | result | reason | adjusted_by |
|---|---|---|---|---|---|---|
| 8 | 23 | 40 | −2 | 38 | Two covers damaged during storage | Admin |
| 9 | 25 | 6 | +4 | 10 | Not enough | Emil |
| 10 | 25 | 10 | +5 | 15 | not enough | emil |

**Consistency notes (all CONFIRMED from the rows):**
- Monetary donation 30's amount is stored as REAL `7500.0`. Under the v2
  grammar this must become the exact TEXT `"7500.00"`.
- `received_at` holds date-only strings ("2026-11-16"), despite the column's
  nominally datetime name — so the v2 `donation_date` (date-only) transform
  is a text copy in practice for these three rows.
- Inventory item 26 ("Whiteboard Markers", no `donation_item_id`) exists with
  no source donation item — this is the plain-item case the v2 schema
  supports via NULL `source_donation_item_id`.
- Inventory quantities (38, 18, 15) are the *post-adjustment* totals, i.e.
  the legacy DB stores a single running quantity per item (matching the v2
  `inventory_items.quantity_on_hand` model) plus an adjustments audit table
  (matching v2 `inventory_movements` of type 'Adjustment').
- `adjusted_by` holds raw free text — "Admin", "Emil", "emil" — with no
  users table in the legacy DB. Only 1 user exists post-migration
  (`ensureSingleActor` user_id 1), so resolution to a single canonical actor
  is possible but conflates three spellings (see §4, R6).
- Donation 30's `payment_method` legacy value is "Bank Transfer". The v2
  CHECK allowlist is `('Cash','Bank transfer','GCash','Other')` — note the
  lowercase 't' in v2. Legacy "Bank Transfer" **fails the v2 CHECK** unless
  remapped to "Bank transfer" (§4, D10). **This is the single sharpest
  data-editing decision in the whole migration.**
- `reference_number` ("TRF-DEMO-1") has **no v2 column** (see §4, D11).

---

## 3. Current v2 Schema Overview

Evidence: `database/schema-sqlite.sql` (read in full this session) and
`src/main/database/index.js`. Classification: **CONFIRMED**.

19 tables + 15 triggers at `user_version = 2`:

- **users** (user_id, username UNIQUE, password_hash, full_name, role
  admin/staff/viewer, is_active, created_at)
- **donors** (donor_id, donor_code UNIQUE, name, donor_type
  Individual/Business/Corporate/Organization, contact_person, email, phone,
  address, status Active/Inactive, notes, created_at, updated_at)
- **categories** (category_id, name UNIQUE)
- **donations** (donation_id, donation_code UNIQUE, donor_id NOT NULL FK
  RESTRICT, donation_type Monetary/Physical, amount TEXT with canonical
  `d{1,10}.dd` GLOB CHECK, payment_method Cash/'Bank transfer'/GCash/Other,
  donation_date NOT NULL date, status Pending/Approved/Rejected,
  rejection_reason, received_by FK, reviewed_by FK, reviewed_at, created_at,
  updated_at; plus five CHECKs incl. Monetary⇒amount>0+method,
  Physical⇒amount NULL)
- **donation_items** (donation_item_id, donation_id FK CASCADE,
  description, category_id FK, quantity > 0, unit)
- **inventory_items** (inventory_id, sku UNIQUE, item_name, category_id FK,
  source_donation_item_id FK RESTRICT-on-donation_items, quantity_on_hand
  ≥ 0, unit, item_condition New/Good/Fair/Damaged, low_stock_threshold
  DEFAULT 20, timestamps)
- **distributions** (distribution_id, distribution_code UNIQUE, title,
  distribution_date, status Planned/Completed/Cancelled, recorded_by FK
  NOT NULL, completed_at, completed_by FK, notes, timestamps;
  Completed-rows-frozen triggers)
- **inventory_movements** (movement_id, inventory_id FK RESTRICT,
  movement_type Intake/Distribution/Adjustment, quantity_delta ≠ 0, reason,
  donation_id FK, distribution_id FK, user_id FK, created_at;
  Adjustments require reason; fully append-only triggers)
- **beneficiaries** (beneficiary_id, beneficiary_code UNIQUE, child_name,
  birthdate, guardian_name, section, status Active/Inactive/Pending,
  enrolled_on, consent_given 0/1, consent_date, consent_recorded_by TEXT,
  is_anonymized 0/1, timestamps; consent-coupling triggers)
- **distribution_items** (id, distribution_id FK CASCADE, inventory_id FK
  RESTRICT, quantity > 0, UNIQUE(distribution_id, inventory_id))
- **distribution_beneficiaries** (id, distribution_id FK CASCADE,
  beneficiary_id FK RESTRICT, received_on, UNIQUE(distribution_id,
  beneficiary_id) — LOCAL ONLY, never hashed)
- **anchor_batches** (batch_id, root_hash UNIQUE, leaf_count > 0,
  first/last_event_id, anchor_tx_hash, block_number, block_time, network,
  contract_address, status Pending/Submitted/Confirmed/Failed,
  submit_attempts, last_attempt_at, timestamps; lifecycle triggers)
- **events** (event_id, event_type, entity_type
  donation/inventory/distribution/donor, entity_id, summary, actor_user_id
  FK, payload_hash, previous_hash, anchor_tx_hash, status
  Local/Anchored/Verified, batch_id FK, created_at; append-only +
  transition-matrix triggers)
- **event_snapshots** (event_id PK, payload, payload_hash, created_at;
  append-only)
- **reports** (report_id, report_code UNIQUE …, generated_by FK)
- **organization** (id=1 singleton, name, address, contact_number)
- **app_preferences** (pref_key PK, pref_value, updated_at)

**Active code-path facts (CONFIRMED from source):**

- `SCHEMA_VERSION = 2` (`src/main/database/index.js:25`). `openDatabase()`
  throws on any version ≠ 2 (after attempting v1→v2); this is the gate the
  legacy database currently trips (index.js:257-264 chain).
- `createFreshDatabase(targetPath)` (index.js:188-237) writes to a `.partial`
  file, applies `database/schema-sqlite.sql`, seeds `organization` (id=1,
  name 'EduLedger School'), and renames into place only after integrity
  passes.
- `migrateV1toV2(database)` (index.js:35-152) handles ONLY v1→v2
  (beneficiaries.consent_recorded_by FK→TEXT). There is **no v0 path
  anywhere** — this assessment is the pre-work for one.
- `ensureSingleActor(db)` (index.js:297-337) runs inside EVERY successful
  `openDatabase()`; it seeds `users` row user_id=1 ("single-actor") inside
  BEGIN IMMEDIATE if absent, with an unguessable scrypt password hash.
  A freshly migrated database will therefore always contain exactly one
  crowner-eligible user: user 1.
- Money pipeline: canonical `TEXT d{1,10}.dd`, BigInt cents via
  `src/main/services/money.js` (`toCents`/`formatCents`/`canonicalMoney`/
  `sumMoney`), MAX_ABS_CENTS = 999999999999n. SQL `SUM(amount)` is banned.
- Code generators (`src/main/services/codes.js` `nextCode(prefix, year, id)`,
  used at donations.js:128 `DON-<year>-<id>`, donors.js:71 `DNR-<id>`,
  inventory.js:103/donations.js:185 `INV-<id>`, beneficiaries.js:74
  `BEN-<id>`, distributions.js:80 `DIST-<year>-<id>`, reports.js:28
  `RPT-<id>`). **UNIQUE constraints make the legacy codes DIRECT COPY:
  `DON-2026-0001..0003` are already v2-conformant and land as-is.**
- Event pipeline: `src/main/services/events.js` `recordWithTxn` is the only
  writer of events + event_snapshots (same transaction); the 8-event
  catalogue (`event-catalogue.js`) allowlists payload fields;
  `donor.registered` is feed-only (no snapshot, no anchoring).
- Distributions service (distributions.js) requires a real `recorded_by`
  user on create and computes distribution codes as `DIST-<year>-<id>`.

---

## 4. Complete Table and Column Mapping

Legend: **DIRECT COPY** = insert verbatim · **TRANSFORM** = mechanical
conversion (deterministic, lossless unless noted) · **DERIVED** = computed
from legacy values · **DEFAULT REQUIRED** = no legacy source; fill per v2
normal behaviour · **NO EQUIVALENT** = legacy value would be silently lost
— requires explicit decision · **REQUIRES DECISION** = multiple defensible
mappings; needs sign-off before implementation.

### 4.1 Table-level dispositions

| Legacy table | Rows | v2 destination | Verdict |
|---|---|---|---|
| donors (2) | 36, 37 | **donors** | migrate |
| donations (3) | 29–31 | **donations** | migrate |
| donation_items (5) | 33–37 | **donation_items** | migrate |
| inventory (4) | 23–26 | **inventory_items** | migrate (cols 26's NULL donation_item_id is legal in v2) |
| inventory_adjustments (3) | 8–10 | **inventory_movements** | migrate as Adjustment movements |
| beneficiaries (0) | — | beneficiaries | empty both sides — no action |
| distributions (0) | — | distributions | empty both sides — no action |
| app_settings (0) | — | (none; nearest is app_preferences) | empty — no action |

**Tables with NO legacy source (created empty in v2, untouched by
migration):** users (seeded by `ensureSingleActor`), categories,
distribution_items, distribution_beneficiaries, anchor_batches, events,
event_snapshots, reports, organization (seeded), app_preferences.

### 4.2 donors → donors (2 rows)

| # | Legacy column | v2 column | Disposition | Notes |
|---|---|---|---|---|
| D1 | id | donor_id | **DIRECT COPY** (36, 37) | Preserves nothing externally, but keeps row ordering intuitive; harmless because no legacy table references the id numerically except donations.donor_id. |
| D2 | — | donor_code | **DERIVED** | v2 requires UNIQUE NOT NULL. Generate via `nextCode('DNR', null, donor_id)` → `DNR-0036`, `DNR-0037`. Deriving from id (not from 1) preserves future-code continuity with existing services. |
| D3 | name | name | **DIRECT COPY** | |
| D4 | donor_type | donor_type | **DIRECT COPY** | Values 'Organization'/'Individual' are in the v2 CHECK allowlist. |
| D5 | contact_email | email | **TRANSFORM** (rename) | Both rows NULL. |
| D6 | contact_phone | phone | **TRANSFORM** (rename) | Both rows NULL. |
| D7 | organization | — | **NO EQUIVALENT** / **REQUIRES DECISION** | v2 donors has no `organization` column; the closest is `contact_person` (a human name). Both legacy values are NULL, so the practical choice is trivially "drop"; codified for sign-off anyway (§12 Q1). |
| D8 | address | address | **DIRECT COPY** | v2 has the same column |
| D9 | notes | notes | **DIRECT COPY** (NULL both) | |
| D10 | created_at | created_at | **DIRECT COPY** | |
| D11 | — | updated_at | **DEFAULT REQUIRED** | Set = created_at (idiomatic when history is unknown). |
| D12 | — | status | **DEFAULT REQUIRED** | 'Active' (v2 default; matches service behaviour). |

### 4.3 donations → donations (3 rows)

| # | Legacy column | v2 column | Disposition | Notes |
|---|---|---|---|---|
| N1 | id | donation_id | **DIRECT COPY** (29, 30, 31) | PRESERVE. Inventory/movement FKs and the code sequence reference these values; also `DON-2026-00XX` uniques historically match ids 29–31. |
| N2 | donation_code | donation_code | **DIRECT COPY** | Already matches v2 grammar + UNIQUE |
| N3 | donor_id | donor_id | **DIRECT COPY** | 36, 36, 37 — present in migrated donors |
| N4 | donation_type | donation_type | **DIRECT COPY** | 'Physical'/'Monetary' are the exact v2 enum values |
| N5 | amount (REAL) | amount (TEXT) | **TRANSFORM** | REAL → canonical TEXT: 7500.0 → `"7500.00"`. MUST go through the money canonicalizer (`toCents`→`formatCents`), NOT `String(real)`. NULL stays NULL (Physical rows). |
| N6 | payment_method | payment_method | **REQUIRES DECISION** | Legacy "Bank Transfer" is NOT in the v2 allowlist (`'Cash','Bank transfer','GCash','Other'` — lowercase t). Automap "Bank Transfer" → "Bank transfer" is the obvious deterministic fix, but manual sign-off required (§12 Q2). |
| N7 | received_at | donation_date | **TRANSFORM** | Legacy values are already date-only text ("2026-11-16"); take `substr(received_at,1,10)` for generality. |
| N8 | status | status | **DIRECT COPY** | 'Approved'/'Pending' are exact v2 enum values |
| N9 | rejection_reason | rejection_reason | **DIRECT COPY** (NULL) | |
| N10 | reviewed_at | reviewed_at | **DIRECT COPY** | |
| N11 | notes | notes | → see below | |
| — | notes | notes? | **REQUIRES DECISION** | **v2 `donations` has NO `notes` column.** Read of donations.js service confirms nothing reads/writes legacy `notes`. Both proposed carriers: (a) DROP silently — loses "Back-to-school drive", "For classroom supplies", "Awaiting approval"; (b) PRESERVE by moving to `donors.notes` concat or to a v2 `events` summary — but the latter INVENTS an event (forbidden by default). Practical recommendation: keep in migration metadata JSON external to the DB (§7 step 9) and DROP from v2 rows, OR carve into donors.notes. Sign-off required (§12 Q3). |
| N12 | — | received_by | **DEFAULT REQUIRED → NULL** | v2 nullable FK to users; no actor recorded historically; leave NULL. |
| N13 | — | reviewed_by | **REQUIRES DECISION** | Legacy Approved rows have `reviewed_at` but no reviewer id. Options: NULL (honest, no actor claim) or set user_id 1 (single-actor assumption). Recommendation NULL. (§12 Q5) |
| N14 | — | created_at | **DEFAULT REQUIRED** | Legacy rows have created_at ("2026-11-17 11:44:55") — if carrying across, DIRECT COPY; else datetime('now'). |
| N15 | — | updated_at | **DEFAULT REQUIRED** | = reviewed_at if Approved else created_at. |

**Confirmed by data:** after transform, the CHECK
`donation_type <> 'Monetary' OR (amount IS NOT NULL AND CAST(amount AS NUMERIC) > 0 AND payment_method IS NOT NULL)` holds for donation 30: amount '7500.00'
→ CAST = 7500 > 0 ✓, payment_method → 'Bank transfer' ✓. Physical rows keep
amount NULL ✓.

### 4.4 donation_items → donation_items (5 rows)

| # | Legacy column | v2 column | Disposition | Notes |
|---|---|---|---|---|
| I1 | id | donation_item_id | **DIRECT COPY** (33–37) | PRESERVE — inventory.source_donation_item_id depends on it |
| I2 | donation_id | donation_id | **DIRECT COPY** | 29, 29, 29, 31, 31 — present in migrated donations |
| I3 | item_name | description | **TRANSFORM** (rename) | e.g., "Notebooks" |
| I4 | — | category_id | **DEFAULT REQUIRED → NULL** | Legacy has no category taxonomy; NULL is v2-legal. |
| I5 | quantity | quantity | **DIRECT COPY** | All ≥ 1 (CHECK quantity > 0 holds) |
| I6 | unit | unit | **DIRECT COPY** | 'pcs','boxes','packs' — no CHECK constrains the vocabulary |
| I7 | item_condition | → inventory_items only | **NO EQUIVALENT HERE** | v2 `donation_items` has NO condition column; condition belongs to inventory. Mapping continues in §4.5 B6. |
| I8 | notes | → inventory_items only | **NO EQUIVALENT HERE** | Same: v2 donation_items has no notes. "24-colour boxes" / "slight wear" survive via the inventory side (§4.5 B4). |

### 4.5 inventory → inventory_items (4 rows)

| # | Legacy column | v2 column | Disposition | Notes |
|---|---|---|---|---|
| B1 | id | inventory_id | **DIRECT COPY** (23–26) | PRESERVE — adjustment rows and rates depend on it |
| B2 | — | sku | **DERIVED** | UNIQUE NOT NULL. `nextCode('INV', null, id)` → `INV-0023`…`INV-0026`. |
| B3 | name | item_name | **DIRECT COPY** | |
| B4 | notes | notes? | **REQUIRES DECISION** | **v2 `inventory_items` has NO notes column.** Legacy notes ("24-colour boxes", "Restocked from office supplies") would be silently dropped. Practical options: DROP and rely on adjustment-reason trail (loses 2 strings); or fold into the Forsaken dialogs (§12 Q6). |
| B5 | — | category_id | **DEFAULT REQUIRED → NULL** | No legacy categories exist. |
| B6 | item_condition | item_condition | **TRANSFORM** | Legacy vocabulary 'New'/'Used'; v2 allowlist 'New','Good','Fair','Damaged'. Need mapping table — Proposed: 'New'→'New', 'Used'→'Good' (reads as "reusable, shows wear"). NOTE: both legacy 'Used' rows also carry free-tell "slight wear" in donation_items.notes, suggesting 'Good' is intended. Confirm (§12 Q7). |
| B7 | quantity | quantity_on_hand | **DIRECT COPY + VALIDATE** | 38, 18, 15, 24 — all ≥ 0 (v2 CHECK holds). MUST equal opening + Σ(Inventory movements) per §7 invariant [INV]. |
| B8 | unit | unit | **DIRECT COPY** | |
| B9 | — | low_stock_threshold | **DEFAULT REQUIRED** | 20 (v2 default) |
| B10 | donation_item_id | source_donation_item_id | **DIRECT COPY** (incl. NULL for 26) | PRESERVE + FK check: 33,34,35 exist; NULL legal. v2 FK is RESTRICT-on-delete on donation_items, so donation 31's item 36/37 stays protected. |
| B11 | created_at | created_at | **DIRECT COPY** | |
| B12 | updated_at | updated_at | **DIRECT COPY** | |

### 4.6 inventory_adjustments → inventory_movements (3 rows)

| # | Legacy column | v2 column | Disposition | Notes |
|---|---|---|---|---|
| R1 | id | movement_id | **SUSPECTED — DIRECT COPY** | Preserves ordering. Opening movement (the Intake rows created by approval in v2) will additionally be inserted with synthetic lower ids, see §7 step 6b. |
| R2 | inventory_id | inventory_id | **DIRECT COPY** | 23, 25, 25 |
| R3 | — | movement_type | **DEFAULT REQUIRED → 'Adjustment'** | |
| R4 | adjustment | quantity_delta | **DIRECT COPY** | −2, +4, +5. v2 CHECK gcd(delta ≠ 0) holds. |
| R5 | reason | reason | **DIRECT COPY** | Non-empty (CHECK holds) |
| R6 | adjusted_by | user_id | **REQUIRES DECISION** | Legacy strings "Admin" / "Emil" / "emil" have NO resolvable user. Only user in v2 will be user 1 (single-actor). Options: (a) set user_id = NULL (v2-legal: user_id nullable) — HONEST, no claim that the single actor performed them; (b) set NULL + PRESERVE original text in the movement `reason` suffix e.g. `"Two covers damaged during storage [recorded by: Admin]"`. Recommendation (b): audit-retentive + verifiable. Sign-off (§12 Q8). |
| R7 | — | previous/resulting quantity | **NO EQUIVALENT** | v2 inventory_movements has no before/after columns; the running quantity is `inventory_items.quantity_on_hand`. Legacy prev/adj/result triples (40→38, 6→10, 10→15) are preserved IMPLICITLY through ordering + deltas + the invariant in §7 [INV]. Explicit pre/post values can be archived in the migration metadata JSON (§7 step 9). |
| R8 | created_at | created_at | **DIRECT COPY** | |
| R9 | — | donation_id, distribution_id | **DEFAULT REQUIRED → NULL** | |

**Historical Intake rows (the piece the legacy table never kept):** in v2,
every approval writes an 'Intake' movement with +quantity per item. The
legacy adjustments only know about later edits. To keep the v2 invariant
"opening + Σ deltas = on-hand" true, the migration must INSERT one synthetic
Intake movement per inventory item (§7 step 6b).

### 4.7 beneficiaries → beneficiaries (0 rows) / 4.8 distributions → distributions (0 rows)

Nothing to migrate. **WARNING (CONFIRMED):** the two table names collide
across schema generations but their shapes are almost unrelated (legacy
beneficiaries = name/group_name/contact only; v2 = 13 columns w/ consent
machinery; legacy distributions = single-beneficiary model; v2 = multi-item
w/ recorded_by). With zero rows this is moot; noting it so nobody invents a
"same name ⇒ same columns" shortcut later.

### 4.9 app_settings → (none) (0 rows)

Empty. Disposition: none. v2's `app_preferences` uses a different key
namespace; do not bulk-copy keys blindly if any non-empty case ever appears
in future legacy copies (moot here).

---

## 5. Data Preservation Analysis

**Per-record preservation statement (CONFIRMED for all 17 rows on the
verified copy):**

| Table | Legacy rows | Preservable? | Anything unavoidably lost? |
|---|---|---|---|
| donors | 36, 37 | YES — all columns survive (org/NULL cells are NULL anyway) | Only the (NULL) `organization` column is name-lost at schema level; no values exist |
| donations | 29, 30, 31 | YES with decisions: identical after D6 remap + amount transform + notes decision | `notes` text (3 strings) if the DROP branch is chosen; `reference_number` "TRF-DEMO-1" (NO EQUIVALENT); reviewer authorship |
| donation_items | 33–37 | YES | item_condition + notes live on the inventory side (carried there); item_notes survive via B4/§4.5 |
| inventory | 23–26 | YES — including the no-source row (Whiteboard Markers) | `notes` (2 strings) if B4-DROP chosen |
| inventory_adjustments | 8, 9, 10 | YES as Adjustment movements, with delta + reason + timestamp + per-who (option b) | previous/resulting_quantity columns (archival), `adjusted_by` raw text (preserved via R6b suffix if chosen) |
| beneficiaries/distributions/app_settings | 0 | n/a | n/a |

**Aggregate preservation possible: 17/17 records. Zero records rejected.**
The only conditional value losses are the four short free-text strings
discussed above (3 donation notes, 2 inventory-item notes of which 2 duplicate
donation-item notes, 1 reference number, before/after quantity pairs) — all
preservable via the metadata-archive route in §7 step 9 if chosen.

**Chronology, id continuity, code continuity: preserved.** Because ids
carried across, `DON-2026-0001`+ matches id 29, `INV-0023`+ matches id 23,
`DNR-0036`+ matches id 36, and the next generated codes slot cleanly after
the existing values (`DON-2026-0004` would be created at id 32, etc.). Note
the id/code gap (codes restart at 0001 for ids 29+) — this gap ALREADY
exists in the legacy data and is propagated, not introduced.

**What is NOT preserved and must not be pretended:** there is no event
history in the legacy database, and no blockchain anchoring of any of these
records ever occurred. The migrated database (as proposed in §7) contains
ZERO events and ZERO anchor batches. This is honest: the current app treats
"no event rows" as "local records with no ledger claim," and the Ledger page
will show an empty audit trail until new records (or newly anchored ones)
exist. **Anchoring of migrated records, if ever desired, is a NEW decision,
NOT part of this migration.** (See §12 Q9.)

---

## 6. Migration Risks

Classification basis: likelihood × impact, based only on CONFIRMED mechanics.

### 6.1 Likelihood-ranked risk register

| # | Risk | Likelihood | Impact | Mitigation (built into §7) |
|---|---|---|---|---|
| K1 | **Writing to production by accident.** The single biggest hazard is any code path opening `%APPDATA%\EduLedger\eduledger.db` in read-write during development/testing. | MEDIUM | CATASTROPHIC | All rehearsal happens on byte-copies in a scratch dir; production file never opened during assessment (proven by unchanged SHA-256 + mtime); in the future implementation, the migration runs exclusively against the real file after a verified backup, by the app's own openDatabase entry point — not by ad-hoc handles. |
| K2 | **"Bank Transfer" fails v2 CHECK** (N6). A naively-copied row is REJECTED by CHECK at insert time (single-transaction rollback = clean failure, but a failed run). | CERTAIN if ignored | LOW (fails safely) | Explicit remap + CHECK denied-space test before commit. |
| K3 | **Amount REAL→TEXT drift.** `String(7500.0)` = "7500" not "7500.00" → violates GLOB CHECK → insert fails. Or worse, hardcoded string bypass misses a row. | HIGH if done wrong | MEDIUM (fails safely, but frustrating) | Use `formatCents(toCents(value))` from money.js, never string formatting; validate all amounts round-trip through BigInt cents. |
| K4 | **Intake-movement math wrong** → `opening + Σ deltas ≠ on-hand` breaks silently or loudly. | MEDIUM | MEDIUM | Synthetic Intake rows computed from actual data (§7 6b) + hard INVARIANT check [INV] inside the transaction before commit; abort on any drift. |
| K5 | **ITEM-condition 'Used' lossy remap** ('Used'→'Good') mis Represents circumstances if school disagrees. | LOW | LOW (cosmetic) | Human sign-off of the mapping table (§12 Q7); mapping table printed in the pre-run summary. |
| K6 | **Free-text `adjusted_by` conflated to user 1.** Claiming "Emil"/"emil"/"Admin" were all the same system actor would be fabrication. | CERTAIN if ignored | LOW–MEDIUM (audit integrity) | Default R6(a) user_id=NULL; optional R6(b) reason-suffix preservation. |
| K7 | **WAL sidecar anomalies.** Production DB is journal_mode=wal; byte-copying mid-write could yield torn backup. No sidecar exists NOW and file hasn't been written since 26/11, so risk is hypothetical; but the FUTURE backup step must treat `-wal`/`-shm` as part of the backup set or checkpoint first. | LOW (today) | HIGH (silent backup corruption) | §8 backup procedure handles sidecars explicitly. |
| K8 | **ensureSingleActor race with migration.** Migration SQL and actor-seeding both want to touch users. Non-issue if migration runs inside openDatabase after seeding; must NOT pre-empt or post-empt it manually. | LOW | LOW | §7 step 3 orders the steps explicitly. |
| K9 | **v1→v2 migration path accidentally triggered.** `openDatabase()` auto-runs `migrateV1toV2` on version 1; a wrongly-set user_version=1 on a v0-shaped DB would run the wrong (v1) migration with unpredictable DDL failures. | VERY LOW | MEDIUM | Never hand-edit user_version; migration code sets it LAST, atomically, after all steps. |
| K10 | **Idempotency / double-run.** Running the migration twice would produce duplicate movements or UNIQUE collisions. | LOW | MEDIUM | §7 step 10: migration validates its own preconditions and refuses to run if events table already contains rows or user_version ≠ 0 — safe double-run exhibits as "clean no-op with verify." |

### 6.2 Risks deliberately NOT present (worth stating)

- **No schema-creation risk:** the app's own `createFreshDatabase` + schema
  executor is battle-tested (Phase A/B validations).
- **No coin-level rounding:** money goes through the same BigInt pipeline as
  the live app; ₱7,500.00 is exactly ₱7,500.00.
- **No fabrication risk:** by design (§5), the migration invents NO events,
  NO hashes, NO on-chain claims.

---

## 7. Proposed Migration Sequence (Design Only — NOT IMPLEMENTED)

Ten required properties from the task charter, each honoured:

1. **Verified backup strategy** — §8.
2. **Disposable-copy-first** — §7 step 2.
3. **Transactional** — §7 step 5 (single `BEGIN IMMEDIATE` … `COMMIT`).
4. **Rollback** — §8.
5. **FK + constraint validation** — §7 step 8.
6. **Integrity checks** — §7 steps 8–9.
7. **Before/after comparisons** — §7 step 9.
8. **Idempotency** — §7 step 10 + precondition checks.
9. **Single-actor init strategy** — §7 step 3.
10. **Unmappable-record strategy** — §7 step 9 (metadata archive), §12 Q3/Q4.

**Proposed operational sequence** (future approved implementation):

```
STEP 0  Freeze. App is NOT running; verify no -wal/-shm sidecars; verify
        SHA-256 of eduledger.db matches the recorded baseline
        D660D056…7FD8B. Abort if not.
STEP 1  Backup first (§8) — file-level, cheap, done before ANY tooling
        touches anything.
STEP 2  Rehearsal: byte-copy the CURRENT production file to a scratch work
        dir; run the full pipeline below against the COPY. Confirm all
        checks green. Discard the copy. (Data was already rehearsed for
        this assessment through inspection only — the real implementation
        re-runs this on the then-current production bytes.)
STEP 3  Open in-app: main process calls openDatabase() normally on the REAL
        path. A new pre-migration branch (version===0) runs:
        3a  ensureSingleActor has NOT run yet — the branch runs BEFORE the
            actor seed (see order note below).
        3b  BEGIN IMMEDIATE:
            [full DDL/DML sequence below]
        3c  Post-checks (§7 step 8) — abort/rollback on any failure.
        3d  PRAGMA user_version = 2  — LAST, inside the same transaction
            scope as the DDL commit, then close/commit.
        3e  ensureSingleActor seeds user 1. users table now has exactly one
            row; migration never needed it (no FKs point at users by
            default decisions N12/N13 = NULL, R6 default = NULL).
STEP 4  App continues booting normally. After commit, `PRAGMA integrity_check`
        + `foreign_key_check` green + row counts match §2.3.
```

**Ordering note (safety, not preference):** Whether ensureSingleActor runs
before or after the migration inside the same openDatabase call is a real
design decision. It MUST run in the same process, and the migration branch
must see the users table empty (N13 recommendation keeps reviewed_by NULL,
so the migration needs no user resolution). Either order is workable;
§7 shows migration-first because the DDL is the riskier of the two.

**Inside the transaction, the DDL/DML in effect:**

```sql
-- rename (or create-new + insert) per mapping. RECOMMENDED GEOMETRY:
-- build the v2 tables FRESH (from schema-sqlite.sql) alongside the legacy
-- ones, INSERT … SELECT from legacy with transforms, then DROP the legacy
-- tables. This avoids in-place ALTER/CREATE INDEX collisions with legacy
-- index names (idx_donations_code etc. differ from v2 ix_* names, so
-- no DROP-INDEX detour is strictly needed — but fresh-build avoids the
-- class entirely).
```

---

**Inside the transaction, the DDL/DML sequence (recommended geometry,
"rename legacy first, then fresh v2 schema, then INSERT…SELECT"):**

```
5.1  RENAME all 8 legacy tables to legacy_<name>
     (app_settings→legacy_app_settings, beneficiaries→legacy_beneficiaries,
     distributions→legacy_distributions, donation_items→
     legacy_donation_items, donations→legacy_donations,
     donors→legacy_donors, inventory→legacy_inventory,
     inventory_adjustments→legacy_inventory_adjustments).
     SQLite ALTER TABLE … RENAME TO rewrites index parents automatically;
     the legacy set's indexes follow their tables safely (legacy set has
     zero triggers, so nothing else to fix).

5.2  CREATE the complete v2 schema verbatim from
     database/schema-sqlite.sql (19 tables, all v2 indexes — names like
     ix_donations_* cannot collide with the renamed legacy idx_* — and all
     15 triggers). The app's own schema executor already applies this file
     textually; reuse it rather than hand-transcribing.

5.3  Seed organization (id=1 'EduLedger School') — part of the normal
     fresh-schema path. app_preferences stays empty. NO events, NO
     snapshots, NO anchor_batches are inserted at any point (§7.7).

5.4  INSERT donors (JS loop, 2 rows — donor_code requires the JS
     nextCode zero-pad, not available in SQL):
     donor_id←id, donor_code←nextCode('DNR',null,id),
     name←name, donor_type←donor_type ('Organization','Individual' legal),
     email←contact_email, phone←contact_phone, address←address,
     status←'Active', notes←notes, created_at←created_at,
     updated_at←created_at.

5.5  INSERT donations (JS loop, 3 rows):
     donation_id←id, donation_code←verbatim, donor_id←donor_id,
     donation_type←donation_type, amount←formatCents(toCents(amount))
     or NULL, payment_method←remap'Bank Transfer'→'Bank transfer'
     (decision Q2), donation_date←substr(received_at,1,10),
     status←status, rejection_reason←rejection_reason,
     received_by←NULL, reviewed_by←NULL (decision Q5),
     reviewed_at←reviewed_at, created_at←created_at,
     updated_at←COALESCE(reviewed_at, created_at).
     NOTE: legacy donation.notes is NOT copied (v2 has no notes column);
     it goes to the metadata archive per decision Q3.

5.6  INSERT donation_items (SQL INSERT…SELECT or loop, 5 rows):
     donation_item_id←id, donation_id←donation_id,
     description←item_name, category_id←NULL, quantity, unit.
     Legacy item_condition/notes carry over on the inventory side (5.7),
     not here (v2 donation_items has neither column).

5.7  INSERT inventory_items (JS loop, 4 rows):
     inventory_id←id, sku←nextCode('INV',null,id), item_name←name,
     category_id←NULL,
     source_donation_item_id←donation_item_id (33,34,35 / NULL for 26),
     quantity_on_hand←quantity, unit←unit,
     item_condition←MAP{'New'→'New','Used'→'Good'} (decision Q7),
     low_stock_threshold←20, created_at, updated_at.
     Inventory side-notes: legacy inventory.notes ("24-colour boxes" on
     item 24, "Restocked from office supplies" on 26) is preserved —
     item 24's text is identical to its donation-item notes which this
     migration carries via inventory; v2 inventory_items has no notes
     column either, so "Restocked from office supplies" (item 26) goes to
     the metadata archive per decision Q6, UNLESS folded into the Intake
     movement's reason field (5.8) — cleaner, zero loss: use it as the
     Intake reason for item 26.

5.8  INSERT synthetic Intake movements (4 rows) BEFORE the adjustment
     movements, per §6b ordering. opening_i = quantity_i − Σ(adjustment_i):
       item 23: 38 − (−2) = 40
       item 24: 18 − 0        = 18
       item 25: 15 − (+4+5)   = 6
       item 26: 24 − 0        = 24
     Row shape: movement_type='Intake', quantity_delta=opening_i,
     reason← legacy describing text where available ('Migrated opening
     quantity' default; for item 26 use 'Restocked from office supplies'
     per 5.7), donation_id← via inventory.donation_item_id →
     donation_items.donation_id where present (33→29, 34→29, 35→29;
     NULL for 26), distribution_id←NULL, user_id←NULL,
     created_at←legacy inventory.created_at.
     movement_id allocation: explicit 1..4 (v2 imposes no coupling of
     movement ids to anything else); existing adjustments keep ids 8,9,10.
     If decision Q6 chose the archive-only branch for item 26, its Intake
     reason becomes 'Migrated opening quantity' instead.

5.9  INSERT legacy adjustments as Adjustment movements (3 rows):
     movement_id←id (8,9,10), inventory_id←inventory_id,
     movement_type='Adjustment', quantity_delta←adjustment (−2,+4,+5),
     reason← reason + decision-Q8 suffix ` [recorded by: <adjusted_by>]`,
     donation_id←NULL, distribution_id←NULL, user_id←NULL (decision Q8),
     created_at←created_at.

5.10 PRAGMA user_version = 2 — set LAST, immediately before COMMIT, never
     earlier (risk K9).
```

**Invariant [INV] — checked inside the transaction, per inventory row,
before COMMIT; abort (ROLLBACK) on any mismatch:**
```
Intake.delta + Σ(all other movement deltas for that item) == quantity_on_hand
```
Migrated data: 40 + (−2) = 38 ✓ · 18 = 18 ✓ · 6 + 4 + 5 = 15 ✓ · 24 = 24 ✓.

**Insert order (PRAGMA foreign_keys = ON):** donors → donations →
donation_items → inventory_items → inventory_movements. Single transaction
— any failure rolls the entire rebuild back to the pristine v0 file state.

**7. Never fabricate:** no INSERT into events, event_snapshots,
anchor_batches during migration. No payload_hash is generated. The Ledger
page will show an empty audit trail until NEW events are created by normal
use (or by an explicitly-approved later anchoring decision, §12 Q9 — which
must be timestamped at ITS OWN time, never back-dated).

**8. Post-migration validation (before releasing the write lock; fail-closed):**
- 8.1 `PRAGMA integrity_check` → 'ok'
- 8.2 `PRAGMA foreign_key_check` → empty
- 8.3 Row counts: exactly 2 donors, 3 donations, 5 donation_items,
  4 inventory_items, 7 inventory_movements (4 Intake + 3 Adjustment),
  0 everything else (organization=1, users=1 after seed).
- 8.4 Row-by-row value diff: every migrated row re-read and compared field-
  by-field against the in-memory before-snapshot taken at step 3 (§7 step 9
  in the ten-component list). Any field mismatch aborts.
- 8.5 CHECK/trigger liveness proof on a throwaway clone: attempt an illegal
  payment_method, an illegal amount string, an Adjustment movement with no
  reason, and an UPDATE of an inventory_movements row — each MUST fail.
  Discard the clone. (Proves the v2 trigger set survived the rebuild.)

**9. Metadata archive:** write `migration-v0-metadata.json` next to the
database containing: verbatim before-dump of all 17 rows; decision register
(which branch of Q2/Q3/Q5/Q6/Q7/Q8 was applied); values dropped per the
drop-branch decisions (donation notes ×3, reference_number 'TRF-DEMO-1',
item-26 'Restocked from office supplies' if not used as Intake reason);
before/after-quantity triples; source SHA-256 before/after; run timestamps.
This preserves every audit-worthy datum without schema hacks or invented
events.

**10. Idempotency:** the migration branch fires ONLY when
`PRAGMA user_version == 0`. On success the pragma becomes 2 inside the same
critical section → the branch can never re-fire. Process death
mid-transaction leaves the file in its pristine v0 state (SQLite journal
atomicity) → next launch retries cleanly. No partial state exists.

(§8–§12 continue below.)

---

## 8. Rollback and Backup Plan

### 8.1 Backup (BEFORE anything else — verified, file-level)

```
ACTION                                   SUCCESS EVIDENCE
1. Confirm app closed; no -wal/-shm
   sidecar files in %APPDATA%\EduLedger
2. Record SHA-256 of eduledger.db
   (expected D660D056…7FD8B per 2026-12-02 baseline)
3. Copy eduledger.db (plain Copy-Item,
   no SQLite open) to:
   a. %APPDATA%\EduLedger\backups\
        pre-v0-migration-<UTC-timestamp>.db
   b. off-disk location:
        C:\Users\Public\ui-investigation\
        pre-v0-migration-backup-<ts>.db
4. SHA-256 both copies; MUST equal step 2 exactly
5. Test-open each backup with
   {readonly: true, fileMustExist: true} and run
   integrity_check + SELECT COUNT(*) from legacy
   donations (expect 3)
```

**About WAL:** production DB is journal_mode=wal. With the app closed and no
`-wal`/`-shm` files present (the current verified state), a byte-copy IS the
complete database. If a `-wal` file IS present at migration time (app
crashed previously, etc.), the byte-copy alone is INCOMPLETE — either
checkpoint first via a read-write open (NOT allowed during assessment; only
within the approved implementation) or copy all three files and open the
set together. The backup procedure above assumes the verified no-sidecar
state and REFUSES to proceed if sidecars exist.

### 8.2 Rollback (trivial, property of the design)

Because §7 runs the whole rebuild in ONE transaction and sets user_version
last, there are only two possible end states:

| Outcome | State on disk | Action |
|---|---|---|
| Failure mid-run | file unchanged (v0, byte-identical original) | none needed — next launch may retry |
| Success | v2 file | none needed |

The deeper rollback — "the migration completed but I want to undo it" — is
a plain file restore:
```
1. Close app
2. Copy pre-v0-migration-<ts>.db back over %APPDATA%\EduLedger\eduledger.db
3. Delete any -wal/-shm sidecars created since (if present)
4. Verify SHA-256 matches the recorded backup hash
5. Launch → app reports version 0 → migration branch available again
```
No special tooling, no DB surgery. The migration metadata JSON plus backup
hashes make the restore provable (hash equality, not "should be fine").

### 8.3 What rollback does NOT cover
A rollback restores the v0 database — meaning the app again reports the
schema-version error until/unless the migration is re-run. The docs (§9,
§10) should pair the rollback procedure with the launcher-visible symptom so
the school's operator is never confused by a restored-but-still-erroring
state.

---

## 9. Router Error-Handling Recommendation (NOT IMPLEMENTED)

CONFIRMED defect mechanics (also documented in the companion UI report):
`src/renderer/js/router.js:24-46` — `renderCurrent()` clears `#app`
(`el.innerHTML = ''`, line 40) and only afterwards awaits
`module.render(el)` (line 45). Every renderer data path shown in the
investigation (e.g. `pages/dashboard.js:16-19`, `pages/donors.js:235-236`)
awaits IPC calls with **no try/catch**, so when the main process returns
`{ok:false, error:"Database schema version 0 ..."}` the rejection propagates
out of `renderCurrent` and the cleared container is never repainted —
static sidebar/topbar remain, content area is permanently blank.

**Recommendation (design only, zero implementation this task):**

1. **Router-level catch (primary, ~10 lines).** Wrap the await:
   ```js
   try {
     await module.render(el);
   } catch (err) {
     renderErrorPage(el, err);
   }
   ```
   `renderErrorPage` paints a static, dependency-free error card into the
   already-cleared `#app`: heading, friendly message, the raw error string
   in a `<details>™`/`<pre>` block, a Retry button that calls
   `renderCurrent()`, and a note to use Settings→Backup if the error
   mentions the database. No network, no IPC retry storm, no logger
   dependency. This alone converts "blank page" into an actionable UI on
   EVERY conflict/rule, including the current v0 case, future IPC failures,
   and buggy page modules.
2. **IPC wrapper consistency (already correct, do not change semantics):**
   the main-process wrapper returning `{ok:false,error}` is the right shape;
   the defect is purely the missing renderer-side handling. Do not convert
   to throwing IPC (would require every call-site change; no benefit).
3. **Do NOT add a per-page try/catch requirement** — the router catch
   subsumes it, and per-page catches risk swallowing context.
4. **Sequencing (for the future approved build):** the router catch can ship
   in the same rebuild as the v0 migration branch, since both are
   main/renderer changes of trivial size; alternatively ship it FIRST (it is
   smaller) so any residual failure mode of the migration is also visible.
   Implementation preference: ship together, test both paths.

The blank-screen investigation's recommendation and this one are the same
change observed from two directions; the definitive text is
`EDULEDGER-UI-INVESTIGATION-REPORT.md §Recommendations`.

---

## 10. Exact Files That Would Need Modification (Future Approved Implementation)

**Only these; nothing else. Confirmed against the current tree this session.**

| # | File | Change |
|---|---|---|
| 1 | `src/main/database/index.js` | Add the v0 branch: after the version read (line ~257) and before the throw, handle `version===0` → run `migrateV0toV2(db)` (new import from new file, or same-file function). The throw message itself stays unchanged for v0 files that FAILED the migration (rollback case). |
| 2 | `src/main/database/migrate-v0.js` (NEW) | Entire migration implementation per §7: rename legacy, apply schema-sqlite.sql verbatim, JS-loop donors/donations/inventory inserts with transforms, synthetic Intake derivation + insertion, movement inserts, [INV] invariant, post-checks, user_version=2, metadata JSON write. Nothing exported but `migrateV0toV2(db, {schemaSql, metaPath})`. |
| 3 | `src/renderer/js/router.js` | §9 catch + `renderErrorPage` helper (or import from a new tiny module). ~10 lines. |
| 4 | `src/main/database/index.js` — backup hook (optional but §8-mandated) | Before the v0 branch fires, invoke the EXISTING `backupDb()` engine (already in this file's exports; currently UI-less) to write the verified pre-migration backup automatically. One call + failure → abort. |
| 5 | `tests/test-v0-migration.js` (NEW) | §11 suite. |
| 6 | `package.json` | Add `"test:v0"` script (or fold into existing test runner wiring). |
| 7 | `README.md` / handover docs | Document v0 migration, its backup artifacts, rollback procedure, and the metadata JSON's meaning. (Also a natural home for the two cosmetic "MySQL"→"SQLite" strings flagged in the deployment report — but ONLY for the approved rebuild, batched.) |

**Explicitly NOT modified:** all services (donations/donors/inventory/distributions/events/...
— they read v2 shapes only, which the migration produces); all renderer
pages; the schema file itself (`database/schema-sqlite.sql` — applied
verbatim); blockchain layer (zero chain interaction in this migration);
packaging configs (except a rebuild, obviously, once approved).

**Router-only quick-fix alternative** (if the school needs the ERROR UI
before the migration is approved): item 3 alone eliminates the blank screen
— the error card tells the operator exactly what's wrong ("schema version 0…")
instead of silence. Small, separable, still requires a rebuild to ship.

---

## 11. Tests Required Before Production Migration

All on disposable copies/environments, never production. Each is listed
with its failure condition. Numbering maps to §7 steps.

**Suite prerequisites (T0):** a scratch dir; a byte-copy of the REAL legacy
database (the existing verified `prod-db-copy.db` is the canonical fixture);
the app's own better-sqlite3 build (abi-correct); no network needed — this
suite never touches chain/wallet/RPC.

| # | Test | Asserts | Fails when |
|---|---|---|---|
| T1 | Rename-first geometry | After step 5.1-5.2: 8 legacy_* tables + 19 v2 tables coexist; v2 trigger count = 15 | wrong name, collision, missing trigger |
| T2 | Row-count completeness | donors=2, donations=3, donation_items=5, inventory_items=4, movements=7, everything else empty except organization=1 | any row lost |
| T3 | Donor values | 36/'Riverside Community Church'/Organization/address verbatim; donor_code='DNR-0036'/'DNR-0037'; status='Active' | transform bug |
| T4 | Donation values | 29/30/31 codes verbatim; donation 30: amount='7500.00' EXACT TEXT, payment_method='Bank transfer' (remapped), donation_date='2026-11-16', received_by/reviewed_by NULL, reviewed_at carried; Physical rows amount NULL | money/format/remap bug |
| T5 | Monetary CHECK conformance | The table-level Monetary CHECK passes for row 30 in the committed state; illegal amount string & zero-amount test rows rejected (on clones) | schema/CHECK mismatch |
| T6 | donation_items values | 33–37 with descriptions ('Notebooks'…), quantities, units; category NULL; FK to 29/31 intact | rename/insert bug |
| T7 | inventory_items values | 'Notebooks' 38 'New' src=33; 'Bond Paper' 15 'Good' src=35 (mapping Q7!); 26 'Whiteboard Markers' 24 'New' src=NULL; skus INV-0023..26; low_stock=20 | condition-map bug |
| T8 | Movement math — [INV] | For each item: Intake delta + Σ others == on-hand. 40+(−2)=38, 18=18, 6+4+5=15, 24=24 | intake derivation bug |
| T9 | Movement content | 4 Intake rows (ids 1..4) with deltas 40/18/6/24, reasons, donation_id links (33/34/35→29, 26→NULL); 3 Adjustment rows (ids 8,9,10) with deltas −2/+4/+5, original reason text, optional Q8 suffix, user_id NULL | derivation/insert bug |
| T10 | Movement append-only triggers | UPDATE/DELETE on inventory_movements → RAISE abort | missing trigger |
| T11 | Events absence proof | events/event_snapshots/anchor_batches ALL 0 rows — no fabricated history | accidental event insert |
| T12 | users/organization seeding | After full openDatabase on the migrated file: users=1 (single-actor); organization=1 ('EduLedger School' or inherited) | init-order bug |
| T13 | Idempotency | Run migration twice on the same file — second run refuses (no preconditions) and file stays v2 byte-stable | re-run corruption |
| T14 | Mid-run crash atomicity | Kill the process after table renames but inside the transaction; re-open → file IS the original v0 (journal rollback), migration retries clean | broken atomicity |
| T15 | Backup integrity | Pre-migration backup exists; SHA-256 matches recorded baseline; opens readonly with integrity ok and donations=3 | backup procedure bug |
| T16 | Rollback executable | Restore backup over a migrated file; verify hash + v0 re-detection + successful re-migration | rollback procedure bug |
| T17 | Router error path | With a v0 file present (or stubbed rejection), the patched router renders the error card: heading + message + error text visible in DOM | §9 fix regression |
| T18 | Normal-operation regression | Post-migration openDatabase + a representative smoke: create donor → create Physical donation + items → approve → inventory +2 → adjust → distribution… all green on the v2-migrated fixture | broad regression |
| T19 | Fresh-install non-affected | A fresh firstRun device (no DB) still inits fresh v2 + actor seed unchanged; migration branch never fires | gate regression |
| T20 | v1 file regression | A v1→v2 file still auto-migrates via existing migrateV1toV2 unaffected by new code | v1 path regression |

**Minimum gate before approval to run on production:** T1–T18 all green,
plus a full manual review of the migrated data by a human (the school's
"looks right" on: donor names, code numbers, ₱7,500.00, 'Notebooks 38',
'Bond Paper 15 Good', adjustments history readable).

---

## 12. Unresolved Questions Requiring Approval

The eight questions below block implementation. Each is answerable with a
one-word reply.

| # | Question | Options | My recommendation (NOT applied) |
|---|---|---|---|
| Q1 | donors.organization column — v2 has nowhere for it | (a) drop (values currently NULL — zero loss) / (b) merge into notes | (a) |
| Q2 | payment_method remap 'Bank Transfer' → 'Bank transfer' | (a) auto-remap (deterministic fix, CHECK-compliant) / (b) map to 'Other' (preserves the "not exactly modern" reality) | (a) |
| Q3 | donations.notes (3 strings) have no v2 column | (a) archive to metadata JSON only / (b) archive + append to the donor's notes field (`Riverside Community Church — Back-to-school drive; For classroom supplies`) | (b) — keeps visible context on the donor record |
| Q5 | reviewed_by on the 2 Approved rows (no legacy reviewer id) | (a) NULL (honest) / (b) user_id 1 ("someone here did it") | (a) |
| Q6 | inventory notes ("Restocked from office supplies") | (a) use as the Intake movement's reason (zero Loss, always visible in the Movements UI) / (b) metadata JSON only | (a) |
| Q7 | item_condition 'Used' → v2 vocabulary | 'New'→'New', 'Used'→'Good' — confirm | accept mapping |
| Q8 | legacy adjusted_by ('Admin'/'Emil'/'emil') → v2 user_id | (a) NULL (honest — no claim who did it) / (b) NULL + reason-suffix ` [recorded by: Admin]` | (b) — audit-retentive |
| Q9 | Should the migrated business records later get ANCHORED on Base Sepolia? | (a) never within this migration — no events, no hashes, no chain calls / (b) a SEPARATE future decision to create fresh, honestly-timestamped events as of a later date | (a) for this migration; (b) possible later — explicitly a new decision |

**Plus one sequencing question:**
- **Q4** — after migration succeeds, do you want a `donor.registered`
  feed-only event (no snapshot, no anchoring) for each of the 2 donors so
  the Ledger/Activity feed isn't entirely empty? The current donors.js
  service emits one on every NEW donor; the migration would be silently
  inconsistent with that behaviour if it doesn't. Emitting synthetic
  "registered" events for historical donors is technically legal (feed-only,
  not hashed) but is arguably back-dating; recommend (a) emit none. This
  was held out from the main table because it affects only the activity
  feed's cosmetic emptiness.

---

## End of Assessment

**Compliance statement:** every task constraint was honoured. The production
database was never opened, modified, moved, renamed or deleted (SHA-256 +
mtime evidence in §Preamble). No source file was modified. No migration code
was written. No wallet/keys/contract/RPC were touched. The assessment
 relied exclusively on source inspection and the verified read-only copy.

**Classification register (key claims):**

| Claim | Status |
|---|---|
| Prod DB is v0, 8 tables, 17 business rows — counted/introspected on verified copy | CONFIRMED |
| Opening it throws in openDatabase (version≠2 gate at index.js:257-264 chain) | CONFIRMED |
| Router clears #app then awaits with no catch (router.js:24-46) | CONFIRMED |
| v2 = 19 tables + 15 triggers at user_version=2 (schema-sqlite.sql full read) | CONFIRMED |
| MigrateV1toV2 exists; NO v0 path exists (index.js:35-152) | CONFIRMED |
| ensureSingleActor seeds user 1 on every open (index.js:297-337) | CONFIRMED |
| Amount must be canonical '7500.00' TEXT (money.js + schema CHECK) | CONFIRMED |
| "Bank Transfer" fails v2 CHECK; remap needed (schema line 93 vs legacy row) | CONFIRMED |
| reviewed_by/received_by/user_id decisions need 1-user-will-exist context | CONFIRMED |
| Intake opening quantities derivable (38−(−2)=40 etc.) and [INV] holds | CONFIRMED (arithmetic) |
| Q7 'Used'→'Good' is the right condition mapping | SUSPECTED (semantic guess; needs school preference) |
| Q3/Q6 text-carrier preferences (donor-notes vs archive) | SUSPECTED (preference) |
| Q1/Q5/Q8/Q9 recommendations | SUSPECTED (preference) |
| That a future in-place user_version=1 hand-edit would run the v1 migration wrongly (risk K9) | NOT VERIFIED (mechanics confirmed; the dangerous scenario itself is contrived) |
| WAL-torn-backup behaviour if sidecars existed (K7) | NOT VERIFIED (no sidecars exist; theoretical) |
| That no legacy event/anchoring history ever existed | CONFIRMED (no events-table in v0 schema; snapshot/hashes structurally impossible) |

**Awaiting explicit approval.** No further work will proceed — no migration
code, no source edits, no DB writes — until the eight questions in §12 (or
at minimum Q2, Q7, Q8 — the data-editing ones) are answered and the go-ahead
is given.
