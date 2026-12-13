# Database Data Dictionary

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-DICT-001` |
| **Version** | 4.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 3 (Data & Database Architect) |
| **Intended Audience** | Backend, Data, Security, QA Engineers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines proposed entities, field definitions, ownership, relationships, integrity constraints, sensitivity classifications and retention considerations in documentation only.

---

## 2. Sensitive Data Classification & Retention Legend

| Classification | Description | Retention Policy (Default — Pending `DEP-005`) |
| :--- | :--- | :--- |
| **PII-ACADEMIC** | Student identity, enrollment and attendance records | Retention and deletion schedule must be set by the institution and counsel before collection. |
| **PII-STAFF** | Staff identity, account, role, and access records | Retention and deletion schedule must be set by the institution. |
| **SECRET-AUTH** | Password verifiers, MFA secrets, device credentials | Store using approved protections; revoke promptly when access ends; define deletion schedule institutionally. |
| **INTERNAL-OPS** | Timetables, classrooms, device health, outbox metadata | Minimize and retain only for the approved operational purpose and duration. |
| **AUDIT-IMMUTABLE** | Audit events and attendance versions | Preserve integrity; retention and archival schedule requires institutional approval. |

---

## 3. Entity and Relationship Catalogue (47 Proposed Entities)

The table below describes domain purpose, ownership, cardinality, lifecycle behavior, and data classification. Values are definitions only; no student, staff, or attendance records are included.


| # | Table Name | Purpose | Owner Module | Cardinality / Key Relationships | Delete / Update Behaviour | Classification |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `institutions` | Root college tenant | Org | `1 -> N` campuses, academic_years | `RESTRICT` | `INTERNAL-OPS` |
| 2 | `campuses` | Physical campus site | Org | `N -> 1` institution; `1 -> N` depts | `RESTRICT` | `INTERNAL-OPS` |
| 3 | `departments` | Academic department | Org | `N -> 1` campus; `1 -> N` sections/subjects | `RESTRICT` | `INTERNAL-OPS` |
| 4 | `academic_years` | Year of study & AY label | Academic | `1 -> N` semesters | `RESTRICT` | `INTERNAL-OPS` |
| 5 | `semesters` | Academic term | Academic | `1 -> N` sections | `RESTRICT` | `INTERNAL-OPS` |
| 6 | `schedule_templates` | Year/section-isolated period grid | Scheduler | `1 -> N` periods, breaks, sections | `RESTRICT` | `INTERNAL-OPS` |
| 7 | `sections` | Academic section independent of student admission cohort | Org | `N -> 1` dept, semester, template | `RESTRICT` | `INTERNAL-OPS` |
| 8 | `subjects` | Course/lab/activity definition | Academic | `N -> 1` dept; `1 -> N` sessions | `RESTRICT` | `INTERNAL-OPS` |
| 9 | `staff` | Institutional staff users | Auth | `1 -> N` role_assignments | `RESTRICT` (soft-deactivate) | `PII-STAFF` / `SECRET-AUTH` |
| 10 | `roles` | RBAC role definitions | Auth | `M <-> N` permissions | `RESTRICT` | `INTERNAL-OPS` |
| 11 | `permissions` | Atomic capability codes | Auth | `M <-> N` roles | `RESTRICT` | `INTERNAL-OPS` |
| 12 | `role_permissions` | Role-permission join | Auth | Composite PK | `CASCADE` on role/perm | `INTERNAL-OPS` |
| 13 | `role_assignments` | Scoped role bindings | Auth | `N -> 1` staff, role, dept/section | `CASCADE` on staff | `PII-STAFF` |
| 14 | `auth_sessions` | Active refresh token store | Auth | `N -> 1` staff | `CASCADE` on staff | `SECRET-AUTH` |
| 15 | `faculty_assignments` | Staff-subject-section links | Academic | `N -> 1` staff, section, subject | `RESTRICT` | `PII-STAFF` |
| 16 | `students` | Student master (no login), immutable local UUID, nullable verified institutional/ECAP IDs | Registry | `1 -> N` admission events, enrollments, attendance | `RESTRICT` (`record_version`++) | `PII-ACADEMIC` |
| 16A | `student_admission_events` | Append-only verified admission, readmission, transfer, withdrawal and graduation events; pathway is recorded only on initial admission | Registry | `N -> 1` student; optional academic year | `RESTRICT` | `PII-ACADEMIC` |
| 17 | `enrollments` | Effective-dated section membership; no admission pathway field | Registry | `N -> 1` student, section (GiST non-overlap) | `RESTRICT` | `PII-ACADEMIC` |
| 18 | `student_subject_enrollments` | Elective subject rosters | Registry | `N -> 1` student, subject, semester | `RESTRICT` | `PII-ACADEMIC` |
| 19 | `classrooms` | Lecture rooms, labs, outdoor | Infra | `1 -> N` devices, sessions | `RESTRICT` | `INTERNAL-OPS` |
| 20 | `edge_nodes` | Local classroom compute nodes | Infra | `1 -> N` devices, device_health | `RESTRICT` | `SECRET-AUTH` |
| 21 | `devices` | Cameras, NVR channels, RFID/QR | Infra | `N -> 1` classroom, edge_node | `RESTRICT` | `INTERNAL-OPS` |
| 22 | `academic_calendars` | Holidays, exams, special days | Scheduler | `N -> 1` institution/dept/year | `RESTRICT` | `INTERNAL-OPS` |
| 23 | `period_definitions` | Slot times & `is_break` flag | Scheduler | `N -> 1` schedule_template | `CASCADE` | `INTERNAL-OPS` |
| 24 | `break_definitions` | Explicit break guard records | Scheduler | `1 -> 1` period_definition | `CASCADE` | `INTERNAL-OPS` |
| 25 | `timetable_versions` | Effective-dated section grids | Scheduler | `1 -> N` timetable_entries | `RESTRICT` | `INTERNAL-OPS` |
| 26 | `timetable_entries` | Weekly Mon–Sat slot rules | Scheduler | `N -> 1` version, period, subject, room | `CASCADE` | `INTERNAL-OPS` |
| 27 | `daily_overrides` | Delays, swaps, subs, cancels | Scheduler | `N -> 1` section, period | `RESTRICT` | `INTERNAL-OPS` |
| 28 | `attendance_policies` | Versioned grace/threshold rules | Policy | `1 -> N` academic_sessions | `RESTRICT` | `INTERNAL-OPS` |
| 29 | `academic_sessions` | Materialized daily class | Scheduler | `1 -> N` rosters, jobs, records | `RESTRICT` | `INTERNAL-OPS` |
| 30 | `attendance_units` | Official ECAP counting unit | Attendance | `1 -> 1` primary session; `1 -> N` mapped sessions | `RESTRICT` | `INTERNAL-OPS` |
| 30A | `session_attendance_units` | Maps period slots to `attendance_units` | Attendance | `N -> 1` unit; `1 -> 1` session PK | `CASCADE` on session | `INTERNAL-OPS` |
| 31 | `session_rosters` | Point-in-time student roster | Attendance | `M <-> N` session, student | `CASCADE` on session | `PII-ACADEMIC` |
| 32 | `attendance_jobs` | Durable trigger/sync queue | Scheduler | `N -> 1` session (`SKIP LOCKED`) | `CASCADE` | `INTERNAL-OPS` |
| 33 | `approved_presence_evidence` | Pluggable verification events | Attendance | `N -> 1` session, student, device | `RESTRICT` | `PII-ACADEMIC` |
| 34 | `occupancy_observations` | Anonymous room headcounts | Edge/CV | `N -> 1` session, device (0 PII) | `RESTRICT` | `INTERNAL-OPS` |
| 35 | `attendance_records` | Official local attendance state | Attendance | `UNIQUE (attendance_unit_id, student_id)` | `RESTRICT` (`version`++) | `PII-ACADEMIC` |
| 36 | `attendance_record_versions` | Immutable change history | Attendance | `N -> 1` attendance_record | `RESTRICT` (append-only) | `AUDIT-IMMUTABLE` |
| 37 | `correction_requests` | Post-approval edit requests | Corrections | `N -> 1` attendance_record | `RESTRICT` | `PII-ACADEMIC` |
| 38 | `correction_approvals` | Approver decision record | Corrections | `1 -> 1` correction_request | `RESTRICT` | `AUDIT-IMMUTABLE` |
| 39 | `ecap_identifier_mappings` | Local UUID ↔ ECAP ID reconciliation ledger, with source and verifier evidence | Integration | Unique per entity type and external ID | `RESTRICT` | `PII-ACADEMIC` |
| 40 | `sync_outbox` | Transactional ECAP sync queue | Integration | `N -> 1` session (`SKIP LOCKED`) | `RESTRICT` | `INTERNAL-OPS` |
| 41 | `sync_attempts` | Per-attempt HTTP/IO log | Integration | `N -> 1` outbox | `CASCADE` | `INTERNAL-OPS` |
| 42 | `reconciliation_records` | ECAP mismatch/conflict ledger | Integration | `N -> 1` session, student | `RESTRICT` | `PII-ACADEMIC` |
| 43 | `audit_logs` | Tamper-resistant system audit | Security | Trigger blocks UPDATE/DELETE | `RESTRICT` (trigger) | `AUDIT-IMMUTABLE` |
| 44 | `device_health` | Edge telemetry snapshots | Operations | `N -> 1` edge_node | `CASCADE` | `INTERNAL-OPS` |
| 45 | `operational_incidents` | Camera/ECAP/system alerts | Operations | `N -> 1` classroom/device/session | `RESTRICT` | `INTERNAL-OPS` |

*(Includes `student_admission_events` in addition to the historical 46-entity draft: 47 proposed entities. ECAP mappings begin unresolved; a mapping cannot be treated as verified without a source reference, verifier and verification time.)*

## 4. Logical Field Catalogue

The following summaries define field types, required/optional state, key role, foreign-key targets, uniqueness and defaults. They contain no record examples. They are human-readable design specifications, not an executable schema. Table-level exclusion rules, validation rules, partial uniqueness rules, indexes and transaction constraints are summarized in [Database_Design.md](./Database_Design.md). Retention and access policy remain subject to institutional approval (`DEP-005`).

### `institutions`

`id` — UUID, primary key, database-generated; `code` — VARCHAR(32), required, unique; `name` — VARCHAR(200), required; `timezone` — VARCHAR(64), required, default 'Asia/Kolkata'; `created_at` — TIMESTAMP, required, defaults to creation time; `updated_at` — TIMESTAMP, required, defaults to creation time.

### `campuses`

`id` — UUID, primary key, database-generated; `institution_id` — UUID, required, references institutions.id; `code` — VARCHAR(32), required; `name` — VARCHAR(150), required; `address` — TEXT, optional; `is_active` — BOOLEAN, required, default TRUE; `created_at` — TIMESTAMP, required, defaults to creation time.

### `departments`

`id` — UUID, primary key, database-generated; `campus_id` — UUID, required, references campuses.id; `code` — VARCHAR(32), required; `name` — VARCHAR(150), required; `is_active` — BOOLEAN, required, default TRUE; `created_at` — TIMESTAMP, required, defaults to creation time.

### `academic_years`

`id` — UUID, primary key, database-generated; `institution_id` — UUID, required, references institutions.id; `code` — VARCHAR(32), required; `year_of_study` — SMALLINT, required; `label` — VARCHAR(64), required; `start_date` — DATE, required; `end_date` — DATE, required; `is_active` — BOOLEAN, required, default TRUE.

### `semesters`

`id` — UUID, primary key, database-generated; `academic_year_id` — UUID, required, references academic_years.id; `semester_number` — SMALLINT, required; `name` — VARCHAR(64), required; `start_date` — DATE, required; `end_date` — DATE, required; `is_active` — BOOLEAN, required, default TRUE.

### `schedule_templates`

`id` — UUID, primary key, database-generated; `institution_id` — UUID, required, references institutions.id; `department_id` — UUID, optional, references departments.id; `academic_year_id` — UUID, optional, references academic_years.id; `name` — VARCHAR(120), required; `timezone` — VARCHAR(64), required, default 'Asia/Kolkata'; `default_trigger_offset_min` — SMALLINT, required, default 15; `is_active` — BOOLEAN, required, default TRUE; `created_at` — TIMESTAMP, required, defaults to creation time.

### `sections`

`id` — UUID, primary key, database-generated; `department_id` — UUID, required, references departments.id; `semester_id` — UUID, required, references semesters.id; `schedule_template_id` — UUID, required, references schedule_templates.id; `code` — VARCHAR(16), required; `capacity` — SMALLINT, required, default 75; `is_active` — BOOLEAN, required, default TRUE.

### `subjects`

`id` — UUID, primary key, database-generated; `department_id` — UUID, required, references departments.id; `ecap_subject_code` — VARCHAR(64), required; `short_name` — VARCHAR(64), required; `subject_type` — VARCHAR(32), required; `attendance_unit_mode` — VARCHAR(32), required, default 'PER_PERIOD'; `unit_weight` — NUMERIC(4,2), required, default 1.00; `is_elective` — BOOLEAN, required, default FALSE; `is_active` — BOOLEAN, required, default TRUE.

### `staff`

`id` — UUID, primary key, database-generated; `institution_id` — UUID, required, references institutions.id; `department_id` — UUID, optional, references departments.id; `ecap_faculty_id` — VARCHAR(64), required; `employee_code` — VARCHAR(64), required; `full_name` — VARCHAR(150), required; `email` — VARCHAR(255), required, unique; `password_hash` — TEXT, required; `totp_secret_encrypted` — TEXT, optional; `mfa_enabled` — BOOLEAN, required, default FALSE; `account_status` — VARCHAR(24), required, default 'ACTIVE'; `failed_login_count` — SMALLINT, required, default 0; `locked_until` — TIMESTAMP, optional; `last_login_at` — TIMESTAMP, optional; `created_at` — TIMESTAMP, required, defaults to creation time; `updated_at` — TIMESTAMP, required, defaults to creation time.

### `roles`

`id` — UUID, primary key, database-generated; `code` — VARCHAR(32), required, unique; `name` — VARCHAR(80), required; `description` — TEXT, required.

### `permissions`

`id` — UUID, primary key, database-generated; `code` — VARCHAR(64), required, unique; `description` — TEXT, required.

### `role_permissions`

`role_id` — UUID, required, references roles.id; `permission_id` — UUID, required, references permissions.id.

### `role_assignments`

`id` — UUID, primary key, database-generated; `staff_id` — UUID, required, references staff.id; `role_id` — UUID, required, references roles.id; `scope_type` — VARCHAR(24), required; `department_id` — UUID, optional, references departments.id; `section_id` — UUID, optional, references sections.id; `valid_from` — DATE, required, default CURRENT_DATE; `valid_to` — DATE, optional; `assigned_by` — UUID, optional, references staff.id; `created_at` — TIMESTAMP, required, defaults to creation time.

### `auth_sessions`

`id` — UUID, primary key, database-generated; `staff_id` — UUID, required, references staff.id; `refresh_token_hash` — CHAR(64), required, unique; `issued_at` — TIMESTAMP, required, defaults to creation time; `expires_at` — TIMESTAMP, required; `revoked_at` — TIMESTAMP, optional; `client_ip` — INET, optional; `user_agent` — TEXT, optional.

### `faculty_assignments`

`id` — UUID, primary key, database-generated; `staff_id` — UUID, required, references staff.id; `section_id` — UUID, required, references sections.id; `subject_id` — UUID, required, references subjects.id; `is_primary` — BOOLEAN, required, default TRUE; `effective_from` — DATE, required; `effective_to` — DATE, optional.

### `students`

`id` — UUID, primary key, database-generated; `institution_id` — UUID, required, references institutions.id; `institutional_student_id` — VARCHAR(64), optional; `ecap_student_id` — VARCHAR(64), optional; `roll_number` — VARCHAR(64), required; `full_name` — VARCHAR(150), required; `admission_batch` — SMALLINT, required; `verification_status` — VARCHAR(32), required, default 'ACTIVE'; `record_version` — INT, required, default 1; `created_by` — UUID, optional, references staff.id; `updated_by` — UUID, optional, references staff.id; `created_at` — TIMESTAMP, required, defaults to creation time; `updated_at` — TIMESTAMP, required, defaults to creation time.

### `enrollments`

`id` — UUID, primary key, database-generated; `student_id` — UUID, required, references students.id; `section_id` — UUID, required, references sections.id; `status` — VARCHAR(24), required, default 'ACTIVE'; `effective_from` — DATE, required; `effective_to` — DATE, optional; `created_by` — UUID, optional, references staff.id; `created_at` — TIMESTAMP, required, defaults to creation time; `student_id` — WITH, optional.

### `student_admission_events`

`id` — UUID, primary key, database-generated; `student_id` — UUID, required, references students.id; `event_type` — VARCHAR(32), required; `admission_pathway` — VARCHAR(24), optional; `event_date` — DATE, required; `academic_year_id` — UUID, optional, references academic_years.id; `source_reference` — TEXT, optional; `verification_status` — VARCHAR(24), required, default 'PENDING'; `verified_by` — UUID, optional, references staff.id; `verified_at` — TIMESTAMP, optional; `recorded_by` — UUID, optional, references staff.id; `created_at` — TIMESTAMP, required, defaults to creation time.

### `student_subject_enrollments`

`id` — UUID, primary key, database-generated; `student_id` — UUID, required, references students.id; `subject_id` — UUID, required, references subjects.id; `semester_id` — UUID, required, references semesters.id; `effective_from` — DATE, required; `effective_to` — DATE, optional.

### `classrooms`

`id` — UUID, primary key, database-generated; `campus_id` — UUID, required, references campuses.id; `code` — VARCHAR(32), required; `name` — VARCHAR(120), required; `building` — VARCHAR(64), required; `room_type` — VARCHAR(32), required; `cv_observation_enabled` — BOOLEAN, required, default TRUE; `capacity` — SMALLINT, required, default 75; `is_active` — BOOLEAN, required, default TRUE.

### `edge_nodes`

`id` — UUID, primary key, database-generated; `campus_id` — UUID, required, references campuses.id; `node_code` — VARCHAR(64), required, unique; `hostname` — VARCHAR(120), required; `vlan_ip` — INET, optional; `api_key_hash` — CHAR(64), required; `status` — VARCHAR(24), required, default 'ACTIVE'; `last_heartbeat_at` — TIMESTAMP, optional; `created_at` — TIMESTAMP, required, defaults to creation time.

### `devices`

`id` — UUID, primary key, database-generated; `classroom_id` — UUID, required, references classrooms.id; `edge_node_id` — UUID, optional, references edge_nodes.id; `device_code` — VARCHAR(64), required, unique; `device_type` — VARCHAR(32), required; `protocol` — VARCHAR(32), required; `stream_endpoint_ref` — TEXT, optional; `status` — VARCHAR(24), required, default 'ACTIVE'; `created_at` — TIMESTAMP, required, defaults to creation time.

### `academic_calendars`

`id` — UUID, primary key, database-generated; `institution_id` — UUID, required, references institutions.id; `department_id` — UUID, optional, references departments.id; `academic_year_id` — UUID, optional, references academic_years.id; `calendar_date` — DATE, required; `day_type` — VARCHAR(24), required; `description` — VARCHAR(200), required; `created_by` — UUID, optional, references staff.id; `created_at` — TIMESTAMP, required, defaults to creation time.

### `period_definitions`

`id` — UUID, primary key, database-generated; `schedule_template_id` — UUID, required, references schedule_templates.id; `slot_code` — VARCHAR(24), required; `slot_order` — SMALLINT, required; `start_time` — TIME, required; `end_time` — TIME, required; `is_break` — BOOLEAN, required, default FALSE.

### `break_definitions`

`id` — UUID, primary key, database-generated; `schedule_template_id` — UUID, required, references schedule_templates.id; `period_definition_id` — UUID, required, references period_definitions.id; `break_name` — VARCHAR(64), required; `attendance_blocked` — BOOLEAN, required, default TRUE.

### `timetable_versions`

`id` — UUID, primary key, database-generated; `section_id` — UUID, required, references sections.id; `version_number` — INT, required; `effective_from` — DATE, required; `effective_to` — DATE, optional; `status` — VARCHAR(24), required, default 'ACTIVE'; `metadata_notes` — TEXT, optional; `approved_by` — UUID, optional, references staff.id; `created_at` — TIMESTAMP, required, defaults to creation time.

### `timetable_entries`

`id` — UUID, primary key, database-generated; `timetable_version_id` — UUID, required, references timetable_versions.id; `day_of_week` — SMALLINT, required; `period_id` — UUID, required, references period_definitions.id; `subject_id` — UUID, required, references subjects.id; `faculty_id` — UUID, optional, references staff.id; `classroom_id` — UUID, required, references classrooms.id; `block_group_code` — VARCHAR(32), optional; `event_type_confirmed` — BOOLEAN, required, default TRUE.

### `daily_overrides`

`id` — UUID, primary key, database-generated; `section_id` — UUID, required, references sections.id; `override_date` — DATE, required; `period_id` — UUID, required, references period_definitions.id; `override_type` — VARCHAR(32), required; `actual_start_time` — TIME, optional; `new_classroom_id` — UUID, optional, references classrooms.id; `substitute_faculty_id` — UUID, optional, references staff.id; `reason` — TEXT, required; `created_by` — UUID, required, references staff.id; `created_at` — TIMESTAMP, required, defaults to creation time.

### `attendance_policies`

`id` — UUID, primary key, database-generated; `institution_id` — UUID, required, references institutions.id; `version_number` — INT, required; `trigger_offset_minutes` — SMALLINT, required, default 15; `late_grace_minutes` — SMALLINT, required, default 15; `shortage_threshold_pct` — NUMERIC(5,2), required, default 75.00; `prof_correction_window_days` — SMALLINT, required, default 7; `late_counts_as_present` — BOOLEAN, required, default TRUE; `excused_counts_as_present` — BOOLEAN, required, default TRUE; `effective_from` — DATE, required; `is_active` — BOOLEAN, required, default TRUE.

### `academic_sessions`

`id` — UUID, primary key, database-generated; `section_id` — UUID, required, references sections.id; `subject_id` — UUID, required, references subjects.id; `period_id` — UUID, required, references period_definitions.id; `classroom_id` — UUID, required, references classrooms.id; `faculty_id` — UUID, optional, references staff.id; `substitute_faculty_id` — UUID, optional, references staff.id; `policy_id` — UUID, required, references attendance_policies.id; `session_date` — DATE, required; `origin` — VARCHAR(24), required, default 'TIMETABLE'; `block_group_code` — VARCHAR(32), optional; `scheduled_start_at` — TIMESTAMP, required; `scheduled_end_at` — TIMESTAMP, required; `actual_start_at` — TIMESTAMP, optional; `trigger_at` — TIMESTAMP, required; `session_status` — VARCHAR(24), required, default 'SCHEDULED'; `approval_status` — VARCHAR(24), required, default 'DRAFT'; `review_duration_seconds` — INT, optional; `session_version` — INT, required, default 1; `created_at` — TIMESTAMP, required, defaults to creation time; `updated_at` — TIMESTAMP, required, defaults to creation time; `classroom_id` — WITH, optional.

### `attendance_units`

`id` — UUID, primary key, database-generated; `primary_session_id` — UUID, required, references academic_sessions.id; `ecap_unit_ref` — VARCHAR(64), optional; `unit_mode` — VARCHAR(32), required; `unit_weight` — NUMERIC(4,2), required, default 1.00.

### `session_attendance_units`

`session_id` — UUID, required, references academic_sessions.id; `attendance_unit_id` — UUID, required, references attendance_units.id.

### `session_rosters`

`session_id` — UUID, required, references academic_sessions.id; `student_id` — UUID, required, references students.id; `enrollment_id` — UUID, optional, references enrollments.id.

### `attendance_jobs`

`id` — UUID, primary key, database-generated; `session_id` — UUID, required, references academic_sessions.id; `job_type` — VARCHAR(32), required; `run_at` — TIMESTAMP, required; `eligible_until` — TIMESTAMP, required; `status` — VARCHAR(24), required, default 'PENDING'; `claimed_by` — VARCHAR(64), optional; `locked_until` — TIMESTAMP, optional; `attempt_count` — SMALLINT, required, default 0; `last_error` — TEXT, optional; `created_at` — TIMESTAMP, required, defaults to creation time; `updated_at` — TIMESTAMP, required, defaults to creation time.

### `approved_presence_evidence`

`id` — UUID, primary key, database-generated; `idempotency_key` — VARCHAR(128), required, unique; `session_id` — UUID, required, references academic_sessions.id; `student_id` — UUID, required, references students.id; `device_id` — UUID, optional, references devices.id; `evidence_source` — VARCHAR(32), required; `confidence_score` — NUMERIC(4,3), optional; `captured_at_utc` — TIMESTAMP, required; `created_at` — TIMESTAMP, required, defaults to creation time.

### `occupancy_observations`

`id` — UUID, primary key, database-generated; `idempotency_key` — VARCHAR(128), required, unique; `session_id` — UUID, required, references academic_sessions.id; `device_id` — UUID, required, references devices.id; `quality_status` — VARCHAR(24), required; `observed_person_count` — SMALLINT, optional; `confidence_avg` — NUMERIC(4,3), optional; `ntp_drift_ms` — INT, optional; `captured_at_utc` — TIMESTAMP, required; `created_at` — TIMESTAMP, required, defaults to creation time.

### `attendance_records`

`id` — UUID, primary key, database-generated; `attendance_unit_id` — UUID, required, references attendance_units.id; `session_id` — UUID, required, references academic_sessions.id; `student_id` — UUID, required, references students.id; `verification_status` — VARCHAR(24), required, default 'UNVERIFIED'; `attendance_decision` — VARCHAR(24), required, default 'PENDING_REVIEW'; `review_status` — VARCHAR(24), required, default 'NOT_REVIEWED'; `approval_status` — VARCHAR(24), required, default 'DRAFT'; `sync_status` — VARCHAR(24), required, default 'NOT_QUEUED'; `version` — INT, required, default 1; `approved_by` — UUID, optional, references staff.id; `approved_at` — TIMESTAMP, optional; `created_at` — TIMESTAMP, required, defaults to creation time; `updated_at` — TIMESTAMP, required, defaults to creation time.

### `attendance_record_versions`

`id` — UUID, primary key, database-generated; `attendance_record_id` — UUID, required, references attendance_records.id; `version_number` — INT, required; `previous_decision` — VARCHAR(24), optional; `new_decision` — VARCHAR(24), required; `change_type` — VARCHAR(32), required; `reason` — TEXT, optional; `changed_by` — UUID, required, references staff.id; `changed_at` — TIMESTAMP, required, defaults to creation time.

### `correction_requests`

`id` — UUID, primary key, database-generated; `attendance_record_id` — UUID, required, references attendance_records.id; `requested_by` — UUID, required, references staff.id; `current_decision` — VARCHAR(24), required; `requested_decision` — VARCHAR(24), required; `reason` — TEXT, required; `required_approver_role` — VARCHAR(32), required; `status` — VARCHAR(24), required, default 'PENDING_APPROVAL'; `base_record_version` — INT, required; `created_at` — TIMESTAMP, required, defaults to creation time.

### `correction_approvals`

`id` — UUID, primary key, database-generated; `correction_request_id` — UUID, required, references correction_requests.id, unique; `decided_by` — UUID, required, references staff.id; `decision` — VARCHAR(16), required; `decision_notes` — TEXT, required; `decided_at` — TIMESTAMP, required, defaults to creation time.

### `ecap_identifier_mappings`

`id` — UUID, primary key, database-generated; `entity_type` — VARCHAR(32), required; `local_entity_id` — UUID, required; `ecap_external_id` — VARCHAR(128), required; `mapping_status` — VARCHAR(24), required, default 'PENDING'; `source_reference` — TEXT, optional; `verified_by` — UUID, optional, references staff.id; `last_verified_at` — TIMESTAMP, optional.

### `sync_outbox`

`id` — UUID, primary key, database-generated; `idempotency_key` — VARCHAR(128), required, unique; `session_id` — UUID, required, references academic_sessions.id; `operation_type` — VARCHAR(32), required; `payload_snapshot` — JSONB, required; `status` — VARCHAR(24), required, default 'PENDING'; `attempt_count` — SMALLINT, required, default 0; `next_retry_at` — TIMESTAMP, required, defaults to creation time; `locked_until` — TIMESTAMP, optional; `claimed_by` — VARCHAR(64), optional; `last_error_code` — VARCHAR(64), optional; `last_error_message` — TEXT, optional; `created_at` — TIMESTAMP, required, defaults to creation time; `updated_at` — TIMESTAMP, required, defaults to creation time.

### `sync_attempts`

`id` — UUID, primary key, database-generated; `outbox_id` — UUID, required, references sync_outbox.id; `attempt_number` — SMALLINT, required; `adapter_name` — VARCHAR(48), required; `http_status` — SMALLINT, optional; `outcome` — VARCHAR(32), required; `external_reference` — VARCHAR(128), optional; `response_summary` — JSONB, optional; `started_at` — TIMESTAMP, required, defaults to creation time; `completed_at` — TIMESTAMP, optional.

### `reconciliation_records`

`id` — UUID, primary key, database-generated; `outbox_id` — UUID, optional, references sync_outbox.id; `session_id` — UUID, required, references academic_sessions.id; `student_id` — UUID, optional, references students.id; `local_decision` — VARCHAR(24), optional; `ecap_decision` — VARCHAR(24), optional; `discrepancy_type` — VARCHAR(32), required; `resolution_status` — VARCHAR(24), required, default 'OPEN'; `resolved_by` — UUID, optional, references staff.id; `resolved_at` — TIMESTAMP, optional; `created_at` — TIMESTAMP, required, defaults to creation time.

### `audit_logs`

`id` — UUID, primary key, database-generated; `occurred_at` — TIMESTAMP, required, defaults to creation time; `actor_staff_id` — UUID, optional, references staff.id; `actor_role` — VARCHAR(32), optional; `request_id` — VARCHAR(64), optional; `action` — VARCHAR(64), required; `entity_type` — VARCHAR(48), required; `entity_id` — VARCHAR(64), required; `before_state` — JSONB, optional; `after_state` — JSONB, optional; `client_ip` — INET, optional; `outcome` — VARCHAR(16), required.

### `device_health`

`id` — UUID, primary key, database-generated; `edge_node_id` — UUID, required, references edge_nodes.id; `recorded_at` — TIMESTAMP, required, defaults to creation time; `cpu_pct` — NUMERIC(5,2), optional; `memory_mb` — INT, optional; `disk_pct` — NUMERIC(5,2), optional; `ntp_offset_ms` — INT, optional; `camera_statuses` — JSONB, required.

### `operational_incidents`

`id` — UUID, primary key, database-generated; `severity` — VARCHAR(16), required; `incident_type` — VARCHAR(48), required; `classroom_id` — UUID, optional, references classrooms.id; `device_id` — UUID, optional, references devices.id; `session_id` — UUID, optional, references academic_sessions.id; `summary` — TEXT, required; `status` — VARCHAR(24), required, default 'OPEN'; `opened_at` — TIMESTAMP, required, defaults to creation time; `resolved_by` — UUID, optional, references staff.id; `resolved_at` — TIMESTAMP, optional; `resolution_notes` — TEXT, optional.


## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 3 | Historical entity dictionary for prior design |
| 3.0 | 2026-12-12 | Engineering audit | Added admission event model, separate identifiers, nullable unresolved mappings and a human-readable field catalogue |
