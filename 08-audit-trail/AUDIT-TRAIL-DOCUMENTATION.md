# EduLedger — Audit Trail Documentation

**Date:** 2026-12-04
**Applies to:** EduLedger 0.1.0 (Electron 33.4.11 + SQLite + Base Sepolia)
**Basis:** the implemented application at commit `301ba5e` and its verified regression suites

This document explains the application's built-in audit surface: what is recorded, where it lives, how it is protected against silent change, and how each part maps to the audit requirement of the final-defense guidelines (Section XV-B).

---

## 1. The three audit layers

EduLedger records activity at three distinct layers, each answering a different question:

| Layer | Question it answers | Storage | Where a user sees it |
|---|---|---|---|
| **Operational records** | What happened? (who was donated what, what was distributed) | SQLite tables (`donors`, `donations`, `donations_items`, `inventory`, `beneficiaries`, `distributions`, …) | The nine application pages |
| **In-application event log** | What did the application do, and when? | `events` + snapshot tables, plus the activity-log support tables | `#/activity-log` page (read-only) |
| **Cryptographic/batch layer** | Can anyone silently change what happened? | `events` (SHA-256 event hash), `snapshots` (canonical privacy-filtered JSON), `batches` (Merkle root), `anchor_transactions` (tx_hash, block_number) | `#/blockchain` page + BaseScan links |

## 2. Event generation — what becomes auditable

Eligible operational activities automatically create an event row at the moment they are confirmed in the UI:

- **Donation approval** creates one event.
- **Distribution completion** creates one event.

Each event row stores:

1. `event_type` (from the event catalogue of supported types);
2. the **event hash** — SHA-256 over a *canonical, privacy-filtered snapshot* of the record (`services/hashing.js`; snapshot construction is deterministic, so the same data always yields the same hash);
3. the snapshot itself (kept locally for recomputation; **not** published on-chain).

Donor registration alone is deliberately *not* an eligible event — it is a profile, not an activity (documented honestly in the defense study guide and both manuals).

## 3. The in-app Activity Log page

Route `#/activity-log` is a **read-only** view of the in-app event/audit log. It exposes:

- the recorded eligible events, with type, source record, timestamp;
- batch history with statuses;
- anchoring outcomes where applicable.

It exposes no edit, delete, or replay controls — an audit view must not offer ways to change what it audits. The page reads exclusively through the same allowlisted IPC read channels as every other page.

## 4. Tamper-evidence mechanics (the Merkle layer)

```
event row ──SHA-256──▶ event_hash ──┐
event row ──SHA-256──▶ event_hash ──┤ grouped into batch
event row ──SHA-256──▶ event_hash ──┘
                                     ▼
                          Merkle tree ─▶ merkle_root  (batch: pending)
                                     │ Verify   (local recompute)
                                     │ Anchor   (explicit authorisation, wallet-signed)
                                     ▼
                          anchor_transactions (tx_hash, block) → batch: anchored/confirmed
```

- **Verify** recomputes the Merkle root from local snapshot data and compares it with the stored/anchored root. A mismatch means local records changed after the hash was taken.
- **Anchor** writes the root to the `EduLedgerAnchor` contract on Base Sepolia (testnet). Each anchoring is a public blockchain transaction — independently inspectable forever at `https://sepolia.basescan.org/tx/<tx_hash>` from the batch page's "View on BaseScan" link.
- **Confirm** records the matched receipt (tx_hash, block_number) into `anchor_transactions`.

Batch states: `pending → anchored → confirmed`. Anchoring runs a preflight check first (network reachable, chain id, contract code, wallet, funds) and requires explicit authorisation — nothing is ever submitted automatically.

## 5. Data minimisation in the audit trail (privacy)

The hash covers a **privacy-filtered projection** of each record: identity/personal detail stays local, while the on-chain artefact is only the Merkle root. Consequences, stated honestly:

- The blockchain proves the *integrity* of what was recorded, not the *truthfulness* of the original entry, and does not reveal personal data.
- Full detail is recoverable only from the local database — which is why Database backup & restore (Settings) matters, and why a restore must be reconciled against anchored batches (see Administrator Manual supplement §2).

## 6. Attribution — who performed an action

The application implements a **single-actor model**: one authorised school administrator (database row id 1). Every state-changing IPC write is stamped by the **main process** with the acting user id (the renderer cannot alter it). Attribution in the audit layer therefore means "the authorised school administrator performed this via EduLedger on this machine at this Philippine-local timestamp" — accurate to the deployment model, stated without pretending to be a multi-user log.

## 7. Mapping to the guidelines' audit-trail requirement

| Audit characteristic (Section XV-B context) | Where EduLedger provides it |
|---|---|
| Records of actions performed | Operational tables + automatically generated eligible events at approval/completion |
| Timestamps | Philippine-time aware timestamps on records and events (`services/ph-date.js`) |
| Attribution | Main-process user-id stamping (single-actor, user id 1) |
| Immutability / tamper evidence | SHA-256 event hashes → Merkle batches → on-chain anchoring of roots (BaseScan-verifiable) |
| In-app audit visibility | Read-only `#/activity-log` page; `#/blockchain` page for hashes/batches/transactions |
| Independent third-party verifiability | Public testnet transactions viewable via BaseScan explorer links |
| Privacy in the audit trail | Privacy-filtered snapshots; only hashes/roots leave the machine |

## 8. Verified behaviour supporting this documentation

- `test-hashing.js`, `test-anchoring.js`, `test-blockchain.js` — Merkle/hash/anchor behaviour (all passing, 2026-12-03).
- `test-stage-a-controls.js` — real-renderer walk of all pages incl. the read-only Activity Log page (53/0).
- Deployment-period verification at the partner school (executing the BC-series test cases in the approved testing plan) will exercise this audit surface in real use; results go in the Test Execution Record when they exist.
