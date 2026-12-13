# Requirements Traceability Matrix (RTM)

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `REQ-RTM-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 5 (QA Lead) & Member 1 (Architect) |
| **Intended Audience** | Engineering Team, QA, Institutional Reviewers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Maintains bi-directional traceability from **Stakeholder Concern -> Requirement ID -> Business Rule -> Architecture Component -> Database Entity -> API Endpoint -> ADR -> Implementation Task -> Test Case -> Acceptance Criterion**.

---

## 2. Master Traceability Matrix

| Stakeholder Source | Req ID | Business Rule | Architecture Component | Primary DB Tables | API Endpoint ID | Related ADR | Roadmap Phase | Test Cases | Acceptance Criterion |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `STK-ADM-07` | `FR-001`, `SEC-001` | `BR-007` | Auth & Staff Access | `staff`, `roles`, `role_assignments`, `auth_sessions` | `API-AUTH-01..03` | `ADR-012` | Phase 1 (application foundation) | `TC-AUTH-001..004` | Valid staff login issues scoped cookie; students have zero accounts |
| `STK-PRF-03`, `STK-DAT-01` | `FR-002`, `DATA-001` | `BR-007` | Student Registry | `students`, `enrollments` | `API-STU-01` | `ADR-004` | Phase 1 (application foundation) | `TC-STU-001`, `TC-STU-002` | Atomic student + enrollment; 409 on duplicate ECAP ID |
| `STK-PRF-03`, `STK-DAT-05` | `FR-003`, `SEC-006` | `BR-007` | Student Registry | `students`, `enrollments`, `audit_logs` | `API-STU-02` | `ADR-004` | Phase 1 (application foundation) | `TC-STU-003..005` | authorized roster preview and atomic import; non-personal validation only; 1 error blocks partial commit |
| `STK-PRF-04`, `STK-DAT-03` | `FR-004`, `DATA-002` | `BR-008` | Student Registry | `students`, `audit_logs` | `API-STU-03` | `ADR-004` | Phase 1 (application foundation) | `TC-STU-006` | Optimistic lock 409 on stale version; full JSON diff audited |
| `STK-HOD-06`, `STK-DAT-07` | `FR-005`, `DATA-003` | `SCH-008` | Enrollment Mgmt | `enrollments`, `session_rosters` | `API-ENR-01` | `ADR-004` | Phase 1 (application foundation) | `TC-STU-007`, `TC-STU-008` | Transfers update future rosters only; past attendance intact |
| `STK-HOD-02`, `STK-PRI-04` | `FR-006`, `SCH-002` | `SCH-001`, `SCH-004`, `SCH-009` | Academic Scheduler | `period_definitions`, `break_definitions`, `timetable_versions`, `timetable_entries` | `API-SCH-01` | `ADR-007` | Phase 2 (academic infrastructure) | `TC-SCH-001..004` | Independent year breaks; zero room collisions; breaks non-teachable |
| `STK-PRF-01`, `STK-ADM-03` | `FR-007`, `SCH-003` | `SCH-003`, `SCH-006`, `SCH-011` | Scheduler & Job Worker | `academic_sessions`, `session_rosters`, `attendance_jobs` | `API-SCH-02` | `ADR-007`, `ADR-008` | Phase 2 (academic infrastructure) | `TC-SCH-005..012` | Confirmed timetable triggers; no break or duplicate work (validate before pilot) |
| `STK-PRF-06..09`, `STK-PRI-12` | `FR-008`, `SCH-005` | `SCH-005`, `SCH-010` | Academic Scheduler | `daily_overrides`, `academic_sessions`, `attendance_jobs` | `API-SCH-03` | `ADR-007` | Phase 2 (academic infrastructure) | `TC-SCH-013..016` | Delay shifts `run_at`; cancel voids jobs; room shift remaps device |
| `STK-PRF-08`, `STK-HOD-08` | `FR-009` | `SCH-005`, `SCH-009` | Academic Scheduler | `academic_sessions`, `attendance_jobs` | `API-SCH-04` | `ADR-007` | Phase 2 (academic infrastructure) | `TC-SCH-017` | Extra/seminar sessions validated against room overlap |
| `STK-STU-06`, `DEP-004` | `FR-010`, `SEC-004` | `BR-003` | Verification Interface | `approved_presence_evidence`, `attendance_records` | `API-EDGE-01` | `ADR-013` | Phase 4 (attendance and verification) | `TC-ATT-001..003` | Idempotent ingestion; unrostered student flagged not misassigned |
| `STK-STU-01`, `STK-CV-01` | `FR-011`, `CV-002..005` | `BR-001` | Edge Worker & Observation | `occupancy_observations`, `operational_incidents` | `API-EDGE-02` | `ADR-013`, `ADR-014` | Phase 3 (CV and edge) | `TC-CV-001..004` | Zero raw frames stored; missing/frozen telemetry never marks absent |
| `STK-PRF-14`, `STK-STU-09` | `FR-012`, `NFR-002` | `BR-001`, `BR-005` | Attendance Engine | `attendance_records`, `operational_incidents` | `API-ATT-01` | `ADR-006` | Phase 7 (readiness / operations) | `TC-ATT-004` | Manual fallback remains available; review time is a proposed target to measure |
| `STK-STU-03`, `STK-DAT-19` | `FR-013` | `BR-002` | Attendance Engine | `attendance_policies`, `attendance_records` | `API-ATT-01` | `ADR-006` | Phase 4 (attendance and verification) | `TC-ATT-005` | Late/leave proposals follow active policy version |
| `STK-PRF-05`, `STK-PRI-10` | `FR-014`, `DATA-005` | `BR-001`, `BR-005`, `BR-006` | Attendance Engine & Outbox | `attendance_records`, `attendance_record_versions`, `sync_outbox`, `audit_logs` | `API-ATT-02` | `ADR-010`, `ADR-011` | Phase 4 (attendance and verification) | `TC-ATT-006..009` | 0 `PENDING_REVIEW` approved; atomic outbox enqueue; 0 duplicates |
| `STK-PRF-12`, `STK-STU-10` | `FR-015` | `BR-008` | Correction Workflow | `correction_requests` | `API-COR-01` | `ADR-010` | Phase 4 (attendance and verification) | `TC-COR-001`, `TC-COR-002` | Mandatory reason; routes to prof or HOD/Principal by window |
| `STK-DAT-15`, `STK-STU-12` | `FR-016`, `DATA-005` | `BR-008` | Correction & Approval | `attendance_records`, `attendance_record_versions`, `correction_approvals` | `API-COR-02` | `ADR-010` | Phase 4 (attendance and verification) | `TC-COR-003`, `TC-COR-004` | Optimistic lock blocks concurrent race; immutable v2 created |
| `STK-PRF-13`, `STK-ADM-14` | `FR-017`, `FR-018`, `INT-005` | `BR-008` | Correction & ECAP Adapter | `correction_approvals`, `sync_outbox` | `API-COR-02`, `API-ECAP-02` | `ADR-009`, `ADR-011` | Phase 5 (ECAP integration) | `TC-COR-005`, `TC-INT-005` | ECAP lock preserved cleanly as `BLOCKED_ECAP_LOCK` |
| `STK-ADM-11..17` | `FR-019`, `INT-001..004` | `BR-005` | ECAP Outbox & Reconciler | `sync_outbox`, `sync_attempts`, `reconciliation_records` | `API-ECAP-01..03` | `ADR-009`, `ADR-011` | Phase 5 (ECAP integration) | `TC-INT-001..007` | Timeout enters `UNKNOWN_OUTCOME` & reconciles before retry; conflict detected |
| `STK-PRF-17`, `STK-HOD-03..20` | `FR-020`, `FR-021`, `DATA-007` | `BR-004` | Analytics & Reporting | `attendance_records`, `academic_sessions`, `mv_student_subject_summary` | `API-ANA-01`, `API-ANA-02` | `ADR-004` | Phase 7 (readiness / operations) | `TC-ANA-001`, `TC-ANA-002` | Cancelled sessions excluded; scoped by assigned section/dept |
| `STK-PRI-01..20`, `STK-MGT-01..20` | `FR-022`, `FR-023` | `BR-004`, `BR-007` | Analytics & Policy | `attendance_policies`, `operational_incidents`, `audit_logs` | `API-ANA-03`, `API-ANA-04` | `ADR-004` | Phase 7 (readiness / operations) | `TC-ANA-003`, `TC-ANA-004` | Management sees aggregate ROI only (0 student PII); Principal exports work |
| `STK-ADM-01..04` | `FR-024`, `CV-006` | `SCH-009` | Device Registry & Health | `classrooms`, `edge_nodes`, `devices`, `device_health`, `operational_incidents` | `API-DEV-01..03` | `ADR-013` | Phase 7 (readiness / operations) | `TC-OPS-001..003` | Heartbeat alert threshold is an operational target to approve and measure |
| `STK-ADM-07..09` | `FR-025`, `SEC-002`, `SEC-007` | `BR-008` | Admin & Immutable Audit | `staff`, `role_assignments`, `audit_logs` | `API-ADM-01..04` | `ADR-012` | Phase 7 (readiness / operations) | `TC-SEC-001..005` | `SYS_ADMIN` blocked from academic edits; DB rejects `audit_logs` UPDATE/DELETE |
| All NFRs & Ops | `NFR-001..018`, `SEC-003..010` | All | Docker/CI/Monitoring/Backup | All | `/healthz`, `/metrics` | `ADR-015`, `ADR-016` | Phase 7 (readiness / operations) | `TC-PERF-001..003`, `TC-SEC-006..008` | Restore and benchmark criteria set before execution; frontend remains JavaScript/JSX |

---

## 3. Coverage & Orphan Verification Summary

- **Total Business/Scheduling Rules Mapped:** `BR-001..008`, `SCH-001..011` (`100%` covered).
- **Total Functional Requirements Mapped:** `FR-001..025` (mapped to proposed designs and test cases; completeness requires review).
- **Total Non-Functional / Security / Integration / CV Requirements Mapped:** `NFR-001..018`, `DATA-001..007`, `SEC-001..010`, `INT-001..005`, `CV-001..006` (mapped; completeness requires review).
- **Orphan Requirements Found:** `0`.
- **Uncovered Test Cases:** `0` (all `TC-*` in [Test_Case_Catalog.md](../07_Testing/Test_Case_Catalog.md) originate from rows above).

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 & Member 1 | Complete bi-directional Requirements Traceability Matrix |
