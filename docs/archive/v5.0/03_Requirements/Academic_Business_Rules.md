# Academic Business Rules & Scheduling Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `REQ-RULES-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (Pending HOD/Principal Confirmation on Policy Items) |
| **Document Owner** | Member 3 (Backend & Scheduling Lead) |
| **Intended Audience** | Backend, Frontend, QA Engineers, HOD, Principal |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines the authoritative academic calendar hierarchy, timetable rules, attendance initiation offsets, precedence rules, and immutable business invariants (`BR-*` and `SCH-*`). Preserves the supplied AI & DS III B.Tech Sem II Section 1 timetable verbatim while surfacing unresolved institutional policies.

---

## 2. Supplied Pilot Timetable Baseline (`Asia/Kolkata`)

- **Metadata Discrepancy Flagged (`DEP-010`):** Source timetable header specifies **Department: AI & DS**, **III B.Tech, II Semester, Section 1**, **2023 Admitted Batch**, **Academic Year 2025–2026**, and **Effective Date: 07 December 2026 (07.12.2026)**. Both values are preserved in `timetable_versions.metadata_notes` and flagged for departmental clarification before live activation.
- **Subject Abbreviations Preserved Unexpanded:** `CNAP`, `CNS`, `DL`, `SPM`, `NLP`, `DM`, `DL LAB`, `Weekly`, `Technical Paper Writing`, `Soft Skills`, `Sports`, `Counselling`.

### 2.1 Daily Period & Break Grid (Pilot Section)

| Slot | Start (`IST`) | End (`IST`) | Duration | Default Attendance Trigger (`start + 15 min`) | Eligible? |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Period 1 (`P1`)** | `08:30` | `09:20` | 50 min | **`08:45`** | Yes |
| **Period 2 (`P2`)** | `09:20` | `10:10` | 50 min | **`09:35`** | Yes |
| **Morning Break** | `10:10` | `10:35` | 25 min | **Disabled** | **No** |
| **Period 3 (`P3`)** | `10:35` | `11:25` | 50 min | **`10:50`** | Yes |
| **Period 4 (`P4`)** | `11:25` | `12:15` | 50 min | **`11:40`** | Yes |
| **Period 5 (`P5`)** | `12:15` | `13:05` | 50 min | **`12:30`** | Yes |
| **Lunch Break** | `13:05` | `14:05` | 60 min | **Disabled** | **No** |
| **Period 6 (`P6`)** | `14:05` | `14:55` | 50 min | **`14:20`** | Yes |
| **Period 7 (`P7`)** | `14:55` | `15:45` | 50 min | **`15:10`** | Yes |

### 2.2 Weekly Timetable Matrix

| Day | P1 (`08:30`) | P2 (`09:20`) | P3 (`10:35`) | P4 (`11:25`) | P5 (`12:15`) | P6 (`14:05`) | P7 (`14:55`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MON** | CNAP | CNS | DL | SPM | NLP | DM | DM |
| **TUE** | CNS | DL | DL LAB *(AB-05)* | DL LAB *(AB-05)* | DL LAB *(AB-05)* | NLP | CNAP |
| **WED** | Weekly | Weekly | CNAP | CNS | NLP | DL | SPM |
| **THU** | DL | CNAP | NLP *(AB-04)* | NLP *(AB-04)* | NLP *(AB-04)* | SPM | CNS |
| **FRI** | Technical Paper Writing | Technical Paper Writing | DM | NLP | SPM | NLP | Sports |
| **SAT** | Soft Skills | Soft Skills | CNAP | DM | DM | SPM | Counselling |

- **Location Overrides:** Tuesday `DL LAB` (P3–P5) is scheduled in room **`AB-05`**. Thursday `NLP` (P3–P5) is scheduled in room **`AB-04`** (formal event type pending confirmation).

---

## 3. Core Business & Scheduling Rules

### 3.1 Business Invariants (`BR-*`)
| Rule ID | Title | Specification |
| :--- | :--- | :--- |
| `BR-001` | **No Automatic Absence on Non-Detection** | Missing CCTV occupancy or missing automated individual verification MUST result in `PENDING_REVIEW`, never automatic `ABSENT`. |
| `BR-002` | **Policy-Driven Late/Leave Rules** | Late arrival (e.g., 16 min), early departure, and authorized medical/academic leave follow versioned `attendance_policies` rows rather than hardcoded thresholds. |
| `BR-003` | **Accessible Verification Guarantee** | Every student must have an accessible non-biometric verification pathway (glasses/masks/accessibility). |
| `BR-004` | **Configurable Multi-Period & Special Slot Units** | `attendance_unit_mode` (`PER_PERIOD`, `MERGED_BLOCK_SINGLE_UNIT`, `NON_TRACKED`) is configurable per subject/timetable block until ECAP unit rules (`DEP-008`) are confirmed. |
| `BR-005` | **Explicit Professor Approval Before Official Sync** | Automated evidence only proposes `PRESENT`/`PENDING_REVIEW`; records enter `sync_outbox` **only** after explicit faculty approval (`APPROVED`). |
| `BR-006` | **One Official Record Per Student Per Attendance Unit** | Enforced by PostgreSQL `UNIQUE (attendance_unit_id, student_id)`. |
| `BR-007` | **No Student Portal** | Students have zero user accounts/logins; official visibility remains exclusively in ECAP. |
| `BR-008` | **Audit Immutability** | Corrections append new `attendance_record_versions` and `audit_logs` rows; historical rows are never silently overwritten or deleted. |

### 3.2 Scheduling Rules (`SCH-*`)
| Rule ID | Title | Specification |
| :--- | :--- | :--- |
| `SCH-001` | **Calendar Precedence Hierarchy** | Session resolution follows strict precedence: `1. Daily Approved Override` > `2. Institutional/Dept Holiday or Exam Calendar` > `3. Effective-Dated Section Timetable Version` > `4. Academic-Year Period/Break Template`. |
| `SCH-002` | **Section & Academic-Year Schedule Isolation** | Period timings and break windows belong to `(academic_year_id, department_id, section_id)` schedule templates — never a single global singleton. |
| `SCH-003` | **Initiation Offset Formula** | `trigger_at = COALESCE(actual_start_at, scheduled_start_at) + INTERVAL '15 minutes'` (default `offset_minutes = 15`, configurable per policy). |
| `SCH-004` | **Break-Time Job Prohibition** | Breaks (`is_break = true`) have no `academic_sessions` generated and trigger creation is blocked at both application service and PostgreSQL `CHECK` constraint levels. |
| `SCH-005` | **Substitutions & Extra Sessions** | Authorized staff can assign `substitute_faculty_id`, change `classroom_id`, delay `actual_start_at`, or create `EXTRA` / `SPECIAL_EVENT` sessions with room-conflict checking. |
| `SCH-006` | **Multi-Period Block Grouping** | Consecutive identical slots (e.g., Tue `DL LAB` P3–P5, Thu `NLP` P3–P5, Mon `DM` P6–P7, Fri `Technical Paper Writing` P1–P2, Sat `Soft Skills` P1–P2) link via `block_group_id` and generate either 1 merged `attendance_unit` or N per-period units per configured `attendance_unit_mode`. |
| `SCH-007` | **Collection vs Approval Separation** | `trigger_at` starts evidence collection (`COLLECTION_OPEN`); `collection_deadline` and `approval_deadline` are distinct configurable timestamps. |
| `SCH-008` | **Elective & Section Roster Binding** | Core subjects bind `enrollments` by `(section_id, semester_id)`; elective subjects bind `student_subject_enrollments` for the effective session date. |
| `SCH-009` | **Room Conflict Prevention** | Overlapping `SCHEDULED`/`ACTIVE` sessions in the same `classroom_id` are rejected via PostgreSQL exclusion/overlap validation. |
| `SCH-010` | **Holiday / Cancellation Cascade** | Declaring a holiday or cancelling a session transitions affected `academic_sessions` to `CANCELLED`, cancels `PENDING` jobs in `attendance_jobs` within the same DB transaction, and excludes the session from percentage denominators. |
| `SCH-011` | **Duplicate Job Prevention & Restart Recovery** | Partial unique index `uq_active_job_per_session_type` prevents duplicate `COLLECT_ATTENDANCE` jobs; crashed worker leases (`locked_until < NOW()`) are reclaimed automatically. |

---

## 4. Mandatory Worked Scheduling Examples

1. **Monday `CNAP` (P1):** Regular single period (`08:30–09:20`), Lecture Room. `trigger_at = 08:45 IST`. Generates 1 `attendance_unit`, roster = 70 active section students.
2. **Tuesday `DL LAB` (P3–P5, `AB-05`):** Spans `10:35–13:05` (150 min) in room `AB-05`. Under default `MERGED_BLOCK_SINGLE_UNIT` mode (configurable per `DEP-008`), creates 1 `block_group` with `trigger_at = 10:50 IST` (`10:35 + 15 min`), resolving `AB-05`'s registered devices (or manual mode if `AB-05` has no CCTV). If configured as `PER_PERIOD`, triggers at `10:50`, `11:40`, `12:30`.
3. **Thursday `NLP` (P3–P5, `AB-04`):** Spans `10:35–13:05` in room `AB-04`. Marked `event_type_pending_confirmation = true` in seed metadata (`DEP-008`); triggers at `10:50 IST` using `AB-04` device mapping.
4. **Friday `Sports` (P7, `14:55–15:45`):** Outdoor/non-classroom activity (`room = GROUND/UNASSIGNED`). `cv_observation_enabled = false`, `attendance_unit_mode` configurable (`NON_TRACKED` or `MANUAL_ONLY`); if tracked, professor/coach marks manually without expecting CCTV.
5. **Saturday `Counselling` (P7, `14:55–15:45`):** Configurable slot (`MANUAL_ONLY` or `NON_TRACKED` per `DEP-008`); faculty mentor confirms attendance manually if tracked.
6. **Delayed Class:** Monday `CNS` (P2, `09:20–10:10`) delayed by professor to `actual_start_at = 09:30` via approved override at `09:15`. Scheduler recalculates `trigger_at = 09:30 + 15 min = 09:45 IST` and updates the pending `attendance_jobs.run_at` atomically.
7. **Cancelled Class:** Unexpected college holiday declared at `10:00` for afternoon periods (`P6–P7`). Transaction marks `academic_sessions` (`P6`, `P7`) `CANCELLED`, marks queued `attendance_jobs` `CANCELLED`, and ensures zero absence records are created or counted in student denominators.
8. **Classroom Substitution:** Monday `DL` (P3, `10:35–11:25`) moved from Lecture Room to `AB-04` via daily override. Session updates `classroom_id = AB-04`; at `10:50`, edge worker queries `AB-04`'s camera/verification device instead of Lecture Room's camera.
9. **Different-Year Lunch Schedule:** II B.Tech Section 1 has Lunch Break `12:15–13:15` and Period 5 `13:15–14:05`, while III B.Tech Section 1 has Period 5 `12:15–13:05` and Lunch Break `13:05–14:05`. Because `academic_sessions` are generated from each section's own `schedule_template_id`, at `12:30` III B.Tech P5 triggers normally while II B.Tech is in Lunch Break (`Disabled`).

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 3 | Formalized timetable baseline, precedence, 19 rules, and 9 worked scenarios |
