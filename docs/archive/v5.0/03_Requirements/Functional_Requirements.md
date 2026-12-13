# Functional Requirements Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `REQ-FUNC-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Entire 5-Member Engineering Team |
| **Intended Audience** | Backend, Frontend, CV, Integration, QA Engineers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Provides implementation-grade functional specifications (`FR-001` to `FR-025`) covering all workflows across Staff Auth, Student Registry, Academic Scheduling, Edge/Verification Evidence, Attendance Review, Corrections, ECAP Synchronization, Analytics, and Infrastructure Administration. Every requirement includes preconditions, trigger, inputs, workflows, validation, authorization, outputs, postconditions, failure behavior, priority, acceptance criteria, and test case links.

---

## 2. Authentication & Access (`FR-001`)

### `FR-001`: Staff Authentication, Session Management & Role Context
- **Source Stakeholder:** All Staff Roles (`STK-ADM-07`, `STK-PRF-19`, `STK-HOD-18`)
- **Business Justification:** Prevents unauthorized access to student PII and attendance approvals while keeping zero student accounts.
- **Preconditions:** Active `staff` account with >=1 active `role_assignment`; MFA enrolled if policy requires (`HOD`/`PRINCIPAL`/`ADMIN`).
- **Trigger:** Staff submits credentials on `/login` (`POST /api/v1/auth/login`).
- **Input:** `{ username_or_email, password, totp_code? }`.
- **Main Workflow:** Verify Argon2id hash -> verify account `ACTIVE` -> verify TOTP if enabled -> issue short-lived JWT access cookie (`HttpOnly`, `Secure`, `SameSite=Lax`, 15 min) + opaque refresh token hash in DB (8 hr) -> load scoped roles -> return staff profile & permitted workspace routes -> write `AUTH_LOGIN_SUCCESS` audit event.
- **Alternative Workflows:** Invalid credentials increment failed counter; >=5 consecutive failures in 15 min apply exponential lockout (`15 min`) and log `AUTH_LOCKOUT`.
- **Validation Rules:** Email/staff code format; non-empty password; 6-digit TOTP when MFA active.
- **Authorization Rules:** Public login endpoint (rate-limited 10 req/min/IP); student credentials do not exist.
- **Expected Output:** `200 OK` with `{ staff_id, full_name, roles[], scopes[] }`.
- **Postconditions:** Refresh token session persisted; `last_login_at` updated.
- **Failure Behaviour:** `401 Unauthorized` (generic message, no user enumeration) or `423 Locked`.
- **Dependencies:** `SEC-001`, `API-AUTH-01`.
- **Priority:** **P0**
- **Acceptance Criteria:** Locked accounts blocked; expired tokens rejected; role scopes returned accurately.
- **Related Test Cases:** `TC-AUTH-001`..`TC-AUTH-004`.

---

## 3. Student Registry & Enrollment (`FR-002` to `FR-005`)

### `FR-002`: Individual Student Registration
- **Source Stakeholder:** Professor (`STK-PRF-03`), Data Engineer (`STK-DAT-01..04`)
- **Business Justification:** Allows authorized registration while preserving unresolved identifiers and distinct admission history.
- **Preconditions:** Professor/HOD authenticated; target `section_id` and `academic_year_id` exist.
- **Trigger:** Staff submits New Student form (`POST /api/v1/students`).
- **Input:** `{ official_student_id?, ecap_student_id?, roll_number, full_name, admission_batch, verified_admission_event, academic_year_id, semester_id, section_id, effective_from }`. ECAP and official identifiers may remain unresolved until matched to an authorized institutional source; they must not be fabricated.
- **Main Workflow:** Validate unique available institutional identifiers and `roll_number` -> create `students` row (`PENDING_ID_CHECK` until authoritative reconciliation) -> record an initial admission event only when supported by an authorized source -> create effective-dated `enrollments` row -> append `audit_logs`.
- **Alternative Workflows:** Duplicate `ecap_student_id` or `roll_number` returns `409 Conflict` with conflicting record reference (no overwrite).
- **Validation Rules:** Non-empty `roll_number`, `full_name` (2–120 chars), valid section FK. ECAP/institution IDs may be unresolved; any supplied ID must match an authorized source and be unique.
- **Authorization Rules:** `student:create_import` within assigned section (Professor) or department (HOD).
- **Expected Output:** `201 Created` with created `student_id` and `record_version = 1`.
- **Postconditions:** Student appears on eligible future session rosters from `effective_from` only after required identity and enrollment checks pass.
- **Failure Behaviour:** Transaction rolls back completely if enrollment insert fails.
- **Dependencies:** `DATA-001`, `DATA-002`, `API-STU-01`.
- **Priority:** **P0** | **Acceptance Criteria:** No duplicate verified identifiers; unresolved mappings are explicit; atomic student+event+enrollment insert. | **Test Cases:** `TC-STU-001`, `TC-STU-002`.

### `FR-003`: Bulk Excel/CSV Student Roster Import
- **Source Stakeholder:** Professor (`STK-PRF-03`), Data Engineer (`STK-DAT-05`, `STK-DAT-06`)
- **Business Justification:** Enables onboarding all 70 pilot students cleanly without manual entry errors.
- **Preconditions:** Valid `.csv` or `.xlsx` (<= 5 MB, <= 2,000 rows/file) matching template schema.
- **Trigger:** Staff uploads file (`POST /api/v1/students/import?dry_run=true|false`).
- **Input:** Multipart file + target `{ academic_year_id, semester_id, section_id }`.
- **Main Workflow:** Parse safely (prevent CSV formula injection `=`, `+`, `-`, `@` and XML XXE in `.xlsx`) -> validate all rows (`missing fields`, `intra-file duplicate roll_number/ecap_id`, `DB conflicts`, `invalid dept`) -> if `dry_run=true`, return preview report -> if `dry_run=false` and `error_count == 0`, bulk insert inside single DB transaction -> log `STUDENT_BULK_IMPORT`.
- **Alternative Workflows:** If any row fails validation, **reject batch commit** (all-or-nothing atomic mode) and return downloadable JSON/CSV row-level error report (`row_number`, `field`, `error_code`, `message`).
- **Validation Rules:** Exact header match; unique `ecap_student_id` & `roll_number`; sanitized text cells.
- **Authorization Rules:** `student:create_import` within scope.
- **Expected Output:** `200 OK` (dry-run) or `201 Created` (`imported_count: 70`) or `422 Unprocessable Entity` with error list.
- **Postconditions:** 70 students + 70 active enrollments committed atomically.
- **Failure Behaviour:** Zero partial imports on error; malformed/macro Excel rejected (`400`).
- **Dependencies:** `DATA-002`, `SEC-006`, `API-STU-02`.
- **Priority:** **P0** | **Acceptance Criteria:** An authorized roster can be previewed before commit; duplicate or invalid rows are reported by source row and field; the proposed latency target requires later measurement. | **Test Cases:** `TC-STU-003`..`TC-STU-005`.

### `FR-004`: Audited Student Identity Modification & Optimistic Locking
- **Source Stakeholder:** Professor (`STK-PRF-04`), Data Engineer (`STK-DAT-03`)
- **Business Justification:** Fixes spelling mistakes or ID corrections without losing attendance history or silent tampering.
- **Preconditions:** Student exists; caller holds current `record_version`.
- **Trigger:** `PATCH /api/v1/students/{student_id}`.
- **Input:** `{ full_name?, roll_number?, ecap_student_id?, reason, expected_version }`.
- **Main Workflow:** Lock student row -> verify `record_version == expected_version` -> if `ecap_student_id` changed, mark `verification_status = REVALIDATION_REQUIRED` -> increment `record_version` -> write before/after JSON diff to `audit_logs`.
- **Alternative Workflows:** Stale `expected_version` returns `409 Conflict`.
- **Validation / Auth:** Mandatory `reason` (>=10 chars); `student:update_identity` in scope.
- **Expected Output:** `200 OK` with updated record & new `record_version`.
- **Postconditions:** Historical attendance stays linked to immutable `student_id` UUID.
- **Failure Behaviour:** Rollback on constraint conflict; stale version never overwrites newer edit.
- **Dependencies:** `DATA-002`, `API-STU-03`. | **Priority:** **P1** | **Test Cases:** `TC-STU-006`.

### `FR-005`: Temporal Section Transfers, Elective Rosters & Semester Progression
- **Source Stakeholder:** HOD (`STK-HOD-06`, `STK-HOD-19`), Professor (`STK-PRF-11`), Data Engineer (`STK-DAT-07..10`)
- **Business Justification:** Moving a student between sections or electives must update future rosters without rewriting past sessions.
- **Preconditions:** Student has active enrollment; target section/subject exists.
- **Trigger:** HOD submits transfer (`POST /api/v1/enrollments/transfer`) or elective binding (`POST /api/v1/enrollments/electives`).
- **Input:** `{ student_id, target_section_id, effective_date, reason }`.
- **Main Workflow:** Close prior enrollment (`effective_to = effective_date - 1 day`, `status = TRANSFERRED`) -> insert new enrollment (`effective_from = effective_date`, `status = ACTIVE`) -> regenerate `session_rosters` **only** for future `SCHEDULED` sessions on/after `effective_date` -> audit event.
- **Alternative Workflows:** Overlap check prevents two active primary section enrollments on overlapping dates (`EXCLUDE USING gist` / service check).
- **Expected Output:** `200 OK` with closed & new enrollment IDs.
- **Postconditions:** Past finalized sessions retain original section roster; future sessions show updated roster.
- **Failure Behaviour:** Rejects past-dated transfer overlapping locked attendance unless escalated override.
- **Dependencies:** `DATA-003`, `SCH-008`, `API-ENR-01`. | **Priority:** **P1** | **Test Cases:** `TC-STU-007`, `TC-STU-008`.

---

## 4. Academic Scheduling & Session Management (`FR-006` to `FR-009`)

### `FR-006`: Effective-Dated Timetable & Break Configuration
- **Source Stakeholder:** HOD (`STK-HOD-02`), Principal (`STK-PRI-04`), Data Engineer (`STK-DAT-11..12`)
- **Business Justification:** Supports independent break/lunch timings across academic years and safe mid-semester timetable revisions.
- **Preconditions:** Institution, department, academic year, semester, section, periods, subjects, classrooms exist.
- **Trigger:** HOD/Principal publishes timetable version (`POST /api/v1/timetables/versions`).
- **Input:** `{ schedule_template_id, section_id, effective_from, effective_to?, entries[], metadata_notes }`.
- **Main Workflow:** Validate zero time overlaps within section & zero classroom collisions across sections -> validate `period_definition.is_break == false` for all teaching entries -> save `timetable_versions` (`status = ACTIVE` or `DRAFT`) -> record `AY` metadata flags.
- **Alternative Workflows:** Publishing a new version for `effective_from` closes previous version's `effective_to = effective_from - 1 day`.
- **Authorization Rules:** `timetable:manage_version` (HOD for dept, Principal for institution).
- **Expected Output:** `201 Created` with versioned timetable ID.
- **Failure Behaviour:** `409 Conflict` if classroom double-booked at same day/period.
- **Dependencies:** `SCH-001`, `SCH-002`, `SCH-004`, `SCH-009`, `API-SCH-01`. | **Priority:** **P0** | **Test Cases:** `TC-SCH-001`..`TC-SCH-004`.

### `FR-007`: Automated Daily Academic Session & Trigger Job Generation
- **Source Stakeholder:** Professor (`STK-PRF-01`, `STK-PRF-02`), SysAdmin (`STK-ADM-03`)
- **Business Justification:** Materializes concrete daily classes and persistent `start + 15 min` trigger jobs idempotently.
- **Preconditions:** Active `timetable_versions`, `academic_calendars` (holidays/exams), and `period_definitions`.
- **Trigger:** Nightly cron job (`00:05 IST`) + on-demand generation API (`POST /api/v1/sessions/generate`).
- **Input:** `{ target_date, section_id? }`.
- **Main Workflow:** Check holiday/exam calendar -> if full-day holiday, mark/skip zero teaching sessions -> for each non-break timetable entry matching day-of-week (`MON`–`SAT`), apply `daily_overrides` -> resolve `classroom_id` & `faculty_id` -> group consecutive block slots per `attendance_unit_mode` -> insert `academic_sessions` (`idempotent ON CONFLICT DO NOTHING`) -> snapshot `session_rosters` from active enrollments/electives -> compute `trigger_at = scheduled_start + offset_minutes` -> insert `attendance_jobs` (`job_type = COLLECT_ATTENDANCE`, `run_at = trigger_at`, `status = PENDING`).
- **Alternative Workflows:** If timetable changes mid-day, re-generator updates only `SCHEDULED` future sessions not yet `COLLECTION_OPEN` or `FINALIZED`.
- **Authorization Rules:** Internal worker OR `HOD`/`SYS_ADMIN` trigger.
- **Expected Output:** Summary `{ sessions_created, jobs_scheduled, skipped_breaks, holiday_excluded }`.
- **Failure Behaviour:** Partial unique index guarantees zero duplicate sessions/jobs on double execution.
- **Dependencies:** `SCH-001`..`SCH-011`, `API-SCH-02`. | **Priority:** **P0** | **Test Cases:** `TC-SCH-005`..`TC-SCH-012`.

### `FR-008`: Session Overrides (Delayed Start, Room Change, Substitution, Cancellation)
- **Source Stakeholder:** Professor (`STK-PRF-06`, `STK-PRF-07`, `STK-PRF-09`), Principal (`STK-PRI-12`)
- **Business Justification:** Handles real-world delays, room shifts (`AB-05`, `AB-04`), substitute faculty, and sudden holiday cancellations safely.
- **Preconditions:** Target `academic_session` is not `FINALIZED`/`LOCKED`.
- **Trigger:** `POST /api/v1/sessions/{session_id}/override`.
- **Input:** `{ override_type: DELAYED_START | ROOM_CHANGE | FACULTY_SUBSTITUTION | CANCELLED, actual_start_at?, new_classroom_id?, substitute_faculty_id?, reason }`.
- **Main Workflow:** Validate room availability if `ROOM_CHANGE` -> within single DB transaction, insert `daily_overrides`, update `academic_sessions`, and: (a) if `DELAYED_START`, recompute `attendance_jobs.run_at = actual_start_at + 15 min` (for `PENDING` job); (b) if `CANCELLED`, set `session.status = CANCELLED` and `attendance_jobs.status = CANCELLED` -> log `SESSION_OVERRIDE`.
- **Alternative Workflows:** If `COLLECT_ATTENDANCE` already ran before late `CANCELLED`, void unfinalized draft records (`status = VOIDED_CANCELLED_SESSION`) so they never enter averages.
- **Authorization Rules:** `session:override_own` (Professor for delay/room swap request) or `HOD`/`PRINCIPAL` for cancellation/substitution.
- **Expected Output:** `200 OK` with updated session and trigger timestamp.
- **Failure Behaviour:** `409 Conflict` if target room already occupied or session finalized.
- **Dependencies:** `SCH-003`, `SCH-005`, `SCH-009`, `SCH-010`, `API-SCH-03`. | **Priority:** **P0** | **Test Cases:** `TC-SCH-013`..`TC-SCH-016`.

### `FR-009`: Extra & Special Academic Sessions (`EXTRA` / `SEMINAR` / `WORKSHOP`)
- **Source Stakeholder:** Professor (`STK-PRF-08`), HOD (`STK-HOD-08`)
- **Business Justification:** Supports makeup classes and departmental workshops outside the weekly grid.
- **Preconditions:** Target date, time window, room, subject, and faculty exist; does not overlap an existing active session in same room/section.
- **Trigger:** `POST /api/v1/sessions/extra`.
- **Input:** `{ section_id, subject_id, faculty_id, classroom_id, session_date, start_time, end_time, session_type, trigger_offset_minutes, reason }`.
- **Main Workflow:** Validate room & section non-overlap -> create `academic_sessions` (`origin = EXTRA`) -> snapshot roster -> schedule `attendance_jobs` (`start_time + offset`) -> audit event.
- **Authorization Rules:** `session:create_extra_cancel` (HOD or authorized Professor).
- **Expected Output:** `201 Created`. | **Dependencies:** `SCH-005`, `SCH-009`, `API-SCH-04`. | **Priority:** **P1** | **Test Cases:** `TC-SCH-017`.

---

## 5. Classroom Observation, Verification & Attendance Processing (`FR-010` to `FR-014`)

### `FR-010`: Pluggable Individual Verification Evidence Ingestion
- **Source Stakeholder:** Student (`STK-STU-06`), CV/Integration (`DEP-004`)
- **Business Justification:** Accepts authorized individual verification events (RFID/NFC tap, ID kiosk, or future approved credential) via an abstract provider contract.
- **Preconditions:** Active session in `COLLECTION_OPEN` window; registered & `ACTIVE` verification device.
- **Trigger:** `POST /api/v1/edge/verification-events` (HMAC/mTLS authenticated device/edge call).
- **Input:** `{ idempotency_key, session_id, device_id, student_credential_ref, evidence_source, captured_at_utc, raw_confidence }`.
- **Main Workflow:** Verify device auth & session match -> resolve `student_id` via `ecap_identifier_mappings`/enrollment -> check `session_rosters` membership -> insert `approved_presence_evidence` (idempotent on `idempotency_key`) -> update `attendance_records` draft `verification_status = VERIFIED_PRESENT` (never auto-approve without faculty confirm unless explicit policy allows).
- **Alternative Workflows:** Credential not in `session_rosters` logged as `UNROSTERED_DETECTION_WARNING` (never inserted into wrong session!).
- **Authorization Rules:** Device API token scoped to `classroom_id`.
- **Expected Output:** `202 Accepted` or `200 OK` (idempotent replay).
- **Failure Behaviour:** Invalid/expired device key returns `401`; clock drift > 30s logged & flagged.
- **Dependencies:** `INT-005`, `CV-005`, `API-EDGE-01`. | **Priority:** **P0** | **Test Cases:** `TC-ATT-001`..`TC-ATT-003`.

### `FR-011`: Anonymous Classroom Occupancy Telemetry Ingestion
- **Source Stakeholder:** CV Engineer (`STK-CV-01`), Professor (`STK-PRF-05`), Student (`STK-STU-01`, `STK-STU-02`)
- **Business Justification:** Records non-biometric room headcounts and stream quality indicators without storing video frames or penalizing unseen students.
- **Preconditions:** Session in `COLLECTION_OPEN`; edge worker completed `start + 15 min` sampling job.
- **Trigger:** `POST /api/v1/edge/occupancy-observations`.
- **Input:** `{ idempotency_key, session_id, device_id, captured_at_utc, quality_status: OK|FROZEN|DARK|DISCONNECTED|DRIFT_REJECTED, observed_person_count, confidence_min, confidence_avg, ntp_drift_ms }`.
- **Main Workflow:** Verify device ownership of `session.classroom_id` -> persist `occupancy_observations` -> if `quality_status != OK`, create/update `operational_incidents` & emit warning flag on professor's active session view -> compare `observed_person_count` vs verified count to surface discrepancy hint ONLY (never alter individual student `attendance_decision`).
- **Expected Output:** `201 Created`. | **Priority:** **P0** | **Test Cases:** `TC-CV-001`..`TC-CV-004`.

### `FR-012`: Immediate Manual Attendance Fallback
- **Source Stakeholder:** Professor (`STK-PRF-14`), Student (`STK-STU-09`), Principal (`STK-PRI-14`)
- **Business Justification:** Guarantees 100% academic continuity when cameras, edge nodes, or verification devices fail.
- **Preconditions:** Eligible `academic_session`; professor authenticated.
- **Trigger:** Professor opens session review page and toggles "Manual Fallback Mode" or directly sets student statuses (`PATCH /api/v1/sessions/{session_id}/attendance/draft`).
- **Input:** `{ entries: [{ student_id, decision: PRESENT|ABSENT|LATE|EXCUSED, note? }] }`.
- **Main Workflow:** Validate every `student_id` is in `session_rosters` -> set `verification_status = MANUAL_OVERRIDE` -> update `attendance_records` draft state -> record `MANUAL_FALLBACK_USED` if device incident active.
- **Expected Output:** `200 OK` with updated counts (`present`, `absent`, `pending_review`).
- **Priority:** **P0** | **Test Cases:** `TC-ATT-004`.

### `FR-013`: Late-Arrival, Early-Departure & Authorized Leave Policy Evaluation
- **Source Stakeholder:** Student (`STK-STU-03`, `STK-STU-07`), Data Engineer (`STK-DAT-19`)
- **Business Justification:** Applies consistent college rules for late arrival (e.g., +16 min) and approved medical/academic leave.
- **Preconditions:** Active `attendance_policies` version; student on `session_rosters`.
- **Trigger:** Evidence arrival timestamp evaluated against `session.actual_or_scheduled_start` OR approved leave record exists for `session_date`.
- **Main Workflow:** Check approved leave table first (`EXCUSED` if covered) -> else compare `captured_at - session_start` against `policy.late_grace_minutes` -> mark `PROPOSED_LATE` or `PROPOSED_PRESENT` for professor confirmation.
- **Priority:** **P1** | **Test Cases:** `TC-ATT-005`.

### `FR-014`: Professor Session Review & Atomic Transactional Approval
- **Source Stakeholder:** Professor (`STK-PRF-05`, `STK-PRF-18`), Principal (`STK-PRI-10`)
- **Business Justification:** Prevents unreviewed `PENDING_REVIEW` records from becoming official absences and atomically enqueues ECAP sync.
- **Preconditions:** Session roster loaded; **zero unresolved `PENDING_REVIEW` students** (unless policy explicitly allows partial approval with unresolved held locally — default: professor must resolve all `PENDING_REVIEW` students on screen before final approval!).
- **Trigger:** Professor clicks "Approve & Submit Attendance" (`POST /api/v1/sessions/{session_id}/approve`).
- **Input:** `{ expected_session_version, decisions: [{ student_id, attendance_decision, reason? }] }`.
- **Main Workflow:** Within single ACID PostgreSQL transaction:
  1. Lock `academic_session` row (`FOR UPDATE`) and verify `expected_session_version` + scope authorization.
  2. Verify zero `PENDING_REVIEW` entries in payload (`BR-001`, `BR-005`).
  3. Upsert `attendance_records` (`approval_status = APPROVED`, `approved_by`, `approved_at`).
  4. Insert `attendance_record_versions` (`version_number = 1`, `change_type = INITIAL_APPROVAL`).
  5. Transition `academic_session.approval_status = APPROVED`.
  6. Insert `sync_outbox` record(s) (`status = PENDING`, `idempotency_key = sha256(session_id + unit_id + approval_seq)`).
  7. Insert `audit_logs` entry.
- **Alternative Workflows:** If any student remains `PENDING_REVIEW`, return `422 Unprocessable Entity` listing unresolved students.
- **Expected Output:** `200 OK` with `{ approved_count, outbox_job_id, review_duration_seconds }`.
- **Failure Behaviour:** Full rollback on DB failure; zero approved records without outbox entry.
- **Priority:** **P0** | **Test Cases:** `TC-ATT-006`..`TC-ATT-009`.

---

## 6. Corrections & Approvals (`FR-015` to `FR-018`)

### `FR-015`: Post-Approval Attendance Correction Request
- **Source Stakeholder:** Professor (`STK-PRF-12`, `STK-PRF-13`), Student (`STK-STU-10`)
- **Preconditions:** Official `attendance_record` exists with `approval_status = APPROVED`.
- **Trigger:** `POST /api/v1/corrections`.
- **Input:** `{ attendance_record_id, requested_decision: PRESENT|ABSENT|LATE|EXCUSED, reason, supporting_ref? }`.
- **Main Workflow:** Validate `reason` (>=15 chars) -> check `session_date` age vs `policy.prof_self_approval_days` -> determine required approver (`PROFESSOR` if within window & unlocked in ECAP; else `HOD` or `PRINCIPAL`) -> insert `correction_requests` (`status = PENDING_APPROVAL` or auto-approved if policy allows self-correction within window with full versioning) -> audit event.
- **Priority:** **P0** | **Test Cases:** `TC-COR-001`, `TC-COR-002`.

### `FR-016`: Optimistic Concurrency & Immutable Record Versioning on Corrections
- **Source Stakeholder:** Data Engineer (`STK-DAT-15`), Security (`STK-STU-12`)
- **Preconditions:** Pending correction request; caller holds `expected_record_version`.
- **Trigger:** Approver submits decision (`POST /api/v1/corrections/{correction_id}/decision`).
- **Main Workflow:** Lock `attendance_record` (`FOR UPDATE`) -> verify `current_version == expected_record_version` (prevent lost-update race between two simultaneous approvers) -> update `attendance_records.attendance_decision` & `version += 1` -> append immutable `attendance_record_versions` row (`previous_decision`, `new_decision`, `approved_by`, `reason`) -> insert `correction_approvals` -> enqueue `RESYNC_CORRECTION` in `sync_outbox` -> append `audit_logs`.
- **Failure Behaviour:** Concurrent edit returns `409 Conflict` requiring refresh.
- **Priority:** **P0** | **Test Cases:** `TC-COR-003`, `TC-COR-004`.

### `FR-017`: Correction Resynchronization & ECAP Lock Handling
- **Source Stakeholder:** Professor (`STK-PRF-13`), ECAP Admin (`STK-ADM-14`)
- **Main Workflow:** Outbox worker submits correction via `ECAPAdapter.submit_correction()` -> if ECAP reports `LOCKED_IN_ECAP`, set `sync_status = BLOCKED_ECAP_LOCK`, keep local version intact, and surface escalation banner to HOD/ECAP Admin rather than silently overwriting or failing.
- **Priority:** **P0** | **Test Cases:** `TC-INT-005`.

### `FR-018`: Escalated Correction Approval Queue (HOD & Principal)
- **Source Stakeholder:** HOD (`STK-HOD-11`), Principal (`STK-PRI-08`, `STK-PRI-09`)
- **Main Workflow:** Displays corrections exceeding professor window, post-exam-lock requests, or disputed records with full previous version history, original evidence summary, and approve/reject actions (`reason` mandatory).
- **Priority:** **P1** | **Test Cases:** `TC-COR-005`.

---

## 7. ECAP Synchronization & Reconciliation (`FR-019`)

### `FR-019`: Durable Outbox Submission, Unknown-Outcome Recovery & Reconciliation
- **Source Stakeholder:** ECAP Admin (`STK-ADM-11..17`), Professor (`STK-PRF-16`)
- **Preconditions:** Pending `sync_outbox` record; configured `ECAPAdapter` (`MOCK` or `AUTHORIZED_LIVE`).
- **Trigger:** Outbox worker poll / `LISTEN` notification OR manual retry/reconcile (`POST /api/v1/ecap/reconcile`).
- **Main Workflow:** Claim `PENDING`/`RETRY_SCHEDULED` item via `FOR UPDATE SKIP LOCKED` -> call `ECAPAdapter.submit_attendance(idempotency_key, payload)` -> record `sync_attempts` row:
  - On `ACCEPTED`: mark `CONFIRMED`, trigger read-back verification (`reconcile`).
  - On `TIMEOUT` / `5xx` / lost HTTP response: mark `UNKNOWN_OUTCOME`, schedule **reconciliation query** (`ECAPAdapter.fetch_session_status`) BEFORE retrying write!
  - On `PARTIAL_SUCCESS`: mark `PARTIAL_SYNC`, split unresolved student rows into reconciliation queue.
  - On `CONFLICT_EXTERNAL_MODIFIED` (professor edited directly in ECAP): mark `CONFLICT_DETECTED`, alert ECAP Admin & HOD without overwriting ECAP silently.
- **Priority:** **P0** | **Test Cases:** `TC-INT-001`..`TC-INT-007`.

---

## 8. Analytics, Reporting, Audit & Admin (`FR-020` to `FR-025`)

### `FR-020`: Professor Class & Student Shortage Analytics
- Scoped student-wise, subject-wise, daily session attendance, pending review queue, and shortage flags (<75% / configurable threshold). **Priority:** **P1** | **Test Cases:** `TC-ANA-001`.

### `FR-021`: HOD Department Oversight, Submissions & Shortage Reports
- Multi-year/section department dashboard, incomplete/failed submission tracker, filtered weekly/monthly reports, room conflict alerts, correction frequency view (neutral, non-punitive), and principal-ready CSV/PDF export. **Priority:** **P1** | **Test Cases:** `TC-ANA-002`.

### `FR-022`: Principal Institution Compliance, Policy Config & Audit Exports
- College-wide attendance, department comparisons, pre-exam eligibility indicators, versioned `attendance_policies` management, and accreditation audit exports. **Priority:** **P1** | **Test Cases:** `TC-ANA-003`.

### `FR-023`: Management Aggregate ROI, Time-Saved & Cost Dashboard
- Strictly aggregate institutional attendance %, measured faculty time saved (`baseline_manual_sec - actual_review_sec`), automation completion rate, device uptime, and infra cost vs budget — **zero student PII**. **Priority:** **P2** | **Test Cases:** `TC-ANA-004`.

### `FR-024`: Classroom, Device Registry, Heartbeat & Incident Management
- Register classrooms (`Lecture Room`, `AB-05`, `AB-04`), edge nodes, and cameras/verification readers; track 60s heartbeats; auto-create `operational_incidents` on offline/frozen/drift > thresholds; resolve incidents with operator notes. **Priority:** **P0** | **Test Cases:** `TC-OPS-001`..`TC-OPS-003`.

### `FR-025`: Staff User/Role Administration & Immutable Audit Querying
- `SYS_ADMIN` creates/deactivates staff accounts, assigns scoped roles, revokes sessions immediately (`POST /api/v1/admin/users/{id}/revoke`), and queries filtered `audit_logs` (`actor`, `entity_type`, `date_range`, `correlation_id`). Zero delete/edit audit endpoints exist. **Priority:** **P0** | **Test Cases:** `TC-SEC-001`..`TC-SEC-005`.

## 9. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Engineering Team | Complete 25-FR functional specification with full pre/post/auth/failure/test contracts |
