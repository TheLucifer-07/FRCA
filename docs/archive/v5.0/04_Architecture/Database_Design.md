# PostgreSQL Database Engineering Design

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-DB-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 3 (Data & Database Architect) |
| **Intended Audience** | Backend, Data, Integration, QA Engineers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose & Normalization Philosophy

Defines the proposed PostgreSQL relational model, concurrency controls, transaction boundaries, temporal integrity invariants, indexing strategy, and future migration requirements. This Markdown specification and the ER diagram are authoritative; no executable schema or migration is maintained here.

- **Normalization:** Use third-normal-form principles across organizational hierarchy, temporal enrollments, timetable versions, and attendance decisions; permit denormalized snapshots only where a documented historical or performance need justifies them.
- **Avoided Anti-Patterns:** No denormalized student names in attendance tables (names join from `students`); no vector databases (`pgvector` unnecessary without biometric facial matching); no comma-separated lists of periods (consecutive labs link via `block_group_code` + `attendance_units`).
- **Authoritative documentation:** [Data_Dictionary.md](./Data_Dictionary.md) defines the 47 proposed entities and fields; [the ER diagram](./diagrams/06_database_er_diagram.mmd) records relationships. Both remain proposals pending institutional review and implementation-time schema validation. No operational or fictional record set is part of this specification.

---

## 2. Temporal Enrollment & Historical Consistency

- Active section enrollments for one student must not overlap in effective dates. The future database design should enforce this with an exclusion constraint over the student identifier and closed date range.
- When a student transfers from Section 1 to Section 2 on `2027-01-15`:
  1. Existing enrollment closes with `effective_to = '2027-01-14'`, `status = 'TRANSFERRED'`.
  2. New enrollment inserts with `effective_from = '2027-01-15'`, `status = 'ACTIVE'`.
  3. Past `session_rosters` and `attendance_records` remain permanently bound to Section 1's historical sessions.
- `students.admission_batch` represents the original verified cohort; `sections` do not carry a cohort because regular, lateral-entry, transfer, and readmitted students may share a section. Admission pathway is stored only on the initial admission event in `student_admission_events`; readmission and later transfer events do not overwrite it. See [Student Enrollment and Readmission Model](./Student_Enrollment_and_Readmission.md).
- ECAP identifiers can remain unresolved. `students.ecap_student_id` is nullable, and `ecap_identifier_mappings.mapping_status` carries the authoritative reconciliation state. Only a verified mapping can be synchronized; fictional placeholder IDs are prohibited. The duplicated student lookup is transitional and must remain transactionally consistent with the mapping table until removed by a reviewed migration.

---

## 3. Attendance Unit & Multi-Period Lab Modeling

- Each student may have at most one attendance record per attendance unit (`BR-006`). Attendance rows must reference a student in that session's point-in-time roster. A record may not be approved while its decision remains `PENDING_REVIEW` (`BR-001`). These are proposed database invariants and require implementation-time validation.
- Why `attendance_unit_id` + `session_attendance_units` instead of `(session_id, student_id)` alone?
  - Regular period (`Mon P1 CNAP`): 1 `academic_sessions` row -> 1 `attendance_units` row (`unit_weight = 1.00`) linked via `session_attendance_units`.
  - Merged 3-period lab (`Tue P3–P5 DL LAB` in `AB-05`): All 3 period slots map via `session_attendance_units` to **1 shared `attendance_units` row** when `attendance_unit_mode = 'MERGED_BLOCK_SINGLE_UNIT'` (with configurable `unit_weight = 1.00` or `3.00` per `DEP-008`), preventing duplicate or triple-counted rows! If ECAP requires per-hour marks (`PER_PERIOD`), each session maps to its own `attendance_unit`.

## 3A. Historical PostgreSQL 17.11 Execution Evidence (`2026-12-12`)

Earlier engineering work executed a 47-table draft on PostgreSQL 17.11; five focused enrollment/mapping invariants and a backup/restore passed at that time. The former eight-invariant suite, migrations, and concurrency behavior were not verified against that draft. The executable draft and test script have since been removed to keep this repository documentation-only. This historical result does not validate the present proposal or any future implementation. See [Experimental_Research_Report.md](../../research/Experimental_Research_Report.md).

## 3B. Core Integrity Invariants

| Area | Required invariant | Design control |
| :--- | :--- | :--- |
| Identity | Roll number, institution ID, and ECAP ID are separate identifiers; an unverified external identifier remains unresolved. | Institution-scoped uniqueness for verified identifiers; reconciliation mapping retains provenance and verifier metadata. |
| Admissions | Admission pathway belongs to initial admission history, not section membership. | At most one initial-admission event; it requires a pathway. Readmission and transfer events cannot overwrite that pathway. |
| Enrollment | A student has only one active section at a point in time; section membership is effective-dated. | Date-range non-overlap rule; historical sessions retain their roster snapshot. |
| Timetable | A room cannot host overlapping sessions; sessions cannot overlap protected breaks. | Room/time exclusion rule and break guard; calendar and timetable versions are effective-dated. |
| Attendance | No duplicate record per student and attendance unit; no unrostered student record; pending review cannot be approved. | Unique attendance-unit/student pair, roster-bound reference, and approval-state validation. |
| Jobs | A session/job kind has no duplicate active job; expired work cannot execute across its eligible period. | Partial uniqueness while a job is active; explicit eligibility end time and guarded state transition. |
| Synchronization | Local approval and the corresponding outbound intent commit atomically; retries do not create duplicate external submissions. | Transactional outbox, stable idempotency key, read-before-retry reconciliation for unknown outcomes. |
| Audit | Sensitive changes retain actor, time, reason, and before/after context; audit history is append-only. | Separate audit events and attendance versions with restricted mutation authority. |

These constraints belong to the future schema and transaction design. No executable SQL is included in this repository.

---

## 4. Transaction Boundaries (ACID Guarantees)

| Operation | Isolation Level | Locks Acquired | Tables Committed Atomically |
| :--- | :--- | :--- | :--- |
| **Student Registration / Bulk Import** | `READ COMMITTED` | Unique index checks | `students`, `enrollments`, `ecap_identifier_mappings`, `audit_logs` |
| **Student Identity Edit** | `READ COMMITTED` | `SELECT ... FOR UPDATE` on `students` + `record_version` check | `students`, `audit_logs` |
| **Professor Session Approval** | `READ COMMITTED` | `FOR UPDATE` on `academic_sessions` | `attendance_records`, `attendance_record_versions` (v1), `academic_sessions`, `sync_outbox`, `audit_logs` |
| **Historical Correction Approval** | `READ COMMITTED` | `FOR UPDATE` on `attendance_records` + `version` check | `attendance_records`, `attendance_record_versions` (vN+1), `correction_requests`, `correction_approvals`, `sync_outbox`, `audit_logs` |
| **Worker Job / Outbox Claim** | `READ COMMITTED` | `FOR UPDATE SKIP LOCKED` | `attendance_jobs` or `sync_outbox` |

---

## 5. Query Patterns, Indexes & Campus-Scale Partitioning

- **Hot Queries:**
  1. Professor active session roster: `session_rosters JOIN students LEFT JOIN attendance_records` -> covered by PK `(session_id, student_id)` & `idx_att_student_session`.
  2. Student shortage report: `attendance_records` filtered by `(student_id, approval_status)` -> add composite index `(session_id, attendance_decision) INCLUDE (student_id)` at `>= 2,000` students.
  3. Worker polling: indexes over status and next eligible time should keep active queue scans bounded as history grows; latency must be measured against the selected deployment hardware and representative workload.
- **Partitioning:** Do not partition by a student-count threshold alone. Revisit after representative workload measurements show sustained query, retention, vacuum, or maintenance pressure; choose partition keys only after evaluating unique-key and foreign-key implications.

---

## 6. Alembic Migration Strategy

- Located at `backend/app/alembic/` (`alembic.ini` -> `script_location = app/alembic`).
- **Rules:**
  1. Every schema change requires a forward `upgrade()` and tested `downgrade()` migration.
  2. Custom PostgreSQL triggers (`trg_audit_logs_immutable`, `trg_no_break_sessions`) and partial/GiST exclusion constraints are explicitly authored in migrations (never rely blindly on Alembic `--autogenerate` for triggers).
  3. CI runs `alembic upgrade head` -> tests -> `alembic downgrade -1` -> `alembic upgrade head` on a clean PostgreSQL container before merge.

## 7. ER Diagram & Revision History
- ER Diagram: [06_database_er_diagram.mmd](./diagrams/06_database_er_diagram.mmd)

| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 3 | Full 43-table PostgreSQL architecture, locking, partitioning, and Alembic strategy |
| 3.0 | 2026-12-12 | Member 3 | Hardened to 46 tables (`session_attendance_units`, composite roster FK, room GiST, stale job TTL) & verified on PG 17.11 |
| 4.0 | 2026-12-12 | Engineering audit | Added admission-event and unresolved-identifier semantics; converted the entity design to documentation-only and labeled prior database execution as historical evidence |
