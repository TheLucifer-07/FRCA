# REST API Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-API-001` |
| **Version** | 4.0 |
| **Status** | PROPOSED — human-readable interface contract; not implemented or vendor validated |
| **Document Owner** | Member 3 (Backend Lead) & Member 1 (Architect) |
| **Intended Audience** | Backend, Frontend, Edge, Integration, QA Engineers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose & API Separation

Defines the proposed HTTP/JSON contracts across the staff application, edge worker, administrative, and integration boundary. This Markdown document is the authoritative API specification; no OpenAPI implementation artifact is maintained. The former 38-path / 41-operation OpenAPI inventory has been translated into the operation-level contract matrix below.
1. **Internal Application APIs (`/api/v1/*`):** Consumed by the React+JS Staff Web App via `HttpOnly` JWT cookie auth. Zero student endpoints exist.
2. **Edge-Worker APIs (`/api/v1/edge/*`):** Consumed by local classroom edge nodes via scoped device token + HMAC-SHA256 replay protection.
3. **Administrative & Ops APIs (`/api/v1/admin/*`, `/api/v1/ecap/*`, `/healthz`, `/readyz`, `/metrics`):** Restricted to `SYS_ADMIN`, `ECAP_ADMIN`, or internal Prometheus scraper.
4. **ECAP test interface:** Any future test double must be isolated, use non-personal test values, and be documented separately from the institution or vendor interface. No test server is implemented in this baseline.

---

## 2. Global Standards (Versioning, Errors, Pagination, Idempotency)

- **Versioning:** Path-prefixed `/api/v1/...`.
- **Correlation IDs:** Every request/response propagates `X-Request-ID` (UUID/ULID).
- **Pagination:** Standard `?page=1&page_size=50` (max `200`), returning `{ items: [], pagination: { page, page_size, total_items, total_pages } }`.
- **Sorting & Filtering:** `?sort_by=...&sort_order=asc|desc` + explicit filter query parameters.
- **Unified Error Schema:**
  `{ "error": { "code": "STRING_ENUM", "message": "Human readable", "details": [], "request_id": "req_...", "timestamp_utc": "ISO8601" } }`
  Standard HTTP status codes: `200`, `201`, `202`, `400`, `401`, `403`, `404`, `409` (Conflict/Optimistic Lock/Room Overlap), `422` (Validation/Unresolved Records), `423` (Locked), `429` (Rate Limited), `503` (DB/Dependency Down).

---

## 3. Master Endpoint Contract Table

| Endpoint ID | Method & Path | Purpose | Required Auth / Scope | Idempotency | Related Reqs | Test Cases |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `API-AUTH-01` | `POST /api/v1/auth/login` | Staff login, Argon2id+TOTP, issue HttpOnly cookie | Public (Rate-limited) | No | `FR-001`, `SEC-001` | `TC-AUTH-001..003` |
| `API-AUTH-02` | `POST /api/v1/auth/refresh` | Rotate access/refresh tokens | Valid refresh cookie | Single-use rotation | `FR-001` | `TC-AUTH-004` |
| `API-AUTH-03` | `POST /api/v1/auth/logout` | Revoke active auth session | Authenticated Staff | Yes | `FR-001` | `TC-AUTH-004` |
| `API-AUTH-04` | `GET /api/v1/auth/me` | Return current staff profile, roles, scopes | Authenticated Staff | Read-only | `FR-001` | `TC-AUTH-001` |
| `API-STU-01` | `POST /api/v1/students` | Register individual student + initial enrollment | `student:create_import` (Assigned/Dept) | Unique `ecap_student_id` -> `409` | `FR-002`, `DATA-001` | `TC-STU-001..002` |
| `API-STU-02` | `POST /api/v1/students/import` | Bulk CSV/XLSX import (`?dry_run=true\|false`) | `student:create_import` (Assigned/Dept) | Rejects batch on conflict (`422`) | `FR-003`, `SEC-006` | `TC-STU-003..005` |
| `API-STU-03` | `PATCH /api/v1/students/{student_id}` | Audited identity edit with `expected_version` | `student:update_identity` (Scope) | Optimistic lock (`409`) | `FR-004`, `DATA-002` | `TC-STU-006` |
| `API-STU-04` | `GET /api/v1/students` | Paginated, filtered student list | `student:read` (Scope; `MANAGEMENT` denied) | Read-only | `FR-002`, `SEC-002` | `TC-SEC-002` |
| `API-ENR-01` | `POST /api/v1/enrollments/transfer` | Temporal section transfer (`effective_date`) | `enrollment:manage` (HOD/Principal) | Non-overlapping GiST | `FR-005`, `DATA-003` | `TC-STU-007` |
| `API-ENR-02` | `POST /api/v1/enrollments/electives` | Bind elective roster for semester | `enrollment:manage` | Unique active range | `FR-005`, `SCH-008` | `TC-STU-008` |
| `API-SCH-01` | `POST /api/v1/timetables/versions` | Publish effective-dated timetable version | `timetable:manage_version` (HOD/Principal) | Version number unique | `FR-006`, `SCH-001` | `TC-SCH-001..004` |
| `API-SCH-02` | `POST /api/v1/sessions/generate` | Materialize sessions & `start+15m` trigger jobs | `HOD` / `SYS_ADMIN` / Worker | `ON CONFLICT DO NOTHING` | `FR-007`, `SCH-011` | `TC-SCH-005..012` |
| `API-SCH-03` | `POST /api/v1/sessions/{session_id}/override` | Delay start, swap room, substitute, cancel | `session:override_own` / `HOD` / `PRINCIPAL` | Audited override | `FR-008`, `SCH-005` | `TC-SCH-013..016` |
| `API-SCH-04` | `POST /api/v1/sessions/extra` | Create extra/seminar session with overlap check | `session:create_extra_cancel` | Room/slot conflict check | `FR-009` | `TC-SCH-017` |
| `API-SCH-05` | `GET /api/v1/sessions` | Filter daily/assigned sessions & triggers | `timetable:read` (Scope) | Read-only | `FR-007` | `TC-SCH-005` |
| `API-SCH-06` | `GET /api/v1/sessions/{session_id}` | Full session context, room devices, occupancy hint | Assigned Prof / HOD / Principal | Read-only | `FR-011`, `FR-014` | `TC-ATT-006` |
| `API-EDGE-01` | `POST /api/v1/edge/verification-events` | Ingest authorized individual verification tap/scan | Device HMAC + Classroom Scope | `idempotency_key` (`200` on replay) | `FR-010`, `SEC-004` | `TC-ATT-001..003` |
| `API-EDGE-02` | `POST /api/v1/edge/occupancy-observations` | Ingest anonymous headcount & stream quality | Device HMAC + Classroom Scope | `idempotency_key` | `FR-011`, `CV-002..005` | `TC-CV-001..004` |
| `API-EDGE-03` | `POST /api/v1/edge/heartbeat` | Edge node CPU/RAM/NTP/camera heartbeat | Edge Node Token | Upserts latest status | `FR-024`, `CV-006` | `TC-OPS-001` |
| `API-EDGE-04` | `GET /api/v1/edge/nodes/{node_id}/assignments` | Fetch upcoming 2h trigger schedule for node | Edge Node Token | Read-only | `FR-007`, `CV-005` | `TC-CV-001` |
| `API-ATT-01` | `PATCH /api/v1/sessions/{session_id}/attendance/draft` | Save manual fallback / draft marks | Assigned Prof (`attendance:review_approve`) | Idempotent per student | `FR-012`, `FR-013` | `TC-ATT-004..005` |
| `API-ATT-02` | `POST /api/v1/sessions/{session_id}/approve` | Atomic approval + v1 history + `sync_outbox` | Assigned Prof (`attendance:review_approve`) | `expected_session_version` (`409`) | `FR-014`, `BR-005` | `TC-ATT-006..009` |
| `API-COR-01` | `POST /api/v1/corrections` | Request post-approval correction (`reason >= 15c`) | `correction:request` (Scope) | Tracks `base_record_version` | `FR-015` | `TC-COR-001..002` |
| `API-COR-02` | `POST /api/v1/corrections/{correction_id}/decision` | Approve/reject correction + vN+1 + resync | Windowed Prof / HOD / Principal | `expected_record_version` (`409`) | `FR-016`..`FR-018` | `TC-COR-003..005` |
| `API-ECAP-01` | `GET /api/v1/ecap/outbox` | List pending/failed/conflict sync items | `ECAP_ADMIN` / `HOD` (Read) | Read-only | `FR-019` | `TC-INT-001` |
| `API-ECAP-02` | `POST /api/v1/ecap/reconcile/{session_id}` | Trigger reconciliation & resolve conflict | `ECAP_ADMIN` | Idempotent check | `FR-019`, `INT-003` | `TC-INT-003..007` |
| `API-ANA-01` | `GET /api/v1/analytics/professor` | Scoped class/subject/shortage metrics | `PROFESSOR` (Assigned) | Read-only | `FR-020` | `TC-ANA-001` |
| `API-ANA-02` | `GET /api/v1/analytics/department` | Dept/year/section summaries & submissions | `HOD` (Dept) / `PRINCIPAL` | Read-only | `FR-021` | `TC-ANA-002` |
| `API-ANA-03` | `GET /api/v1/analytics/institution` | College-wide comparisons & compliance | `PRINCIPAL` | Read-only | `FR-022` | `TC-ANA-003` |
| `API-ANA-04` | `GET /api/v1/analytics/management` | Strictly aggregate ROI, time saved & cost | `MANAGEMENT` / `PRINCIPAL` | Read-only (0 PII) | `FR-023` | `TC-ANA-004` |
| `API-DEV-01` | `GET/POST /api/v1/devices` | Register & list classrooms, cameras, edge nodes | `SYS_ADMIN` (Read for Prof/HOD) | Unique `device_code` | `FR-024` | `TC-OPS-001` |
| `API-ADM-01` | `GET/POST/PATCH /api/v1/admin/users` | Manage staff accounts & role assignments | `SYS_ADMIN` | Audited | `FR-025`, `SEC-002` | `TC-SEC-001..003` |
| `API-ADM-02` | `POST /api/v1/admin/users/{staff_id}/revoke` | Immediately revoke all refresh sessions | `SYS_ADMIN` | Idempotent | `FR-025` | `TC-SEC-003` |
| `API-ADM-03` | `GET /api/v1/admin/audit-logs` | Query immutable audit trail (no PUT/DELETE) | Scoped (`HOD`/`PRINCIPAL`/`SYS_ADMIN`/`ECAP_ADMIN`) | Read-only | `FR-025`, `SEC-007` | `TC-SEC-005` |
| `API-ADM-04` | `POST /api/v1/admin/policies` | Publish new versioned `attendance_policies` | `PRINCIPAL` | Version unique | `FR-022`, `BR-002` | `TC-ATT-005` |
| `API-OPS-01` | `GET /healthz`, `GET /readyz`, `GET /metrics` | Liveness, DB readiness, Prometheus metrics | Internal LAN / Docker | Read-only | `NFR-001`, `NFR-013` | `TC-OPS-002` |

---

## 4. Operation-Level Input and Response Contracts

This matrix is the human-readable API contract. It records each method separately, required versus optional request fields, path/query inputs, and proposed success/error response codes. The role and scope column in the endpoint catalogue above remains authoritative for authorization. Error bodies follow the common error envelope in §2. The route inventory contains only proposed application and edge contracts; it does not define a vendor endpoint or an implemented test server.

| Method | Proposed route | Purpose | Inputs | Response fields and outcomes |
| :--- | :--- | :--- | :--- | :--- |
| GET | /healthz | Liveness probe | None | `200` inline response schema |
| GET | /readyz | Readiness probe (checks PostgreSQL connectivity) | None | `200` body not defined; `503` ErrorResponse |
| GET | /metrics | Prometheus text-format metrics endpoint (internal LAN/ops network only) | None | `200` body not defined |
| POST | /api/v1/auth/login | Authenticate staff user and set HttpOnly JWT cookie | Body: `email` (string, required); `password` (string, required, min 8 chars); `totp_code` (string, optional) | `200` StaffAuthContext; `401` ErrorResponse; `423` ErrorResponse |
| POST | /api/v1/auth/refresh | Rotate HttpOnly access and refresh tokens | None | `200` StaffAuthContext; `401` ErrorResponse |
| POST | /api/v1/auth/logout | Revoke active auth session and clear cookies | None | `204` no body |
| GET | /api/v1/auth/me | Current authenticated staff profile and role scopes | None | `200` StaffAuthContext; `401` ErrorResponse |
| GET | /api/v1/students | List scoped students (paginated, sorted, filtered) | Query: `section_id` (query, optional); `search` (query, optional); `page` (query, optional); `page_size` (query, optional) | `200` PaginatedStudents; `403` ErrorResponse |
| POST | /api/v1/students | Register individual student and initial enrollment | Body: `institutional_student_id` (string or null, optional); `ecap_student_id` (string or null, optional); `roll_number` (string, required); `full_name` (string, required, min 2 chars); `admission_batch` (integer, required); `admission_pathway` (string or null, optional, values REGULAR/LATERAL_ENTRY/TRANSFER/); `section_id` (string, required) | `201` StudentRecord; `409` ErrorResponse |
| POST | /api/v1/students/import | Atomic bulk CSV/XLSX import with dry_run support | Query: `dry_run` (query, optional)<br>Body: No body | `200` BulkImportResult; `201` BulkImportResult; `422` ErrorResponse |
| PATCH | /api/v1/students/{student_id} | Audited identity modification with optimistic locking | Path: `student_id`<br>Body: `full_name` (string, optional, min 2 chars); `roll_number` (string, optional); `ecap_student_id` (string, optional); `reason` (string, required, min 10 chars); `expected_version` (integer, required) | `200` StudentRecord; `409` ErrorResponse |
| POST | /api/v1/enrollments/transfer | Effective-dated section transfer preserving history | Body: `student_id` (string, required); `target_section_id` (string, required); `effective_date` (string, required); `reason` (string, required, min 10 chars) | `200` inline response schema; `409` ErrorResponse |
| POST | /api/v1/enrollments/electives | Bind student roster to an elective subject for a semester | Body: `subject_id` (string, required); `semester_id` (string, required); `effective_from` (string, required); `student_ids` (array, required) | `201` body not defined |
| POST | /api/v1/timetables/versions | Publish effective-dated section timetable version | Body: `section_id` (string, required); `effective_from` (string, required); `metadata_notes` (string, optional); `entries` (array, required) | `201` body not defined; `409` ErrorResponse; `422` ErrorResponse |
| POST | /api/v1/sessions/generate | Idempotently generate daily sessions and start+15m trigger jobs | Body: `target_date` (string, required); `section_id` (string, optional) | `200` inline response schema |
| GET | /api/v1/sessions | List scoped academic sessions filtered by date, section, or status | Query: `session_date` (query, optional); `section_id` (query, optional); `session_status` (query, optional); `page` (query, optional); `page_size` (query, optional) | `200` body not defined |
| POST | /api/v1/sessions/extra | Create extra or special academic session with room overlap validation | Body: `section_id` (string, required); `subject_id` (string, required); `faculty_id` (string, required); `classroom_id` (string, required); `session_date` (string, required); `start_time` (string, required); `end_time` (string, required); `session_type` (string, required, values EXTRA/SPECIAL_EVENT); `trigger_offset_minutes` (integer, optional); `reason` (string, required, min 5 chars) | `201` body not defined; `409` ErrorResponse |
| GET | /api/v1/sessions/{session_id} | Fetch full session detail, roster draft states, device health, and occupancy hint | Path: `session_id` | `200` body not defined; `403` ErrorResponse |
| POST | /api/v1/sessions/{session_id}/override | Apply delayed start, room swap, faculty substitution, or cancellation | Path: `session_id`<br>Body: `override_type` (string, required, values DELAYED_START/ROOM_CHANGE/FACULTY_SUBSTITUTION/CANCELLED); `actual_start_time` (string, optional); `new_classroom_id` (string, optional); `substitute_faculty_id` (string, optional); `reason` (string, required, min 5 chars) | `200` body not defined; `409` ErrorResponse |
| PATCH | /api/v1/sessions/{session_id}/attendance/draft | Save manual fallback or professor draft marks | Path: `session_id`<br>Body: `entries` (array, required) | `200` body not defined |
| POST | /api/v1/sessions/{session_id}/approve | Atomically approve session attendance and enqueue ECAP outbox | Path: `session_id`<br>Body: `expected_session_version` (integer, required); `review_duration_seconds` (integer, optional); `decisions` (array, required) | `200` body not defined; `409` ErrorResponse; `422` ErrorResponse |
| POST | /api/v1/corrections | Submit post-approval attendance correction request | Body: `attendance_record_id` (string, required); `requested_decision` (string, required, values PRESENT/ABSENT/LATE/EXCUSED); `reason` (string, required, min 15 chars); `base_record_version` (integer, required) | `201` body not defined; `422` ErrorResponse |
| POST | /api/v1/corrections/{correction_id}/decision | Approve or reject correction with optimistic record versioning | Path: `correction_id`<br>Body: `decision` (string, required, values APPROVED/REJECTED); `notes` (string, required, min 5 chars); `expected_record_version` (integer, required) | `200` body not defined; `403` ErrorResponse; `409` ErrorResponse |
| POST | /api/v1/edge/verification-events | Ingest idempotent individual verification event from classroom device | Body: `idempotency_key` (string, required, min 8 chars); `session_id` (string, required); `device_id` (string, required); `student_credential_ref` (string, required); `evidence_source` (string, required, values RFID_TAP/ID_QR_KIOSK/APPROVED_BIOMETRIC_FUTURE); `captured_at_utc` (string, required); `raw_confidence` (number, optional) | `202` body not defined; `200` body not defined; `401` ErrorResponse; `409` ErrorResponse |
| POST | /api/v1/edge/occupancy-observations | Ingest anonymous room headcount and stream quality telemetry | Body: `idempotency_key` (string, required); `session_id` (string, required); `device_id` (string, required); `captured_at_utc` (string, required); `quality_status` (string, required, values OK/FROZEN/LOW_QUALITY/DISCONNECTED/DRIFT_REJECTED); `observed_person_count` (integer, optional); `confidence_avg` (number, optional); `ntp_drift_ms` (integer, optional) | `201` body not defined |
| POST | /api/v1/edge/heartbeat | Record edge node 60s health telemetry | Body: `node_id` (string, required); `recorded_at_utc` (string, required); `cpu_pct` (number, required); `memory_mb` (integer, required); `disk_pct` (number, required); `ntp_offset_ms` (integer, required); `camera_statuses` (array, required) | `200` body not defined |
| GET | /api/v1/edge/nodes/{node_id}/assignments | Fetch upcoming 2-hour trigger schedule for edge node | Path: `node_id` | `200` body not defined |
| GET | /api/v1/devices | List classrooms, edge nodes, and devices with health state | None | `200` body not defined |
| POST | /api/v1/devices | Register a new classroom device or edge node | Body: `classroom_id` (string, required); `edge_node_id` (string, optional); `device_code` (string, required); `device_type` (string, required, values IP_CAMERA/NVR_CHANNEL/RFID_READER/QR_KIOSK); `protocol` (string, required, values RTSP/ONVIF/USB_HID/HTTPS_JSON) | `201` body not defined |
| GET | /api/v1/ecap/outbox | Inspect outbox queue and conflict states | Query: `status` (query, optional); `page` (query, optional) | `200` body not defined |
| POST | /api/v1/ecap/reconcile/{session_id} | Trigger reconciliation check against configured ECAP adapter | Path: `session_id` | `200` body not defined |
| GET | /api/v1/analytics/professor | Scoped professor class and student shortage metrics | None | `200` body not defined |
| GET | /api/v1/analytics/department | HOD department/year/section analytics | None | `200` body not defined |
| GET | /api/v1/analytics/institution | Principal college-wide compliance analytics | None | `200` body not defined |
| GET | /api/v1/analytics/management | Strictly aggregate Management ROI and time-saved metrics (zero PII) | None | `200` body not defined |
| GET | /api/v1/admin/users | List staff accounts and assigned roles | None | `200` body not defined |
| POST | /api/v1/admin/users | Provision new staff account with scoped role assignments | Body: `ecap_faculty_id` (string, required); `employee_code` (string, required); `full_name` (string, required); `email` (string, required); `role_code` (string, required, values PROFESSOR/HOD/PRINCIPAL/MANAGEMENT/SYS_ADMIN/ECAP_ADMIN); `scope_type` (string, required, values INSTITUTION/DEPARTMENT/SECTION/GLOBAL_TECH); `department_id` (string, optional); `section_id` (string, optional) | `201` body not defined |
| POST | /mock-ecap/v1/attendance/submissions | Proposed isolated integration test boundary; not a Webpros endpoint | Test-only correlation key, session reference, and non-personal attendance test cases; fault scenarios defined in test plan | Proposed result categories; no server is implemented |
| POST | /api/v1/admin/users/{staff_id}/revoke | Immediately revoke all active refresh sessions for staff member | Path: `staff_id` | `200` body not defined |
| POST | /api/v1/admin/policies | Publish new versioned attendance policy | Body: `trigger_offset_minutes` (integer, required); `late_grace_minutes` (integer, required); `shortage_threshold_pct` (number, required); `prof_correction_window_days` (integer, required); `effective_from` (string, required) | `201` body not defined |
| GET | /api/v1/admin/audit-logs | Query immutable append-only audit logs | Query: `entity_type` (query, optional); `actor_staff_id` (query, optional); `page` (query, optional) | `200` body not defined |

### 4.1 Nested Collection Contracts

| Request field | Item fields | Validation and behavior |
| :--- | :--- | :--- |
| Timetable `entries` | Day, period, subject, room; optional faculty and block grouping | One row per scheduled slot; day is Monday through Saturday; reject duplicate section/version/day/period and room overlaps. An unverified timetable remains unpublished. |
| Attendance draft `entries` | Student, proposed decision, optional note | Each student must belong to the session roster; unknown or duplicate students reject the draft without partial updates. |
| Approval `decisions` | Student, professor-selected decision, optional reason | Must cover the eligible roster under the approved policy; a pending or unresolved record cannot be approved. Approval, version history, audit event, and outbox intent form one transaction. |
| Edge camera `camera_statuses` | Device and status | Device must be assigned to the authenticated node and room; status is operational telemetry only. |
| ECAP test-double `rows` | Opaque external student reference and proposed decision | Test-only contract. It does not describe a vendor payload, and no institutional identifier examples are embedded here. |

### 4.2 Proposed Response Fields for Operations Without an Existing Response Schema

These response shapes close gaps left by the former machine-readable draft. They are design proposals and require cross-review before implementation. No vendor response is inferred.

| Operation group | Proposed response fields |
| :--- | :--- |
| Health and readiness | Health state; readiness dependency states. Metrics uses the Prometheus text exposition format. |
| Authentication and current staff | Staff identifier, display name, account state, role/scope assignments, and session expiry metadata. Browser session credentials are set only through protected cookies; never return a password or credential secret. |
| Student list and record | Internal record ID, institution ID if verified, unchanged roll number, display name, mapping state, current enrollment summary, record version, and pagination. An unresolved ECAP mapping remains explicit. |
| Student import | Dry-run or commit status, accepted/rejected row counts, row number, field-level error codes, and non-sensitive summary. Never echo complete row content or sensitive values into error logs. |
| Enrollment and elective assignment | Created enrollment identifiers, effective date range, resulting state, and rejected conflicts by non-personal row reference. Historical enrollment remains queryable. |
| Timetable and session generation | Timetable version/status or generated session identifiers and counts by outcome; trigger scheduling result and ineligible-period reason. |
| Session detail and override | Session state/version, effective schedule and room/faculty, eligible trigger time, aggregate room-observation status, individual evidence status, and review state. No aggregate count is represented as individual proof. |
| Draft and approval | Session version, saved-entry count, approval state, audit reference, and outbox state/reference when approval succeeds. |
| Corrections | Correction identifier, current/base/new record versions, decision state, approver scope, and any follow-on synchronization state. |
| Edge verification event | Accepted event reference, idempotency outcome, evidence state, and review requirement. Receipt of a credential event does not itself finalize attendance. |
| Occupancy observation and heartbeat | Observation/node reference, accepted timestamp, quality state, and aggregate count if present. These outputs are not student identities or attendance decisions. |
| Device, policy, staff, and audit administration | Created/updated resource identifier, resulting version/state, and audit event reference; secrets are never returned. |
| ECAP outbox and reconciliation | Opaque outbox/session reference, attempt state, reconciliation status, conflict category, and escalation requirement. External identifiers appear only to authorized scopes. |
| Analytics | Metric definitions, numerator/denominator, completeness flags, reporting window, and role-scoped aggregates as defined in [Analytics_Design.md](./Analytics_Design.md). Management outputs exclude student-level fields. |
| Local ECAP test double | Test response category and opaque test reference only. This is not a Webpros response contract. |

Common success and error envelopes, access scope, idempotency, concurrency, and audit behavior are defined in §2 and the endpoint catalogue. Endpoint-specific decision policy remains subject to institutional approval. Missing a response field in a former YAML response is not evidence that the application was validated.

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 3 & Member 1 | Proposed REST API catalog separating staff, edge, administrative and local test-double surfaces |
| 4.0 | 2026-12-12 | Engineering audit | Removed OpenAPI implementation artifact and moved the 41-operation contract into the human-readable specification |
