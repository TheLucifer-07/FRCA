# Backup and Disaster Recovery Plan

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `OPS-DR-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 5 (SRE Lead) & SysAdmin |
| **Intended Audience** | SysAdmin, DevOps, Backend Engineers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Guarantees zero permanent loss of approved attendance records, correction history, or audit trails across disk failures, operator mistakes, or server loss.

## 2. Recovery Targets (Proposed)
- **Pilot (70 Students):** `RPO <= 15 minutes` (or `<= 24h` if only nightly dump without WAL; **WAL archiving strongly recommended even in Pilot**), `RTO <= 60 minutes`.
- **Campus Production (11,000 Students):** `RPO <= 5 minutes` (continuous WAL archiving + warm standby), `RTO <= 15 minutes`.

## 3. Backup Schedule & Encryption Rules

| Backup Artifact | Frequency | Tool & Format | Encryption & Storage | Retention |
| :--- | :--- | :--- | :--- | :--- |
| **Full PostgreSQL Logical Dump** | Daily (`02:00 IST` off-hours) | `pg_dump -Fc` (custom compressed) | Encrypted via `age` / GPG AES-256 (`backup.dump.age`); copied to **separate campus NAS / off-host server** | 30 daily, 12 monthly |
| **Continuous WAL Segments** | Continuous (`archive_command`) | PostgreSQL WAL files | Encrypted & shipped off-host every <=5 min | 7 days rolling |
| **Config & Secrets Metadata** | On change | Encrypted vault / offline password manager | Never stored unencrypted in Git | Current + 3 versions |

## 4. Mandatory Restore Verification Procedure (Monthly Drill)

An untested backup is assumed broken (`NFR-014`). On the 1st Saturday of every month:
1. Pull latest encrypted backup from off-host storage to an isolated staging container.
2. Decrypt and restore (`pg_restore --clean --if-exists -d attendance_restore_test`).
3. Run automated verification SQL assertions:
   - Table count == 45, triggers (`trg_audit_logs_immutable`, `trg_no_break_sessions`) present.
   - Row count parity check on `attendance_records`, `attendance_record_versions`, `sync_outbox`.
   - Confirm `UPDATE audit_logs` still raises permission/trigger error.
4. Record drill duration (verify `< RTO`) in operations log and destroy test container.

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | Encrypted backup schedule, WAL archiving, and monthly restore verification |
