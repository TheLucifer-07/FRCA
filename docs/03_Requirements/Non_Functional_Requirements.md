# Non-Functional Requirements & Service Level Objectives

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `REQ-NFR-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (All numeric targets are proposed engineering targets, not achieved benchmarks) |
| **Document Owner** | Member 5 (SRE/QA Lead) & Member 1 (Architect) |
| **Intended Audience** | Engineering Team, Management, Principal |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines measurable non-functional requirements (`NFR-001` to `NFR-018`) across all 18 operational dimensions, plus proposed Pilot vs. Campus-Scale SLIs, SLOs, RTO, and RPO. **No metric below represents a measured production outcome.**

---

## 2. Proposed Service-Level Indicators, Objectives & Recovery Targets

| Tier | Pilot Target (70 Students) | Campus Production Target (11,000 Students) |
| :--- | :--- | :--- |
| **Availability (Teaching Hours 08:00–16:30 IST Mon–Sat)** | `>= 99.0%` (proposed) | `>= 99.9%` (proposed; <= 2.6 hr/yr teaching-hour downtime) |
| **SLI: API Success Rate (`!5xx`)** | `>= 99.5%` | `>= 99.95%` |
| **SLI: Trigger Execution Precision** | `99.9%` within `trigger_at + 15s` | `99.9%` within `trigger_at + 20s` |
| **RTO (Recovery Time Objective)** | `<= 60 minutes` (single host restore) | `<= 15 minutes` (standby failover / container recreate) |
| **RPO (Recovery Point Objective)** | `<= 15 minutes` (WAL / frequent pg_dump) | `<= 5 minutes` (continuous WAL archiving + replication) |

---

## 3. Detailed Non-Functional Requirements (`NFR-001` to `NFR-018`)

| NFR ID | Category | Metric | Proposed Target | Measurement Procedure | Test Env | Dependencies / Assumptions | Acceptance Criteria | Consequences of Failure |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `NFR-001` | **Availability** | Staff API & Web uptime during college hours | Proposed objective: `>= 99.0%` pilot / `>= 99.9%` future campus; requires owner approval and measurement | Prometheus `/healthz` + blackbox probe every 30s | Staging / Pilot | Campus power/UPS + LAN | Probes succeed; manual paper fallback ready if down | Professors delayed; manual roll call required |
| `NFR-002` | **Reliability** | Automated trigger & manual fallback resilience | `0` lost sessions; Manual fallback available for every eligible session (proposed requirement; validate operationally) | Failure-injection tests killing edge worker/camera | Staging | Local DB up | Camera/internet outage never blocks manual attendance | Attendance uncollectable during outage |
| `NFR-003` | **Data Consistency** | Official record uniqueness & state integrity | `0` duplicate `(attendance_unit_id, student_id)`; `0` `PENDING_REVIEW` synced | Concurrent DB stress test + SQL constraint audit | Integration CI | PostgreSQL ACID constraints | DB rejects duplicate inserts; outbox only receives `APPROVED` | Double-counted student attendance or unfair absences |
| `NFR-004` | **Durability** | Approved record & outbox persistence | `0` lost approved records across crash/restart | `kill -9` worker/backend mid-sync; verify PG WAL recovery | Staging | `synchronous_commit = on` | Approved records & outbox survive abrupt power loss | Loss of official academic records |
| `NFR-005` | **Performance** | API latency & professor review speed | Response-time and review targets to be approved before representative benchmark; `<30 s` review is an unvalidated planning target | Locust/k6 load script + UAT timing | Staging | Indexed PostgreSQL queries | P95 meets thresholds at 2x peak concurrent load | Faculty reject platform as slower than roll call |
| `NFR-006` | **Scalability** | Linear growth `70 -> 11,000` students | Capacity and response-time thresholds defined from a verified workload and benchmark | Parametric non-personal workload benchmark after scope and workload approval | Perf Bench | Partitioning & PgBouncer at `>= 2k` | Query plan meets the approved target for representative workloads | Severe slowdown at period boundaries |
| `NFR-007` | **Security** | OWASP ASVS L2 baseline compliance | `0` critical/high vulns; `100%` server-side auth checks | OWASP ZAP + Bandit/Semgrep + RBAC integration tests | CI / Staging | TLS 1.3/1.2 + Argon2id | Unauthenticated/cross-scope requests return `401/403` | Unauthorized grade/attendance tampering |
| `NFR-008` | **Privacy** | Data minimization & frame retention | `0` raw video frames stored/transmitted; privacy controls approved by institutional counsel against applicable law | Network packet inspection + filesystem audit | Edge Bench | Local RAM-only inference | Zero `.jpg`/`.mp4` written on edge or sent to backend | Violation of India DPDP Act 2023 / Rules 2025 |
| `NFR-009` | **Accessibility** | WCAG 2.1 AA (UI) & non-biometric verification | `>= 90` Lighthouse a11y; keyboard-navigable review table; non-biometric alt | `axe-core` Playwright audit + UAT | CI / UAT | shadcn/Radix primitives | Zero critical `axe` violations; full keyboard flow | Excludes disabled, masked, or visually impaired users |
| `NFR-010` | **Maintainability** | Code modularity, JS lint, docs currency | `>= 80%` backend unit/integration coverage; `0` `.ts`/`.tsx` in FE | Pytest coverage + ESLint + CI checks | CI | Coding standards enforced | New dev sets up local stack in `< 30 min` | System unmaintainable after team graduates |
| `NFR-011` | **Usability** | Professor onboarding & review efficiency | `< 30 s` review time; `>= 85%` first-attempt task success in UAT | Timed UAT across 5 faculty members | UAT | Intuitive exception-first table | Faculty complete review without help guide | Staff revert to paper registers |
| `NFR-012` | **Interoperability** | OpenAPI 3.1 contract & ECAP adapter isolation | All approved routes documented in the Markdown API specification; integration mechanism selected only after ECAP confirmation | Contract review and implementation-level schema checks when implementation exists (`openapi-spec-validator`) | CI | Pydantic schema generation | Frontend & Mock ECAP match contract 100% | Tight vendor coupling breaks on ECAP upgrade |
| `NFR-013` | **Observability** | Structured logs, Prometheus metrics, health probes | `100%` requests carry `X-Request-ID`; `/metrics` & `/healthz` exposed | Scrape test + fault log check | Staging | `structlog` + Prometheus | Alerts fire within `60 s` of edge/ECAP failure | Silent job failures discovered weeks later |
| `NFR-014` | **Recoverability** | Verified backup restoration | `RTO <= 60 min`, `RPO <= 15 min` (Pilot); monthly restore drill passed | Automated restore into clean container + row checksum | Staging | Encrypted `pg_dump`/WAL backups | Restored DB passes schema & checksum assertions | Permanent data loss on disk corruption |
| `NFR-015` | **Deployment Portability** | Containerized local-first deployment | Runs on any Linux host via `docker compose up` | Fresh Ubuntu LTS VM deploy test | Staging | Docker Engine + Compose v2 | Zero cloud-proprietary lock-in services | Trapped on single developer laptop or pricey cloud |
| `NFR-016` | **Operational Cost** | Annual recurring cloud/software license cost | `$0` recurring SaaS/licensing in Pilot (local campus host + OSS) | License & BOM audit | Planning | Existing college server/PC | All dependencies permissive/approved OSS | Management rejects recurring cloud bills |
| `NFR-017` | **Resource Utilization** | Backend & Edge compute ceiling | API + DB `< 2 GB` RAM (Pilot); Edge `< 75%` CPU, `< 1.5 GB` RAM | `docker stats` + `EXP-010` benchmark | Staging / Edge | ONNX Runtime CPU quantization | Zero OOM kills across 7-period day | Edge node freezes, dropping classroom telemetry |
| `NFR-018` | **Auditability** | Complete immutable change provenance | `100%` approvals, edits, syncs, and logins logged with actor/IP/diff | Audit table verification test + tamper check | Integration CI | PostgreSQL append-only trigger | `UPDATE`/`DELETE` on `audit_logs` fails with DB error | Fails academic/accreditation compliance audit |

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 & Member 1 | Complete 18-category NFR matrix with Pilot vs Campus SLOs |
