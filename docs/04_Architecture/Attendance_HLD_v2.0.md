# High-Level Architecture Design (HLD) v2.0

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-HLD-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 1 (Principal Software Architect) |
| **Intended Audience** | All 5 Engineers, Institutional IT, Security Reviewers |
| **Last Updated** | 2026-12-12 |

---

## Table of Contents

1. [Purpose & Architectural Drivers](#1-purpose--architectural-drivers)
2. [Architecture Pattern Comparison & Selection](#2-architecture-pattern-comparison--selection)
3. [System Context & Trust Boundaries](#3-system-context--trust-boundaries)
4. [Component Specifications (11-Attribute Matrix)](#4-component-specifications-11-attribute-matrix)
5. [Inter-Component Communication & Data Ownership](#5-inter-component-communication--data-ownership)
6. [Failure Isolation & Scalability Strategy](#6-failure-isolation--scalability-strategy)
7. [Diagrams & Revision History](#7-diagrams--revision-history)

---

## 1. Purpose & Architectural Drivers

Defines the high-level architecture for the Intelligent Academic Attendance Automation Platform. The architecture prioritizes:
- **Zero-Data-Loss Academic Integrity:** ACID coupling between professor approval and ECAP synchronization outbox.
- **Local-First Cost Efficiency:** Zero paid cloud dependencies; campus-local Docker Compose + mini-PC edge processing.
- **Strict Separation of Duties & Privacy:** Zero student portal; raw video frames never leave the classroom edge VLAN.
- **Incremental Scaling:** Serves 70 students cleanly today without distributed microservice tax, while partitioning cleanly to 11,000 students.

---

## 2. Architecture Pattern Comparison & Selection

| Architecture Option | Pros | Cons | Verdict for 5-Student Team (70 -> 11k) |
| :--- | :--- | :--- | :--- |
| **Option A: Modular Monolith + Independent Background & Edge Workers** | Single ACID PostgreSQL DB; atomic outbox transactions; zero network serialization between modules; fast local dev & debugging; independent scaling of workers & edge nodes. | Requires strict internal Python module boundaries to prevent spaghetti coupling. | **SELECTED (`ADR-006`)** |
| **Option B: Distributed Microservices + Kafka/Redis** | Independent per-service deploys. | Severe ops overhead for 5 students; distributed transactions across Scheduling/Attendance/Outbox require Saga choreography; unnecessary network latency. | **REJECTED** |
| **Option C: Serverless Cloud (AWS Lambda/API Gateway/Managed CV)** | Managed scaling. | Recurring cloud bills; campus CCTV RTSP streams cannot reliably upload 24/7 over college WAN; data residency & internet outage failures. | **REJECTED** |

---

## 3. System Context & Trust Boundaries

The system operates across **four distinct trust and network boundaries** (visualized in [17_security_trust_boundaries.mmd](./diagrams/17_security_trust_boundaries.mmd)):
1. **Zone 1 — Staff Browser Zone (Campus LAN / VPN):** Professors, HODs, Principal, Management, Admins access the React + JS SPA over HTTPS. No student browsers connect here.
2. **Zone 2 — Classroom / CCTV Edge VLAN (Isolated Physical Network):** Existing IP/NVR cameras + verification terminals + local Edge Workers. Outbound internet blocked; edge workers communicate exclusively with the Backend Edge API via TLS + per-device HMAC/mTLS credentials.
3. **Zone 3 — Campus Core Application Server (DMZ / App Host):** Nginx reverse proxy -> FastAPI Modular Monolith + Background Worker (`scheduler`, `outbox_worker`, `reconciler`) + PostgreSQL 17/19 + Prometheus/Grafana (internal ops).
4. **Zone 4 — External Institutional System (ECAP):** Accessed strictly by the `ECAP Outbox Worker` through the `ECAPAdapter` interface over vendor-authorized TLS/VPN or authorized batch export.

---

## 4. Component Specifications (11-Attribute Matrix)

| Component | Responsibility | Inputs | Outputs | Dependencies | Data Ownership | Protocol | Exec | Failure Behaviour | Resource Req (Pilot) | Scaling Mechanism | Security Boundary |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Staff Web App (React+JS+Vite)** | Staff UI for review, registry, analytics, ops | User actions, REST JSON | HTTPS API calls | Nginx, Backend API | None (stateless client) | HTTPS / JSON | Sync | Shows offline banner & retry; manual fallback always accessible | Static files (~2 MB) | Nginx/CDN caching | CSP, XSS escaping, HttpOnly cookie |
| **Reverse Proxy (Nginx)** | TLS termination, static serving, rate limiting | Client HTTPS | Proxied HTTP to API / static SPA | FastAPI, TLS certs | None | HTTPS -> HTTP | Sync | Returns 502/503 JSON; logs error | < 64 MB RAM | Keepalive / worker processes | Rate limits, security headers |
| **Auth & Staff Access Module** | Login, JWT/cookie issue, RBAC+scope enforcement | Credentials, TOTP, cookies | Auth context, audit events | PostgreSQL | `staff`, `roles`, `role_assignments`, `auth_sessions` | In-process DI / HTTPS | Sync | Fail-closed (`401`/`403`) | Shared API worker | Stateless JWT + DB refresh check | Argon2id, lockout, MFA |
| **Student Registry & Enrollment** | Student CRUD, CSV/XLSX import, temporal enrollments | CSV/XLSX, JSON forms | Validated students, roster queries | Auth, PostgreSQL | `students`, `enrollments`, `ecap_identifier_mappings` | In-process / HTTP | Sync | Rolls back entire bad batch; returns error report | Shared API worker | Indexed `ecap_student_id` | Sanitized import, scope checks |
| **Academic Calendar & Scheduler** | Period/break templates, timetable versions, session/job generation | Calendars, timetables, overrides | `academic_sessions`, `attendance_jobs` | PostgreSQL | `academic_calendars`, `period_definitions`, `timetable_versions`, `daily_overrides`, `academic_sessions` | In-process + Worker poll | Sync / Async | Idempotent re-generation; never schedules breaks/holidays | < 128 MB worker | `SKIP LOCKED` job claiming | HOD/Principal scope for versions/cancels |
| **Classroom & Device Mgmt** | Room/camera/kiosk registry, heartbeats, incident alerts | Device metadata, 60s heartbeats | Health status, `operational_incidents` | PostgreSQL, Alerting | `classrooms`, `edge_nodes`, `devices`, `device_health`, `operational_incidents` | HTTPS JSON | Sync / Async | Missed heartbeats -> `OFFLINE` incident & manual fallback | Minimal | Partitioned health logs | Per-device scoped token; `SYS_ADMIN` only |
| **Edge Worker (CV & Verification)** | Local RTSP decode, quality/freeze/NTP checks, anonymous person count, verification relay | RTSP stream, verification terminal events | Signed JSON occupancy & presence evidence | OpenCV, ONNX Runtime, FFmpeg, Backend Edge API | Volatile RAM frames only (0 disk persistence) | RTSP (in) -> HTTPS JSON (out) | Async | Emits `FROZEN`/`OFFLINE` alert; never invents absence | 1–2 CPU cores, 1.5 GB RAM / 4–8 rooms | Add mini-PC edge nodes per wing/building | Isolated CCTV VLAN; HMAC + replay timestamp |
| **Attendance Processing Engine** | Evidence validation, state machines, policy eval, atomic approval | Presence evidence, professor decisions | `attendance_records`, `attendance_record_versions`, `sync_outbox` | Scheduler, Policy, PostgreSQL | `attendance_records`, `attendance_record_versions`, `approved_presence_evidence` | In-process ACID | Sync | Rejects unreviewed `PENDING_REVIEW` approvals (`422`) | Shared API worker | Row-level `FOR UPDATE` per session | Assigned-professor scope check |
| **Correction & Approval Workflow** | Post-approval correction requests, escalated approvals, optimistic concurrency | Correction requests, versioned decisions | New record versions, resync outbox jobs | Attendance Engine, Policy | `correction_requests`, `correction_approvals` | In-process ACID | Sync | `409 Conflict` on stale `record_version` | Shared API worker | Optimistic version column | Windowed prof vs HOD/Principal escalation |
| **ECAP Integration Adapter & Outbox Worker** | Claim `sync_outbox`, push via `Mock`/`CSV`/`Vendor` adapter, reconcile `UNKNOWN_OUTCOME` | `sync_outbox` rows, ECAP responses | Official sync status, `reconciliation_records` | PostgreSQL, External ECAP | `sync_outbox`, `sync_attempts`, `reconciliation_records` | HTTPS / Batch / DB | Async | Exponential backoff; reconcile before retry; escalate conflicts | < 128 MB worker | Configurable rate-limited worker pool | Vaulted ECAP creds; zero browser scraping |
| **Analytics & Reporting** | Scoped views, shortage lists, time-saved ROI, exports | Queries & filters | JSON charts, CSV/PDF exports | PostgreSQL views/MVs | Read-only views (`mv_*`) | SQL / HTTPS | Sync | Degrades to live query or shows completeness warning | Shared / PG Read Replica at 5k+ | Indexed views -> PG read replica | Strict role/dept/no-PII filters |
| **Audit & Monitoring** | Append-only audit trail, Prometheus metrics, logs | Domain events, HTTP telemetry | Structured JSON logs, `/metrics` | PostgreSQL, Prometheus, Grafana | `audit_logs` | In-process / HTTP scrape | Sync / Async | DB trigger blocks tamper; Prometheus alerts on down targets | ~256 MB (Prom+Grafana) | Retention rotation | Append-only DB trigger; internal ops only |

---

## 5. Inter-Component Communication & Data Ownership

- **Within the Modular Monolith:** Modules communicate through explicit Python service interfaces (`services/`) sharing a single SQLAlchemy `Session` per request so business state changes + `sync_outbox` + `audit_logs` commit in **one atomic PostgreSQL transaction**. Modules must never import another module's private ORM models directly for writes; cross-module writes go through service methods.
- **API <-> Workers:** Decoupled via PostgreSQL tables (`attendance_jobs`, `sync_outbox`) + optional `LISTEN/NOTIFY` wakeup.
- **Edge Workers <-> Backend:** Strictly HTTPS POST (`/api/v1/edge/*`) using signed device tokens and idempotency keys.

---

## 6. Failure Isolation & Scalability Strategy

- **Edge/Camera Failure:** Isolated to the specific classroom; triggers `MANUAL_FALLBACK` banner in the professor's session UI without affecting scheduling, approvals, or other rooms.
- **ECAP Failure:** Isolated by `sync_outbox`; professors continue reviewing and approving attendance locally with zero data loss.
- **Scaling Path:** Vertical/process scale Uvicorn workers (1 -> 8) -> PgBouncer + PG partitioning (`>= 2,000` students) -> PG Read Replica for analytics (`>= 5,000` students) -> distributed edge nodes (~20 mini-PCs at 11,000 students).

---

## 7. Diagrams & Revision History

- C4 Context: [01_system_context.mmd](./diagrams/01_system_context.mmd)
- High-Level Architecture: [02_high_level_architecture.mmd](./diagrams/02_high_level_architecture.mmd)
- Container Architecture: [03_container_architecture.mmd](./diagrams/03_container_architecture.mmd)

| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 | Complete HLD v2.0 with 11-attribute component matrix and trust boundaries |
