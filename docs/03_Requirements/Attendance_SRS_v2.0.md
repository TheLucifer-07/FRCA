# Software Requirements Specification (SRS) v2.0

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `REQ-SRS-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (Pending Stakeholder Interviews & Policy Sign-Off) |
| **Document Owner** | Entire 5-Member Engineering Team |
| **Intended Audience** | Engineering Team, Faculty, HOD, Principal, Management, QA |
| **Last Updated** | 2026-12-12 |

---

## Table of Contents

1. [Purpose & System Perspective](#1-purpose--system-perspective)
2. [User Classes & Operating Environment](#2-user-classes--operating-environment)
3. [Requirements Sub-Catalogs (`DATA`, `SEC`, `INT`, `CV`)](#3-requirements-sub-catalogs-data-sec-int-cv)
4. [Canonical Cross-References](#4-canonical-cross-references)
5. [Constraints, Assumptions & Dependencies](#5-constraints-assumptions--dependencies)
6. [Revision History](#6-revision-history)

---

## 1. Purpose & System Perspective

This SRS defines the complete software requirements for the **Intelligent Academic Attendance Automation Platform (v2.0)** — an institutional middleware tier operating strictly between classroom infrastructure and the college's **ECAP** system.

- **Confirmed Frontend Mandate:** React + JavaScript (ES6+) + JSX + Vite (`tsx: false` in shadcn/ui, zero TypeScript).
- **Authoritative System Boundary:** ECAP remains the official attendance ledger; **no student portal exists**.
- **Pilot Baseline:** Expected population of 70 in AI & DS, III B.Tech Semester II, section label pending confirmation; Monday–Saturday, seven 50-minute periods, and a 15-minute post-start collection trigger are supplied timetable assumptions. Breaks have no attendance trigger. Confirm current academic-year metadata, enrollment, and break schedule against authorized records.

## 2. User Classes & Operating Environment

- **Staff Users:** `PROFESSOR`, `HOD`, `PRINCIPAL`, `MANAGEMENT`, `SYS_ADMIN`, `ECAP_ADMIN` (details in [Role_Permission_Matrix.md](./Role_Permission_Matrix.md)).
- **Non-Users:** `STUDENT` (zero platform accounts).
- **Environment:** Campus-local Linux server (Docker Compose) on campus LAN + isolated classroom/CCTV VLAN edge nodes + modern Chromium/Firefox/Safari browsers for staff.

## 3. Requirements Sub-Catalogs (`DATA`, `SEC`, `INT`, `CV`)

*(Functional requirements `FR-001`..`FR-025`, Business/Scheduling rules `BR-001`..`BR-008` / `SCH-001`..`SCH-011`, and Non-Functional requirements `NFR-001`..`NFR-018` reside in their dedicated canonical files linked in Section 4.)*

### 3.1 Data Requirements (`DATA-*`)
| Req ID | Title | Specification |
| :--- | :--- | :--- |
| `DATA-001` | **Authoritative ID Mapping** | Reuse ECAP identifiers (`ecap_student_id`, `ecap_subject_code`, `ecap_faculty_id`) mapped to immutable internal UUIDs; never match attendance by student name strings. |
| `DATA-002` | **Identity Uniqueness & Optimistic Versioning** | Enforce unique `ecap_student_id` and `roll_number` per institution; identity edits require reason, increment `record_version`, and trigger revalidation flag if ECAP ID changed. |
| `DATA-003` | **Effective-Dated Temporal Enrollments** | `enrollments` carry `[effective_from, effective_to]` non-overlapping ranges so section transfers and semester promotions never mutate historical rosters. |
| `DATA-004` | **Normalized 3NF Relational Integrity** | Enforce FK constraints (`ON DELETE RESTRICT` on academic/attendance history), CHECK constraints (valid date/time ordering, break exclusion), and partial unique indexes. |
| `DATA-005` | **Immutable Attendance Record Versioning** | Every approval and post-approval correction inserts an immutable row in `attendance_record_versions` preserving prior decision, actor, timestamp, and reason. |
| `DATA-006` | **Data Retention & Deletion Lifecycle** | Configurable retention schedule per institution/DPDP policy supporting post-graduation anonymization/archival without corrupting aggregate institutional statistics. |
| `DATA-007` | **Consistent Calculation & Completeness** | Analytics exclude `CANCELLED` sessions from denominators, handle multi-period labs via configured `attendance_unit_mode`, and expose `unresolved_count` & `sync_pending_count` explicitly. |

### 3.2 Security Requirements (`SEC-*`)
| Req ID | Title | Specification |
| :--- | :--- | :--- |
| `SEC-001` | **Password Hashing & Token Hygiene** | Argon2id password hashing; short-lived JWT in `HttpOnly; Secure; SameSite=Lax` cookie; revocable refresh tokens; optional TOTP MFA for privileged roles. |
| `SEC-002` | **Backend RBAC + Scope Enforcement** | Every API endpoint enforces role + object/department scope in FastAPI `Depends()`; `SYS_ADMIN` barred from attendance edits. |
| `SEC-003` | **Transport & Storage Encryption** | TLS 1.2/1.3 for all web, API, edge, and ECAP traffic; encrypted database backups (`age`/GPG/AES-256). |
| `SEC-004` | **Edge Device & Kiosk Authentication** | Per-device signed credential / mTLS / HMAC token scoped strictly to assigned `classroom_id`, with timestamp replay window (`<= 30s`). |
| `SEC-005` | **Rate Limiting & Brute-Force Defense** | Login lockout (5 failures / 15 min); per-IP and per-device API rate limits; strict CORS allowlist. |
| `SEC-006` | **Input & File Import Hardening** | Pydantic strict types, SQLAlchemy bound parameters, CSV formula-injection neutralization, max file size/row limits, zero XXE/macro execution in XLSX. |
| `SEC-007` | **Tamper-Resistant Append-Only Audit Logs** | PostgreSQL `BEFORE UPDATE OR DELETE` trigger rejects modifications to `audit_logs`; includes `X-Request-ID` correlation IDs. |
| `SEC-008` | **Data Minimization & Purpose Limitation** | Collect zero non-essential student PII; zero raw video frames stored on disk or transmitted outside classroom VLAN. |
| `SEC-009` | **Secrets & Repo Hygiene** | Zero secrets, real student data, photos, or production backups in Git; `.env` templates only; CI secret scanning (`gitleaks`). |
| `SEC-010` | **DPDP Act 2023 / Rules 2025 Readiness** | Privacy notice registry, parental consent workflow flag for `<18` if biometric/optional ID used, breach notification timer (`72h` SLA per DPDP Rules). |

### 3.3 Integration Requirements (`INT-*`)
| Req ID | Title | Specification |
| :--- | :--- | :--- |
| `INT-001` | **Abstract `ECAPAdapter` Boundary** | All ECAP calls go through a clean Python protocol supporting `isolated ECAP test double`, `CSVBatchECAPAdapter`, and future `VendorRestECAPAdapter`. |
| `INT-002` | **Transactional Outbox & Exponential Backoff** | Approved attendance writes `sync_outbox` inside the same ACID DB transaction; worker retries transient errors with jittered exponential backoff up to max attempts before `ESCALATED`. |
| `INT-003` | **Idempotency & Unknown-Outcome Reconciliation** | Every submission carries a deterministic `idempotency_key`; timeouts/lost responses enter `UNKNOWN_OUTCOME` and query `fetch_session_status` before retrying writes. |
| `INT-004` | **Partial Success & Conflict Detection** | Partial batch responses split failed rows cleanly; external manual edits in ECAP surface as `CONFLICT_DETECTED` for ECAP Admin/HOD rather than overwriting silently. |
| `INT-005` | **Rate-Limit & Lock Compliance** | Respect ECAP batch size/RPS limits and `LOCKED_IN_ECAP` rejections (`BLOCKED_ECAP_LOCK`). |

### 3.4 Computer Vision & Edge Requirements (`CV-*`)
| Req ID | Title | Specification |
| :--- | :--- | :--- |
| `CV-001` | **Existing Infrastructure Assessment** | Physical site survey (`CCTV_Infrastructure_Assessment.md`) required per room (`Lecture Room`, `AB-05`, `AB-04`) before enabling CV. |
| `CV-002` | **Anonymous Occupancy Only in MVP** | Edge inference counts `person` class via Apache-2.0 `RT-DETR` / `YOLOX` on ONNX Runtime; zero facial recognition or biometric tracking in MVP. |
| `CV-003` | **Stream Integrity Validation** | Validate NTP clock drift (`<= 15s`), frozen frames (`MAD`), and frame luminance/decode health before emitting counts. |
| `CV-004` | **Non-Penalization Rule** | `LOW_QUALITY`, `FROZEN`, `OFFLINE`, or low occupancy counts NEVER generate absences; professor manual confirmation remains authoritative. |
| `CV-005` | **Local RAM-Only Frame Lifecycle** | Decoded video frames stay in volatile RAM for <= 10s sampling and are immediately freed; only signed JSON telemetry leaves the edge node. |
| `CV-006` | **Device Heartbeat & Health Alerting** | Edge nodes send 60s heartbeats; missed 3 consecutive heartbeats create an `OFFLINE` incident and alert SysAdmin + active professor UI. |

## 4. Canonical Cross-References
- Functional Specifications (`FR-001`..`FR-025`): [Functional_Requirements.md](./Functional_Requirements.md)
- Non-Functional Requirements (`NFR-001`..`NFR-018`): [Non_Functional_Requirements.md](./Non_Functional_Requirements.md)
- Academic Business & Scheduling Rules (`BR-001`..`008`, `SCH-001`..`011`): [Academic_Business_Rules.md](./Academic_Business_Rules.md)
- Role & Scope Matrix: [Role_Permission_Matrix.md](./Role_Permission_Matrix.md)
- End-to-End Traceability: [Requirements_Traceability_Matrix.md](./Requirements_Traceability_Matrix.md)

## 5. Constraints, Assumptions & Dependencies
- Unresolved institutional dependencies (`DEP-001`..`DEP-010`) tracked in [Decision_Register.md](../00_Project/Decision_Register.md).

## 6. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Entire Team | Authoritative SRS v2.0 consolidating DATA, SEC, INT, CV catalogs and linking FR/NFR/Rules |
