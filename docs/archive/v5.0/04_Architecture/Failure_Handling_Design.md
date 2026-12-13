# Reliability & Failure-Mode Analysis Design

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-FAIL-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 5 (SRE/QA Lead) & Member 1 (Architect) |
| **Intended Audience** | All 5 Engineers, SysAdmin, ECAP Admin |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Provides a rigorous 31-failure-mode engineering analysis ensuring the platform degrades into **safe, non-penalizing, recoverable states** under hardware, network, schedule, software, and external ECAP faults.

---

## 2. Master Failure-Mode Catalog (`FM-001` to `FM-031`)

*(Columns grouped cleanly so every required attribute — ID, Trigger, Affected, Detection, Immediate Behaviour, Data Consistency, Student/Faculty Impact, Recovery & Retry, Manual Fallback, Logging/Alerting, Owner, Test Cases — is explicit.)*

| ID | Failure Mode & Trigger | Affected Components | Detection Mechanism | Immediate Behaviour & Consistency | Student & Faculty Impact | Recovery, Retry & Manual Fallback | Logging / Alerting / Owner / Tests |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `FM-001` | **Camera Disconnection** (PoE unplug, NVR drop) | Edge Worker, Classroom | RTSP connect timeout `> 5s` | Emits `quality_status=DISCONNECTED`; creates incident; **0 absences written** | Student: none (`PENDING_REVIEW`); Faculty: warning banner | Retry RTSP next session; **Manual attendance UI** | `EDGE_CAMERA_OFFLINE` -> SysAdmin P2 (`TC-FAIL-001`) |
| `FM-002` | **Frozen Video** (NVR loop/stuck frame) | Edge Worker | `MAD < 0.8` across 5 frames | Emits `FROZEN`; rejects count | Same as `FM-001` | Restart camera/NVR sub-stream; **Manual UI** | `EDGE_STREAM_FROZEN` -> SysAdmin P2 (`TC-CV-002`) |
| `FM-003` | **Invalid / Drifted Timestamps** (NTP fail `>15s`) | Edge Worker | `|cam_ts - utc| > 15s` | Emits `DRIFT_REJECTED`; rejects stale frame | Same as `FM-001` | Resync NTP on NVR/edge; **Manual UI** | `EDGE_NTP_DRIFT` -> SysAdmin P2 (`TC-CV-003`) |
| `FM-004` | **Poor Observation Quality** (dark room, heavy glare) | Edge Worker | Luminance/blur thresholds | Emits `LOW_QUALITY`; skips count | Student: none; Faculty: hint unavailable | Check lighting/ROI; **Manual UI** | `EDGE_LOW_QUALITY` -> Info/Warn (`TC-CV-004`) |
| `FM-005` | **Missing Verification Evidence** (no kiosk tap / student missed) | Attendance Engine | Roster student lacks `approved_presence_evidence` | Sets `PENDING_REVIEW` (`BR-001`) | Student never auto-absent; Faculty sees pinned at top | Faculty reviews & marks P/A/L/E in `<30s` | `ATT_UNVERIFIED_PENDING` -> UI badge (`TC-ATT-006`) |
| `FM-006` | **Duplicate Attendance Jobs** (double cron / race) | Scheduler, DB | `uq_active_job_per_session_type` index | Second insert fails gracefully (`ON CONFLICT DO NOTHING`) | Zero duplicate triggers or records | Automatic DB guard | `JOB_DEDUP_SKIPPED` -> Debug (`TC-SCH-011`) |
| `FM-007` | **Incorrect Session Resolution** (wrong timetable version) | Scheduler | Staff spots mismatch pre-approval; validation check | Unapproved session editable via override | Prevented pre-sync if caught; else corrected via `FR-015` | Fix `timetable_versions` + regenerate future `SCHEDULED` | `SCH_VERSION_UPDATED` -> Audit (`TC-SCH-003`) |
| `FM-008` | **Mid-Semester Timetable Changes** | Scheduler | HOD publishes new version `effective_from` | Closes old version; regenerates future unstarted sessions | Past approved sessions untouched | Automatic re-materialization | `TIMETABLE_VERSION_PUBLISHED` -> Audit (`TC-SCH-004`) |
| `FM-009` | **Different Academic-Year Breaks** | Scheduler | Section-isolated `schedule_template_id` | III B.Tech P5 triggers at `12:30` while II B.Tech at lunch | Zero cross-year disruption | Independent templates (`SCH-002`) | Verified by `TC-SCH-006` |
| `FM-010` | **Laboratory Session Ambiguity** (`DL LAB` P3–P5) | Scheduler, Analytics | `attendance_unit_mode` check | Uses configured mode (`MERGED` vs `PER_PERIOD`) | Prevents double/triple weighting | Policy toggle by Principal/ECAP Admin | `TC-SCH-009`, `TC-ANA-002` |
| `FM-011` | **Faculty Substitution** | Scheduler, Auth | `daily_overrides` (`FACULTY_SUBSTITUTION`) | Grants `substitute_faculty_id` temporary session scope | Class proceeds normally | HOD/Prof override API | `SESSION_SUBSTITUTION` -> Audit (`TC-SCH-014`) |
| `FM-012` | **Unexpected Class Cancellation / Holiday** | Scheduler, Jobs | `daily_overrides` / `academic_calendars` | Marks session & pending jobs `CANCELLED`; voids drafts | Excluded from denominator | Automatic cascade | `SESSION_CANCELLED` -> Audit (`TC-SCH-015`) |
| `FM-013` | **Concurrent Attendance Corrections** | Corrections | `record_version != expected_record_version` | Second writer rejected with `409 Conflict` | Zero lost updates | User refreshes latest version & resubmits | `CORRECTION_VERSION_CONFLICT` (`TC-COR-004`) |
| `FM-014` | **Backend API Crash / OOM** | FastAPI / Uvicorn | Docker restart policy + `/healthz` fail | Uncommitted tx rolled back cleanly by PG | Brief UI retry banner; zero corrupt state | Docker auto-restarts Uvicorn in `<5s`; **Paper fallback if prolonged** | Prometheus `TargetDown` -> SysAdmin P1 (`TC-FAIL-002`) |
| `FM-015` | **Background Worker Crash Mid-Job** | Worker | `locked_until < NOW()` lease expiry | Another worker reclaims `CLAIMED` job after `90s` | Max ~90s trigger/sync delay; zero lost jobs | Idempotent re-execution / reconciliation | `WORKER_LEASE_RECLAIMED` -> Warn (`TC-FAIL-003`) |
| `FM-016` | **Database Outage** (PG stopped/unreachable) | PostgreSQL, API | `/readyz` `SELECT 1` fails | API returns `503 Service Unavailable`; Edge spools telemetry locally | Staff use **paper/ECAP direct fallback** | Restart PG; replay edge SQLite spool | `DB_UNREACHABLE` -> SysAdmin P1 (`RB-003`) |
| `FM-017` | **Database Corruption / Bad Write** | PostgreSQL | Checksum error / anomalous crash | Stop writes; avoid overwriting WAL | Temporary read-only/manual fallback | Restore from latest `pg_basebackup` + WAL PITR (`RB-010`) | `DB_CORRUPTION_DETECTED` -> P1 (`TC-REC-001`) |
| `FM-018` | **Campus Internet / WAN Outage** | Edge, Backend, ECAP | External ECAP DNS/TCP timeout | Local LAN API, review, and approvals **keep working 100%**; outbox queues | Zero classroom disruption | Outbox drains automatically when WAN returns | `ECAP_NETWORK_UNREACHABLE` -> Warn (`TC-INT-002`) |
| `FM-019` | **Power Failure** (Classroom or Server Room) | Edge, Server | UPS / heartbeat loss | PG ACID WAL preserves committed data; edge restarts on boot | Manual attendance if classroom UPS absent | Reclaim expired worker leases on boot | `NODE_HEARTBEAT_LOST` -> SysAdmin P2 |
| `FM-020` | **Storage Exhaustion** (Disk > 90%) | Host / PG | Prometheus `node_filesystem_avail_bytes < 10%` | Rotate/archive old logs; pause non-critical exports | Risk of PG read-only freeze if ignored | Alert at 80%/90%; prune old backups/temp files | `DISK_SPACE_CRITICAL` -> SysAdmin P1 (`RB-007`) |
| `FM-021` | **ECAP Rejection (4xx Validation Error)** | Outbox Worker | ECAP returns `400`/`422` (e.g., unmapped student) | Stops auto-retry (`FAILED_ESCALATED`), flags row | Local attendance safe; official ECAP needs fix | ECAP Admin fixes mapping & triggers retry (`RB-005`) | `ECAP_VALIDATION_REJECTED` -> ECAP Admin (`TC-INT-004`) |
| `FM-022` | **ECAP Timeout / 503 Maintenance** | Outbox Worker | Connect timeout / `502`/`503` | Jittered exponential backoff (`30s..1h`) | Queued locally; visible `SYNC_PENDING` badge | Automatic retry drain | `ECAP_TRANSIENT_RETRY` (`TC-INT-002`) |
| `FM-023` | **Partial ECAP Batch Success** | Outbox Worker | ECAP accepts 68/70 rows | Confirms 68; isolates 2 into `reconciliation_records` (`PARTIAL_SYNC`) | 68 students updated; 2 surfaced cleanly | Resolve 2 mapping issues & retry failed slice | `ECAP_PARTIAL_SYNC` (`TC-INT-006`) |
| `FM-024` | **Lost ECAP Response** (Accepted server-side, client timed out) | Outbox Worker | ReadTimeout after socket send | Sets `UNKNOWN_OUTCOME`; **blocks blind retry** | Prevents duplicate ECAP submission | Runs `fetch_session_status()` reconciliation first | `ECAP_UNKNOWN_OUTCOME` -> ECAP Admin (`TC-INT-003`) |
| `FM-025` | **External Attendance Conflict** (Prof edited ECAP directly) | Reconciler | `reconciliation_records` diff != local `attendance_records` | Sets `CONFLICT_DETECTED`; **never silently overwrites ECAP** | Visible conflict alert to HOD & ECAP Admin | Human chooses authoritative source (`ACCEPT_ECAP` or `PUSH_LOCAL`) | `ECAP_EXTERNAL_CONFLICT` (`TC-INT-007`) |
| `FM-026` | **Unauthorized Change Attempt** (Cross-dept / `SYS_ADMIN` edit) | Auth / RBAC | `require_permission` raises `403` | Request denied before DB write; security audit logged | Zero unauthorized academic changes | Security review if repeated | `SEC_AUTHZ_DENIED` -> Security Alert (`TC-SEC-002`) |
| `FM-027` | **Credential / Token Exposure** | Security / Admin | `gitleaks` alert or suspicious IP login | Immediate session revocation (`auth_sessions.revoked_at = NOW()`) & key rotation | Protects student PII | Execute `Incident_Response_Plan.md` (`RB-009`) | `SEC_CREDENTIAL_REVOKED` -> Security P1 |
| `FM-028` | **Software Regression in Release** | CI / Prod | Healthcheck / E2E smoke failure post-deploy | Abort rollout; `docker compose` revert to previous digest tag | Zero prolonged outage | Automated CI gate + pinned image rollback (`RB-008`) | `DEPLOY_ROLLBACK` -> DevOps (`TC-OPS-004`) |
| `FM-029` | **Failed Alembic Migration** | DB / Deploy | `alembic upgrade head` exits non-zero | PG DDL transaction rolls back (`transactional_ddl`); old app image stays up | Prevented downtime before traffic cutover | Inspect SQL, restore pre-migration snapshot if needed | `MIGRATION_FAILED` -> DevOps/Backend (`RB-008`) |
| `FM-030` | **Backup Restoration Failure** | Backup / Ops | Monthly restore drill checksum mismatch | Alert immediately; never rely on untested backup | Potential data loss risk if unfixed | Re-run full `pg_dump` + verify restore on staging (`RB-010`) | `BACKUP_VERIFY_FAILED` -> SysAdmin P1 |
| `FM-031` | **Full Campus Disaster / Host Loss** | Entire Server | Host hardware unbootable | Off-site encrypted backup + Git repo rebuilds stack on replacement Linux host | Manual ECAP attendance during recovery window | Provision Docker host -> restore PG -> reconcile (`RTO <= 60m` Pilot) | `DR_RECOVERY_TRIGGERED` -> Entire Team |

## 3. Diagram & Revision History
- Failure Recovery Sequence: [21_failure_recovery_sequence.mmd](./diagrams/21_failure_recovery_sequence.mmd)

| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 & Member 1 | Complete 31-failure-mode engineering matrix with safe states and recovery owners |
