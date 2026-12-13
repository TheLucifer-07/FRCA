# Master Test Case Catalog

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `QA-CAT-001` |
| **Version** | 2.0 |
| **Status** | DRAFT (Tests Not Yet Implemented/Executed) |
| **Document Owner** | Member 5 (QA Lead) |
| **Intended Audience** | QA & Development Team |
| **Last Updated** | 2026-12-12 |

---

## 1. Execution Status Legend
All test cases below are **specification-stage test definitions**. Execution status is honestly recorded as **`NOT EXECUTED`** until Phase 1–4 test suites run against implemented code.

---

## 2. Authentication, RBAC & Security Test Cases (`TC-AUTH-*`, `TC-SEC-*`)

| TC ID | Req ID | Test Objective | Preconditions & Test Data | Execution Steps | Expected Result | Failure Conditions | Priority | Auto | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| `TC-AUTH-001` | `FR-001` | Valid staff login sets HttpOnly cookie & returns scopes | Seeded Prof `FAC-AIDS-01` | `POST /auth/login` w/ valid password -> `GET /auth/me` | `200 OK`; `Set-Cookie: access_token; HttpOnly`; `roles=['PROFESSOR']` | Token in JSON body/localStorage or 500 | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-AUTH-002` | `FR-001` | Brute-force lockout after 5 failures | Seeded Prof account | Submit wrong password 5 times, then 6th valid login | 6th attempt returns `423 Locked` for 15 min | Account not locked or user enumerated | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-AUTH-003` | `BR-007` | Zero student login/account capability | An authorized staff account exists; student authentication is not offered | Attempt authentication with a student roll number or institution student identifier | `401 Unauthorized`; zero student routes exist in FE/API | Any student auth succeeds | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-AUTH-004` | `FR-001` | Refresh token rotation & instant admin revocation | Active login session | `POST /admin/users/{id}/revoke` -> `POST /auth/refresh` | `401 Unauthorized` immediately after revocation | Revoked refresh still works | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SEC-001` | `SEC-002` | Cross-department / unassigned class BOLA denied | Prof A (AIDS) vs Prof B session | Prof A calls `POST /sessions/{profB_session}/approve` | `403 Forbidden` + `SEC_AUTHZ_DENIED` in `audit_logs` | `200 OK` or missing audit entry | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SEC-002` | `FR-025` | `MANAGEMENT` role denied raw student PII | Logged in as `MANAGEMENT` | `GET /api/v1/students` and `GET /analytics/management` | `/students` -> `403`; `/analytics/management` -> aggregates only (0 names/rolls) | Student PII returned to Management | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SEC-003` | `SEC-002` | `SYS_ADMIN` barred from modifying attendance | Logged in as `SYS_ADMIN` | Call `PATCH .../attendance/draft` or `POST .../approve` | `403 Forbidden` + security audit alert | `SYS_ADMIN` alters attendance | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SEC-004` | `SEC-007` | PostgreSQL blocks `UPDATE`/`DELETE` on `audit_logs` | Seeded `audit_logs` row | Execute raw SQL `UPDATE audit_logs` and `DELETE FROM audit_logs` | DB raises exception (`audit_logs is append-only`) | Row updated or deleted | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SEC-005` | `FR-025` | Every approval & correction generates complete audit entry | Session approved & corrected | Query `GET /admin/audit-logs` | Contains `actor_staff_id`, `request_id`, `before_state`, `after_state` | Missing audit row | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SEC-006` | `SEC-004` | Edge replay & invalid HMAC rejection | Valid payload w/ timestamp >60s old | `POST /edge/occupancy-observations` | `401 Unauthorized` | Stale/forged edge payload accepted | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SEC-007` | `SEC-006` | XSS payload in student name / CSV escaped | `<script>alert(1)</script>` | Render in React table & inspect DOM | Escaped literal text rendered; zero script execution | Script executes | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |

---

## 3. Student Registry & Temporal Enrollment Test Cases (`TC-STU-*`)

| TC ID | Req ID | Test Objective | Preconditions & Test Data | Execution Steps | Expected Result | Failure Conditions | Priority | Auto | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| `TC-STU-001` | `FR-002` | Register individual student atomically | Valid institution-authorized identity values supplied only in an approved isolated test context | `POST /students` -> check `students` & `enrollments` | `201 Created`, active enrollment created | Orphan student without enrollment | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-STU-002` | `DATA-001` | Duplicate `ecap_student_id` or `roll_number` rejected | A non-personal test identity already exists in the isolated test context | `POST /students` with duplicate ID | `409 Conflict`, zero overwrite | Duplicate created or overwritten | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-STU-003` | `FR-003` | Authorized roster preview and atomic import for the pilot population | No roster fixture; test data must be ephemeral and non-personal | `POST /students/import?dry_run=true` then `false` | Only authorized and validated rows committed; latency target pending benchmark | Partial or unauthorized commit, or latency outside an approved measured target | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-STU-004` | `FR-003` | 1 invalid row blocks entire batch (atomic rollback) | Ephemeral non-personal input with one row missing a required field | `POST /students/import?dry_run=false` | `422` returning row-specific field error; **0** students inserted | Partial 69 rows committed | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-STU-005` | `SEC-006` | CSV formula injection neutralized | Name `=CMD\|' /C calc'!A0` | Import & re-export CSV | Leading `=` escaped/prefixed safely | Raw formula exported unescaped | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-STU-006` | `FR-004` | Identity update optimistic lock conflict | Student v1 loaded twice | Edit A succeeds (v2); Edit B submits `expected_version=1` | Edit B returns `409 Conflict`; Edit A preserved | Silent overwrite | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-STU-007` | `FR-005` | Section transfer updates future rosters only | Student attended Mon P1; transfers Tue | `POST /enrollments/transfer` effective Tue | Mon P1 attendance untouched; Tue sessions updated | Past attendance disappears | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-STU-008` | `SCH-008` | Elective roster binds subject-specific students | Elective subject w/ 25 of 70 students | Generate session for elective | `session_rosters` has exact 25 students | All 70 loaded | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |

---

## 4. Academic Scheduling & All 7 Trigger Times (`TC-SCH-*`)

| TC ID | Req ID | Test Objective | Preconditions & Test Data | Execution Steps | Expected Result | Failure Conditions | Priority | Auto | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| `TC-SCH-001` | `FR-006` | Publish III B.Tech Mon–Sat timetable | Institution-approved timetable specification in an isolated test context | `POST /timetables/versions` | `201 Created`; AY discrepancy note stored | Rejected or loses metadata | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-002` | `SCH-004` | Reject timetable entry placed in break slot | Entry targeting `BREAK_MORNING` | `POST /timetables/versions` & raw SQL trigger test | API `422`; DB trigger raises exception | Break session created | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-003` | `SCH-009` | Classroom double-booking conflict rejected | Two sections in `AB-05` Tue P3 | `POST /timetables/versions` | `409 Conflict` | Room double-booked | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-004` | `FR-006` | Mid-semester timetable version closes old version | v1 active; publish v2 `effective_from=2027-01-05` | `POST /timetables/versions` | v1 `effective_to=2027-01-04`; historical intact | Past weeks rewritten | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-005` | `SCH-003` | **Verify ALL 7 daily trigger times (`IST` -> `UTC`)** | Monday full schedule | Generate Monday sessions | Triggers exact: **P1 `08:45`, P2 `09:35`, P3 `10:50`, P4 `11:40`, P5 `12:30`, P6 `14:20`, P7 `15:10` IST** | Off by 1h/30m or wrong DST/UTC | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-006` | `SCH-002` | Multi-year independent break isolation | III B.Tech lunch `13:05–14:05`; II B.Tech `12:15–13:15` | Generate both sections & check `12:30` and `13:30` | `12:30`: III P5 triggers, II in break; `13:30`: II P5 triggers, III in lunch | Global timer breaks one year | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-007` | `SCH-004` | Zero jobs during Morning (`10:10–10:35`) & Lunch (`13:05–14:05`) | Full week generated | Query `attendance_jobs` in break intervals | `0` rows returned | Any break job exists | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-008` | `SCH-001` | Holiday calendar suppresses all day sessions | `2027-01-26` = `HOLIDAY` | `POST /sessions/generate` for `2027-01-26` | `0` sessions, `0` jobs created | Triggers fire on holiday | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-009` | `SCH-006` | Tuesday `DL LAB` (P3–P5 in `AB-05`) merged block | `MERGED_BLOCK_SINGLE_UNIT` mode | Generate Tuesday | Room=`AB-05`, 1 `attendance_unit`, trigger=`10:50 IST` | 3 duplicate units or wrong room | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-010` | `SCH-006` | Thursday `NLP` (P3–P5 in `AB-04`) & Fri `Sports` / Sat `Counselling` | Weekly seed | Generate Thu, Fri, Sat | `AB-04` resolved; `Sports`/`Counselling` honor configured mode | Wrong room or crash | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-011` | `SCH-011` | Duplicate generation & concurrent worker job claim | Run `/sessions/generate` twice; 5 workers poll | Concurrent claim `SKIP LOCKED` | Exactly `1` session/slot & `1` execution per job | Job runs twice | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-012` | `NFR-004` | Worker crash lease recovery (`90s`) | Worker 1 claims job & `kill -9` | Wait >90s -> Worker 2 polls | Worker 2 reclaims & completes job cleanly | Job stuck forever in `CLAIMED` | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-013` | `FR-008` | Delayed class start recalculates trigger (`09:30 -> 09:45`) | Mon P2 CNS (`09:20`) | Override `DELAYED_START` `actual=09:30` | `attendance_jobs.run_at` updates to `09:45 IST` | Fires prematurely at `09:35` | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-014` | `FR-008` | Room swap (`LH-301 -> AB-04`) & faculty substitution | Mon P3 DL | Override `ROOM_CHANGE` + `FACULTY_SUBSTITUTION` | Sub prof gains access; `AB-04` devices queried | Old room camera queried | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-015` | `SCH-010` | Session cancellation cancels queued jobs & voids drafts | Pending P6 DM session | Override `CANCELLED` | Session & job `CANCELLED`; excluded from denominator | Shows as 0% attendance | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-SCH-016` | `FR-009` | Extra session created without overlap | Sat 16:00–16:50 free slot | `POST /sessions/extra` | Session created with `16:15` trigger | Rejected or collides | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |

---

## 5. Attendance Processing, CV Edge, Corrections & ECAP Sync (`TC-ATT-*`, `TC-CV-*`, `TC-COR-*`, `TC-INT-*`)

| TC ID | Req ID | Test Objective | Preconditions & Test Data | Execution Steps | Expected Result | Failure Conditions | Priority | Auto | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| `TC-ATT-001` | `FR-010` | Idempotent verification event ingestion | Active `COLLECTION_OPEN` session | Send same `idempotency_key` twice | 1st `202`, 2nd `200`; 1 evidence row | Duplicate rows or error | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-ATT-002` | `FR-010` | Unrostered student verification rejected from session | Student from Sec 2 taps in Sec 1 room | `POST /edge/verification-events` | Logged `UNROSTERED_DETECTION_WARNING`; not inserted | Foreign student added to roster | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-ATT-003` | `FR-010` | Stale/closed session rejects verification | `COMPLETED` session | `POST /edge/verification-events` | `409 Conflict` | Old session mutated | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-ATT-004` | `FR-012` | Manual fallback during camera offline | Camera `DISCONNECTED` | Prof marks all 70 via UI -> Approve | `200 OK`; `sync_outbox` queued | Blocked by camera error | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-ATT-005` | `FR-013` | Late (+16m) & approved leave rule evaluation | Grace=15m; student arrives +16m | Ingest event -> inspect draft | Draft = `LATE` (`LATE_FLAGGED`) for prof review | Silently marked absent | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-ATT-006` | `BR-001` | Missing evidence stays `PENDING_REVIEW` & blocks approval | 3 students lack evidence | Call `POST /approve` with `PENDING_REVIEW` | **`422 ATT_UNRESOLVED_RECORDS`**; 0 outbox rows | Unresolved marked absent or synced | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-ATT-007` | `FR-014` | Atomic approval creates records + v1 + outbox + audit | 70 resolved students | `POST /sessions/{id}/approve` | All 4 tables committed atomically | Outbox missing on approved session | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-ATT-008` | `BR-006` | DB uniqueness prevents duplicate official record | Existing `(unit_id, student_id)` | Attempt second insert in SQL | `UniqueViolation` | Duplicate row created | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-CV-001` | `CV-002` | Edge anonymous occupancy count emits JSON only | Test video w/ 10 persons | Run Edge Worker burst | `quality_status=OK`, `observed_person_count=10` | Face embeddings or JPEG saved | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-CV-002` | `CV-003` | Frozen video detected -> incident + manual fallback | Identical repeated test frames | Run Edge Worker | `quality_status=FROZEN` + `P2` incident | Reports fake stable headcount | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-CV-003` | `CV-003` | NTP drift >15s rejected cleanly | Mock camera ts +25s skewed | Run Edge Worker | `quality_status=DRIFT_REJECTED` | Stale observation accepted | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-CV-004` | `CV-005` | Zero raw frames written to disk or sent over HTTP | Full edge capture run | Inspect disk diff & HTTP body | 0 image files; JSON telemetry only | Raw video/frames leaked | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-COR-001` | `FR-015` | Correction request enforces >=15-char reason | Approved record | Submit reason `"fix"` | `422 Validation Error` | Empty reason accepted | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-COR-002` | `FR-018` | Old record (>7d) escalates to `HOD` | 10-day-old approved record | Prof requests correction -> prof tries to approve | `required_approver_role='HOD'`; prof approve `403` | Prof self-approves old locked data | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-COR-003` | `FR-016` | Approved correction creates immutable v2 + resync outbox | Pending correction | `POST /corrections/{id}/decision` | `version=2`, v1+v2 in `versions`, `RESYNC_CORRECTION` queued | v1 overwritten | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-COR-004` | `FR-016` | Concurrent correction race blocked (`409`) | Two approvers load v1 | Approver A succeeds; Approver B submits v1 | Approver B gets `409 Conflict` | Lost update | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-INT-001` | `FR-019` | Happy-path outbox -> Mock ECAP confirmation | `X-Mock-Behavior: NORMAL` | Outbox worker runs | `sync_outbox=CONFIRMED`, `sync_attempts` logged | Stays pending | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-INT-002` | `FR-019` | ECAP `503` maintenance triggers exponential backoff | `X-Mock-Behavior: SERVICE_UNAVAILABLE` | Worker runs | `RETRY_SCHEDULED` w/ `next_retry_at`; zero data loss | Dropped or tight-loop spin | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-INT-003` | `INT-003` | **Lost HTTP response (`TIMEOUT`) reconciles before retry** | Mock accepts silently then times out (`TIMEOUT`) | Worker runs -> reconciler runs | Enters `UNKNOWN_OUTCOME`, reconciles match -> `CONFIRMED` **with 0 duplicate POSTs** | Blind re-POST duplicates record | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-INT-004` | `INT-004` | ECAP `422` validation failure escalates cleanly | Unmapped student | Worker runs | `FAILED_ESCALATED` + admin alert | Infinite retry loop | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-INT-005` | `FR-017` | ECAP `PERIOD_LOCKED` sets `BLOCKED_ECAP_LOCK` | `X-Mock-Behavior: PERIOD_LOCKED` | Correction resync runs | `BLOCKED_ECAP_LOCK` surfaced to HOD/ECAP Admin | Silent failure | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-INT-006` | `INT-004` | `PARTIAL_SUCCESS` (68/70 accepted) isolates 2 failed rows | `X-Mock-Behavior: PARTIAL_SUCCESS` | Worker runs | `PARTIAL_SYNC` + 2 `reconciliation_records` | Whole batch marked confirmed | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-INT-007` | `INT-004` | External manual ECAP change detected as conflict | Authorized test boundary returns a conflicting remote decision | Reconciler runs | `CONFLICT_DETECTED` + diff surfaced; **no silent overwrite** | ECAP overwritten blindly | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |

---

## 6. Analytics, Performance, Operations & Recovery (`TC-ANA-*`, `TC-PERF-*`, `TC-OPS-*`, `TC-REC-*`)

| TC ID | Req ID | Test Objective | Preconditions & Test Data | Execution Steps | Expected Result | Failure Conditions | Priority | Auto | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| `TC-ANA-001..004` | `FR-020..023` | Attendance percentage, completeness, and laboratory-unit calculation | No persisted example dataset; use non-personal formula inputs | Query Prof/HOD/Prin/Mgmt endpoints | Correct policy-based calculation, pending record excluded, no student-level data in management output | Cancelled/pending counted absent | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-OPS-001..003` | `FR-024` | Heartbeat loss (`>180s`) creates `OPEN` incident | Stop edge heartbeat | Wait 185s -> inspect `/admin/incidents` | `EDGE_NODE_OFFLINE` incident raised & alerted | Silent edge failure | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-PERF-001` | `NFR-005` | Parametric concurrent-session workload derived from approved campus model | No persistent generated rows; parametric non-personal workload only | Run k6 load script | Thresholds defined before benchmark from approved workload and service objectives | P95 > 500 ms or DB pool exhaustion | P1 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-REC-001` | `NFR-014` | Full `pg_dump` decrypt & restore drill (`RB-010`) | Populated staging DB | Encrypt dump -> wipe -> restore -> check triggers & counts | 100% row parity + triggers active within `< 60m` | Restore error or missing trigger | P0 | Yes | `[NOT EXECUTED]` | **NOT EXECUTED** |
| `TC-UAT-001` | `NFR-011` | Timed Playwright + faculty `<30s` review UX | 70-student session (67 verified, 3 pending) | Professor reviews & clicks Approve | Total review duration `< 30s`, zero `axe` WCAG violations | > 30s or accessibility blocker | P0 | Semi | `[NOT EXECUTED]` | **NOT EXECUTED** |

## 7. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | Complete 45+ test case catalog marked honestly as NOT EXECUTED |
