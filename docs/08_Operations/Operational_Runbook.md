# Operational Runbook Catalog

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `OPS-RB-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 5 (SRE Lead) & Entire Team |
| **Intended Audience** | SysAdmin, ECAP Admin, On-Call Developers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Provides step-by-step triage and recovery runbooks (`RB-001` through `RB-010`) for all critical operational incidents.

---

## 2. Runbooks (`RB-001` to `RB-010`)

### `RB-001`: Classroom Camera Failure / Frozen / Drifted Stream
1. **Trigger:** `CameraStreamUnhealthy` alert or `operational_incidents` (`DISCONNECTED`/`FROZEN`/`DRIFT_REJECTED`).
2. **Immediate Academic Safety:** Confirm professor sees "Manual Fallback Active" banner; zero absences auto-marked.
3. **Diagnosis:** Verify PoE switch link & NVR channel health; test RTSP TCP pull from edge node (`ffprobe -rtsp_transport tcp ...` without logging credentials); check NVR NTP offset.
4. **Resolution:** Reboot camera PoE port / sync NVR NTP / switch device status to `DISABLED` in `/admin/devices` if physical repair takes >1 day -> mark incident `RESOLVED`.

### `RB-002`: Edge-Worker Failure / Offline
1. **Trigger:** `EdgeNodeOffline` (`heartbeat > 180s`).
2. **Steps:** SSH/console to mini-PC on classroom VLAN -> inspect `docker ps` & `docker logs edge-worker` -> check disk space & OOM dmesg -> restart container (`docker compose -f compose.edge.yml up -d`). Spool SQLite auto-flushes queued JSON.

### `RB-003`: Database Outage
1. **Trigger:** `BackendOrDBDown` (`503` on `/readyz`).
2. **Steps:** Instruct faculty via campus notice to record attendance temporarily in paper/ECAP direct -> inspect `docker logs postgres` -> check disk space (`df -h`) -> if clean shutdown/restart needed, restart `postgres` container and verify `SELECT 1` + `/readyz` `200 OK` -> do **not** delete `pg_wal/`!

### `RB-004`: ECAP Outage / Maintenance Window
1. **Trigger:** Multiple `ECAP_NETWORK_UNREACHABLE` / `503` sync attempts.
2. **Steps:** Confirm local staff review & approvals continue normally (`sync_outbox` queues safely). Temporarily pause aggressive polling if maintenance >2h, or let exponential backoff (`max 1h`) hold. Once ECAP returns, verify `/admin/ecap` drains `RETRY_SCHEDULED` backlog.

### `RB-005`: Failed ECAP Synchronization / `UNKNOWN_OUTCOME` / Conflict
1. **Trigger:** `OutboxUnknownOrEscalated` alert.
2. **Steps:** Open `/admin/ecap` -> inspect `sync_attempts` error code:
   - `UNKNOWN_OUTCOME`: Click `[Reconcile Now]` (`POST /api/v1/ecap/reconcile/{session_id}`).
   - `MAPPING_ERROR`: Fix student/subject ID in `ecap_identifier_mappings` and re-queue.
   - `CONFLICT_DETECTED`: Review side-by-side local vs ECAP diff with HOD/Professor -> choose `ACCEPT_ECAP` or `PUSH_LOCAL`.
   - `BLOCKED_ECAP_LOCK`: Coordinate with ECAP Admin to unlock period in ECAP or apply adjustment directly.

### `RB-006`: Academic Scheduler Failure
1. **Trigger:** `SchedulerTriggerLagHigh` or missing morning sessions after `00:15 IST`.
2. **Steps:** Check `docker logs backend-worker` -> verify `TZ=Asia/Kolkata` -> manually invoke `POST /api/v1/sessions/generate` for `today` (idempotent!) -> verify `attendance_jobs` count matches expected 7 periods (minus holidays/breaks).

### `RB-007`: High CPU / Memory / Disk Exhaustion
1. **Trigger:** `HostDiskSpaceLow` (`<15%`) or CPU `>90%` sustained.
2. **Steps:** Check `df -h` & `docker system df` -> prune dangling unused images (`docker image prune -f`) -> verify log rotation (`max-size: 50m`) -> archive old encrypted `pg_dump` files already verified off-host -> never delete active PG volumes.

### `RB-008`: Failed Application Deployment or Migration
1. **Trigger:** Post-deploy `/readyz` fails or `alembic upgrade head` errors.
2. **Steps:** Halt rollout -> verify PG rolled back failed DDL transaction -> redeploy previous pinned `IMAGE_TAG` (`docker compose up -d --wait`) -> run smoke check -> if partial migration occurred, restore pre-deploy snapshot (`RB-010`).

### `RB-009`: Security Incident (Suspected Compromise / Token Leak)
1. **Trigger:** `SecurityAuthzBurst`, `gitleaks` hit, or staff report.
2. **Steps:** Follow [Incident_Response_Plan.md](../05_Security/Incident_Response_Plan.md) immediately: revoke user sessions (`POST /admin/users/{id}/revoke`), lock suspicious accounts/devices, preserve `audit_logs` snapshot, escalate SEV-1 to Principal within 15 min.

### `RB-010`: Backup Restoration Procedure
1. **Trigger:** Disk loss or DB corruption (`FM-017`).
2. **Steps:** Provision clean PostgreSQL volume -> stop `api` and `worker` containers -> fetch latest verified encrypted dump + WAL from off-host NAS -> decrypt (`age -d`) -> run `pg_restore` -> run schema & `audit_logs` integrity check -> start `api` + `worker` -> run ECAP reconciliation across today's sessions.

## 3. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | Complete 10-runbook operational recovery catalog |
