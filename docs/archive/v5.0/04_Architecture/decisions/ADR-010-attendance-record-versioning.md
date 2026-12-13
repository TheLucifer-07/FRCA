# ADR-010: Immutable Attendance Record Versioning & Optimistic Concurrency

- **ADR Identifier:** `ADR-010`
- **Title:** Preserve Full Correction History via `attendance_record_versions` and Row Version Locking
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
Academic audits, student disputes, and concurrent correction approvals require proving who changed an attendance mark, when, why, and from what previous value — without silent overwrites or lost updates.

## Requirements
`DATA-005`, `BR-008`, `FR-014`, `FR-016`, `NFR-018`.

## Alternatives Considered
1. **Current-state table (`attendance_records` w/ `version`) + append-only `attendance_record_versions`**
2. In-place `UPDATE` on `attendance_records` with only generic `audit_logs`
3. Pure Event Sourcing (replaying events to compute every percentage)

## Evaluation Criteria
Fast analytics queries, unambiguous point-in-time proof, optimistic conflict detection (`409`), implementation simplicity.

## Decision
Maintain current effective state in `attendance_records` (with integer `version` column for optimistic concurrency) paired with an immutable `attendance_record_versions` history table written in the same transaction.

## Justification
Preserves a reviewable decision history. Query and storage costs must be measured against the approved workload before selecting partitioning or retrieval strategy.

## Consequences
- **Positive:** Prevents silent overwrites and lost-update races; fast analytics reads.
- **Negative:** ~280 bytes extra storage per version (~4.6 GB/yr at 11k scale).
- **Security / Ops:** Coupled with `audit_logs` immutable DB trigger.

## Risks & Reconsideration
- **Reconsideration:** Partition `attendance_record_versions` by academic year when exceeding 5M rows.

## References
- `Database_Design.md`, `Attendance_Engine_Design.md`.
