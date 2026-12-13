# Development Roadmap (14-Week Plan to Shadow Pilot)

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PLAN-ROAD-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED — implementation-plan review required before application work |
| **Document Owner** | Member 1 (Tech Lead) |
| **Intended Audience** | 5-Developer Team, Faculty Mentor, HOD |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Sequences work from engineering foundation through operational gates. This roadmap is a proposed plan, not authorization to start application implementation. The project brief requires review of this plan before full implementation. Until reviewed, work is limited to the audit, documentation, source research, dependency validation and decision resolution described in Phase 0.

## 2. Milestone Timeline (Effort Ranges for 5 Part-Time Student Engineers)

| Milestone | Weeks | Focus | Est. Effort (Team Total) | Exit Gate |
| :--- | :---: | :--- | :---: | :--- |
| **M0: Engineering foundation** | Before implementation | Complete documentation corrections, source-level research, dependency compatibility, secure repository setup and open decisions | Planning only | Plan review |
| **M1: Academic foundation** | Estimate W1–W5 after plan review | Staff auth, student registry, authorized roster import, enrollment lifecycle/readmission, schedules and sessions | 100–130 person-hrs | `CP-2` |
| **M2: Overrides, Corrections & Reconciler** | W6–W8 | Delays, room swaps, labs, section transfers, optimistic corrections, `UNKNOWN_OUTCOME` reconciliation | 90–120 person-hrs | `CP-3` |
| **M3: Computer vision engineering** | Estimate W9–W11 after authorizations | Authorized video path, anonymous occupancy baseline, controlled evaluation, edge inference and monitoring | 90–120 person-hrs | `CP-4` |
| **M4: Role Analytics, Security & Perf** | W12–W14 | 24 metrics (HOD/Prin/Mgmt), ZAP scan, 11k load bench, backup restore drill, UAT | 80–110 person-hrs | `CP-5` |
| **M5: Physical Site Survey & Approvals** | Parallel W4–W14 | Complete `DEP-001..011` (CCTV audit, ECAP SLA, counsel-reviewed privacy protocol, corrected timetable, approved roster) | Institutional | Gate 3 Sign-off |
| **M6: Real classroom shadow pilot** | After Gates 1–4 | Operate with an authorized current roster and independent attendance reference; no official ECAP writes | Ops + QA | Signed pilot exit criteria |
| **M7: Authorized Live Pilot & Scaling** | Post-Shadow | Enable authorized ECAP sync for 70 -> 500 -> 2,000 -> 5,000 -> 11,000 | Staged | Scaling Gates |

## 3. Phase Execution Specifications

All file paths below are proposed locations following the current SDE. The supplied folder has no application source tree. Tests are required acceptance work for a later implementation phase; none of the application tests below has been run. Member references map to the ownership matrix in [Team Responsibilities](./Team_Responsibilities.md).

### Phase 0 — Engineering foundation (Member 1 lead; all cross-review)

- **Prerequisites:** none; this is the current authorized audit/documentation phase.
- **Modules / source files:** documentation only: `DOCUMENTATION_GAP_ANALYSIS.md`, `DOCUMENTATION_VALIDATION_REPORT.md`, `docs/02_Research/*`, `docs/04_Architecture/*`, `docs/05_Security/*`, `planning/*`; establish secure Git repository after institutional data policy is agreed.
- **Interfaces / migrations:** review the human-readable API and database contracts and decision owners; no application API implementation or migration yet.
- **Configuration / errors / security:** no secrets or actual roster/video in repository; define approved environment-variable/secret-store matrix, PII classification and retention; list unresolved inputs as blockers rather than defaults.
- **Required checks:** human-readable database/API contract review, portable links, diagram render review, dependency lock resolution and OS/CPU install matrix. Existing evidence and pending checks are in `DOCUMENTATION_VALIDATION_REPORT.md`.
- **Acceptance / definition of done:** gap analysis has owner, evidence, severity and status; one canonical spec per domain; implementation roadmap reviewed by project owner/faculty; open institutional dependencies are assigned. No application implementation begins before this gate.
- **Responsible:** Member 1 coordinates; Member 2 CV research; Member 3 data/schema; Member 4 frontend stack; Member 5 security/validation.

### Phase 1 — Academic foundation (Member 3 lead; Members 1, 4, 5 cross-review)

- **Prerequisites:** Phase 0 plan review; approved schema/API decisions; No operational or fictional student dataset is stored. Any later test data must be transient and non-personal; real import requires `DEP-005`, `DEP-007`, `DEP-011` evidence and separate import approval.
- **Modules / source files:** `backend/app/services/auth_service.py`, `registry_service.py`, `enrollment_service.py`, `scheduler_service.py`; `backend/app/api/v1/students.py`, `sessions.py`, `auth.py`; `frontend/src/features/registry/*`, `frontend/src/features/schedule/*` (JavaScript/JSX only).
- **Interfaces / migrations:** staff auth endpoints; student dry-run/import/approval contract; enrollment-history endpoints; timetable/version and session-generation APIs. Reviewed Alembic migration for proposed data model plus any later amendments. ECAP identifiers stay nullable/unresolved until verified.
- **Configuration / errors / security:** auth secrets in secret manager, CSV/XLSX parser caps, authorized actor/approver scopes, idempotency keys, row-level safe errors, transactional import, audit history and fail-closed roster eligibility.
- **Required tests:** auth scopes, duplicate ID/roll handling, unresolved mappings, multiline/Unicode names, dry-run determinism, import idempotency, admission/readmission/transfer intervals, roster generation and timetable breaks/holidays.
- **Acceptance / definition of done:** academic identities are not inferred; one student can be readmitted without rewriting history; no unapproved real data enters; schema migrations and API contracts pass review; failures leave no partial import.
- **Responsible:** Member 3 registry/scheduler; Member 1 auth boundaries; Member 4 staff flows; Member 5 security and QA.

### Phase 2 — Attendance infrastructure (Member 3 lead; Members 1, 4, 5 cross-review)

- **Prerequisites:** Phase 1 academic entities and schedule/session contracts; official attendance thresholds remain configuration placeholders until `DEP-008`, `DEP-009`, `DEP-010` are approved.
- **Modules / source files:** `attendance_service.py`, `correction_service.py`, durable worker and outbox/reconciler modules; `frontend/src/features/review/*`, `frontend/src/features/corrections/*`.
- **Interfaces / migrations:** evidence intake, draft attendance, review/approval, correction, audit/version history, occupancy telemetry and ECAP outbox APIs; migration for constraints and index updates discovered in code review.
- **Configuration / errors / security:** separate attendance decision/review/approval/sync states; durable job TTL; optimistic record version; transactionally write attendance + history + outbox; missing evidence remains pending/manual.
- **Required tests:** replay/idempotency, unrostered evidence, concurrent approvals/corrections, retry/unknown outcome, stale jobs, permission scope, break and canceled sessions.
- **Acceptance / definition of done:** every approved change has actor, evidence, policy version and immutable history; no anonymous observation directly changes an individual mark; all API error paths are documented and tested.
- **Responsible:** Member 3 engine; Member 1 integration/outbox; Member 4 professor workflow; Member 5 concurrency/failure tests.

### Phase 3 — Computer vision engineering (Member 2 lead; Members 1, 5 cross-review)

- **Prerequisites:** `DEP-001..005` authorization, site survey, camera read-only access, approved data protocol, approved local research environment, target hardware inventory, reviewed Phase 0 plan.
- **Modules / source files:** `edge_worker/capture.py`, `quality.py`, `inference.py`, `telemetry.py`; model/evaluation artifacts kept in controlled storage outside Git; canonical specs `Computer_Vision_Model_Design.md`, `Model_Training_and_Evaluation.md`, `ML_Model_Lifecycle_and_MLOps.md`, `Video_Processing_Architecture.md`.
- **Interfaces / migrations:** signed aggregate occupancy endpoint and device-health endpoint; schema changes only through reviewed migration. No student identifiers, boxes or frames cross the edge boundary.
- **Configuration / errors / security:** camera allowlist, secret rotation, bounded buffers, quality thresholds calibrated from approved evidence, frame-free telemetry, signed model artifacts, TTL-bounded JSON spool or drop-and-alert.
- **Required tests:** authorized test stream, frozen/stale/dark/blur frames, CPU/RAM/thermal, disconnect/reconnect, clock drift, export parity and no-image-persistence review.
- **Acceptance / definition of done:** model selection based on locked held-out results and target-device measurements; quality failure abstains; written CV and privacy approval; rollback exercised. Occupancy remains aggregate only.
- **Responsible:** Member 2 pipeline/model; Member 1 API/security boundary; Member 5 test protocol and deployment review.

### Phase 4 — Individual verification and system integration (Members 1 and 3 co-lead)

- **Prerequisites:** approved individual method and accessibility alternative (`DEP-004`), approved policy, implemented Phase 2 evidence interface, approved non-personal integration test boundary; real synchronization remains blocked by `DEP-006`/`DEP-007`.
- **Modules / source files:** `verification_service.py`, method-specific adapter behind `VerificationProvider`, `backend/app/adapters/ecap/*`, controlled integration tests.
- **Interfaces / migrations:** session-scoped credential/manual-confirm event; scoped ECAP adapter with idempotency and reconciliation; any new columns need reviewed Alembic migration and OpenAPI update.
- **Configuration / errors / security:** short-lived tokens, replay defense, least privilege, no raw credential storage, unresolved mappings block sync, vendor errors classified without leaking PII.
- **Required tests:** duplicate/replay, terminal loss, unknown identifier, offline behavior, ECAP test boundary timeout/partial success/conflict and correction resync.
- **Acceptance / definition of done:** approved method works with accessible fallback; occupancy is still not individual evidence; test-boundary and authorized sandbox behavior documented separately; all sync paths auditable.
- **Responsible:** Member 1 ECAP contract; Member 3 attendance transaction; Member 4 staff exception UI; Member 5 fault tests.

### Phase 5 — Real classroom shadow pilot (Member 5 QA lead; institution accountable)

- **Prerequisites:** Gates 1–4; approved actual roster/current enrollment; written privacy and CCTV authorization; verified timetable; independently confirmed attendance reference; trained staff and stop/incident plan.
- **Modules / source files:** deployed reviewed versions of API, staff UI, edge worker and runbook; no direct production ECAP-write credentials.
- **Interfaces / migrations:** read-only or local shadow store; no official ECAP mutation. Pilot records tied to opaque session references and independently approved evaluation protocol.
- **Configuration / errors / security:** manual fallback per session, data minimization and retention, incident contact and disable switch; stop on privacy incident, misidentification, unresolved cohort or operational harm.
- **Required tests:** readiness drill, daily reconciliation, outages, missing evidence, accessibility alternative and data deletion verification.
- **Acceptance / definition of done:** pre-registered thresholds met across all required slices, all disagreements reviewed, no unresolved high-severity privacy/security defects, and signed pilot report. No target is inferred from an aggregate occupancy count.
- **Responsible:** Member 5 QA report; Member 2 camera health; Member 3 attendance; institution authorizes and owns results.

### Phase 6 — Authorized institutional integration (Member 1 lead; ECAP administrator approves)

- **Prerequisites:** Phase 5 exit approval; official ECAP specification/version and sandbox; verified identifier crosswalk; correction and reconciliation policy; written ECAP administrator and principal approval.
- **Modules / source files:** production adapter configuration, secret manager policy, outbox worker and reconciliation runbooks.
- **Interfaces / migrations:** vendor-approved API/file/DB contract only; no browser scraping or guessed endpoints. Any schema change requires reviewed migration and backward-compatibility plan.
- **Configuration / errors / security:** least-privilege scoped integration credential, rate limits, idempotency, unknown-outcome reconciliation before retry, approval gates and audit trail.
- **Required tests:** sandbox contract tests, duplicate replay, timeout after remote commit, partial batch, period lock, conflict, credential revocation and rollback.
- **Acceptance / definition of done:** sandbox and correction semantics signed off; rollback and reconciliation proven; controlled deployment window approved; no student can edit records directly.
- **Responsible:** Member 1 adapter; Member 3 consistency; Member 5 recovery; ECAP administrator provides contract and approval.

### Phase 7 — Production readiness (Member 5 lead; institution accepts operations)

- **Prerequisites:** Phase 6 controlled integration, security review, pilot evidence, named operational owner, approved budget and recovery objectives.
- **Modules / source files:** deployment manifests, backup/DR and incident runbooks, monitoring/alerts, support/handover package.
- **Interfaces / migrations:** production promotion is versioned; database upgrades require tested forward/rollback plan and maintenance window; monitoring and alert ownership are explicit.
- **Configuration / errors / security:** backups encrypted and restore-tested, key rotation, patch policy, access reviews, retention automation, incident notification process and disaster recovery objectives.
- **Required tests:** security assessment, peak/concurrency and recovery tests, restore drill, edge loss, ECAP outage, alert delivery and decommissioning.
- **Acceptance / definition of done:** independent readiness review approves each gate; no open critical/high risk; staffing and support accepted; measured SLOs and operational costs recorded. Campus expansion proceeds by evidence stages only.
- **Responsible:** Member 5 operations/security; Member 1 architecture; College IT and institutional approvers accept service ownership.

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 | 14-week engineering roadmap + shadow mode and staged expansion |
| 3.0 | 2026-12-12 | Engineering audit | Added phase prerequisites, modules, interfaces, migrations, controls, tests, acceptance and plan-review gate |
