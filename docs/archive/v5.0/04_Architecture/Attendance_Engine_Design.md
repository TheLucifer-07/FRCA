# Attendance Processing Engine Design

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-ATT-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 3 (Backend Lead) |
| **Intended Audience** | Backend, Frontend, QA Engineers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines the strict separation of the **six independent state axes**, allowed state transitions, evidence validation rules, non-penalization safeguards, and concurrency/versioning mechanisms of the Attendance Engine.

---

## 2. Six Independent State Axes (Never Merged)

| State Axis | Table Column | Allowed Values | Purpose |
| :--- | :--- | :--- | :--- |
| **1. Session Status** | `academic_sessions.session_status` | `SCHEDULED`, `COLLECTION_OPEN`, `AWAITING_REVIEW`, `COMPLETED`, `CANCELLED` | Tracks physical class lifecycle |
| **2. Verification Status** | `attendance_records.verification_status` | `UNVERIFIED`, `DEVICE_VERIFIED`, `LATE_FLAGGED`, `EXCUSED_BY_LEAVE`, `MANUAL_OVERRIDE`, `CONFLICTING_EVIDENCE` | Records *how* presence signal arrived |
| **3. Attendance Decision** | `attendance_records.attendance_decision` | `PENDING_REVIEW`, `PRESENT`, `ABSENT`, `LATE`, `EXCUSED`, `VOIDED` | Academic outcome for the student |
| **4. Review Status** | `attendance_records.review_status` | `NOT_REVIEWED`, `PROFESSOR_REVIEWED`, `CORRECTION_PENDING` | Tracks whether faculty inspected the record |
| **5. Approval Status** | `attendance_records.approval_status` | `DRAFT`, `APPROVED`, `REVISED` | Gates eligibility for official ECAP sync |
| **6. Synchronization Status** | `attendance_records.sync_status` (mirrored from outbox) | `NOT_QUEUED`, `QUEUED`, `SUBMITTED`, `CONFIRMED`, `UNKNOWN_OUTCOME`, `PARTIAL_SYNC`, `CONFLICT_DETECTED`, `BLOCKED_ECAP_LOCK`, `FAILED_ESCALATED` | Tracks external ECAP state independently |

---

## 3. Business-Rule Decision Matrix (Evidence -> Proposed Draft State)

| Roster Member? | Leave Approved? | Device/Credential Evidence? | Arrival Offset vs Start | Camera Occupancy Hint | Resulting `verification_status` | Resulting Draft `attendance_decision` | Can Auto-Approve Without Prof? |
| :---: | :---: | :---: | :---: | :---: | :--- | :--- | :---: |
| **No** | - | Yes | - | - | *(Rejected to warning log)* | *(Not inserted in session)* | **NO** |
| **Yes** | **Yes** | - | - | - | `EXCUSED_BY_LEAVE` | `EXCUSED` | **NO** (Prof confirms) |
| **Yes** | No | **Yes** (valid) | `<= grace_min` | Any (even `OFFLINE`) | `DEVICE_VERIFIED` | `PRESENT` | **NO** (Prof clicks Confirm) |
| **Yes** | No | **Yes** (valid) | `> grace_min` | Any | `LATE_FLAGGED` | `LATE` *(or policy)* | **NO** (Prof reviews) |
| **Yes** | No | **No** | - | High / Low / `OFFLINE` | `UNVERIFIED` | **`PENDING_REVIEW`** *(NEVER `ABSENT`)* | **BLOCKED (`422`)** |
| **Yes** | No | **Conflicting** | - | - | `CONFLICTING_EVIDENCE` | **`PENDING_REVIEW`** | **BLOCKED (`422`)** |

---

## 4. Safeguards Against Academic Corruption

1. **Wrong-Student Prevention:** Evidence lookup requires exact match on `ecap_student_id` or bound `credential_uid` verified inside `session_rosters` for that exact `session_id`. Name-string matching is forbidden.
2. **Wrong-Subject & Wrong-Period Prevention:** Device/kiosk payload must match `(classroom_id, session_id)` active at `captured_at_utc` within `[session_start - 10m, session_end]`. Stale sessions (`COMPLETED`/`CANCELLED`) reject evidence (`409`).
3. **Duplicate Record Prevention:** `UNIQUE (attendance_unit_id, student_id)` at PostgreSQL level.
4. **Unresolved Record Safeguard (`BR-001`):** `POST /sessions/{id}/approve` rejects the entire approval transaction (`422`) if **any** rostered student in the request remains `PENDING_REVIEW` (unless an explicit future policy permits partial submission while holding unresolved rows strictly out of `sync_outbox`).
5. **Immutable Versioning & Optimistic Concurrency:** Every approval/correction increments `attendance_records.version` and writes an immutable `attendance_record_versions` row inside the same transaction.

## 5. Diagrams & Revision History
- Sequence Diagram: [10_attendance_processing_sequence.mmd](./diagrams/10_attendance_processing_sequence.mmd)
- State Machine: [11_attendance_state_machine.mmd](./diagrams/11_attendance_state_machine.mmd)
- Correction Approval: [12_correction_approval_workflow.mmd](./diagrams/12_correction_approval_workflow.mmd)

| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 3 | Six-axis state separation, rule table, and anti-corruption invariants |
