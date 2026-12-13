# Maintenance and Institutional Handover Guide

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `OPS-HAND-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 1 (Tech Lead) & Member 5 (Ops Lead) |
| **Intended Audience** | College IT, Incoming Maintainers, Principal, Management |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Ensures long-term institutional ownership and seamless operational continuity after the founding 5-student III B.Tech AI & DS team graduates (`STK-PRI-20`, `STK-MGT-16`).

## 2. Routine Maintenance Schedule

| Cadence | Task | Responsible Role |
| :--- | :--- | :--- |
| **Daily (Automated)** | `00:05 IST` session generation; `02:00 IST` encrypted `pg_dump`; Prometheus alert checks | Worker + Cron |
| **Weekly** | Review `operational_incidents`, `sync_outbox` conflicts, and disk headroom | SysAdmin & ECAP Admin |
| **Monthly** | **Execute Backup Restore Drill** (`OPS-DR-001`); review `pip-audit` / `npm audit` security patches; rotate logs | SysAdmin / Maintenance |
| **Per Semester** | Archive graduated batch enrollments, publish new `timetable_versions`, update `academic_calendars` holidays | HOD & Academic Coordinator |
| **Annually** | Review DPDP retention/anonymization job (`DATA-006`), renew TLS certs, review `attendance_policies` | Principal, Legal, SysAdmin |

## 3. Dependency & Software Update Protocol

1. Dependabot / Renovate opens minor/patch PRs -> CI executes full Pytest + Vitest + Playwright + Alembic downgrade tests.
2. Security CVEs (`Critical`/`High`) patched within 72 hours via staged deploy (`Staging` -> `Production`).
3. Major version upgrades (PostgreSQL, React, Python) require compatibility verification against [Technology_Comparison_Matrix.md](../02_Research/Technology_Comparison_Matrix.md).

## 4. Institutional Handover Checklist (60 Days Before Graduation)

- [ ] **Source Ownership:** Repository resides in an **institution-owned GitHub organization** (never a personal student account) with >= 2 College IT staff holding Maintainer/Owner access.
- [ ] **Infrastructure & Credentials:** All server root keys, `.env` secrets, NVR service accounts, and backup decryption keys transferred to College IT password vault; student developer SSH/prod access revoked cleanly.
- [ ] **Knowledge Transfer Workshops:** 3 recorded walkthrough sessions covering: (1) Architecture & DB (`HLD`/`Database_Design`), (2) Academic Timetable & ECAP Reconciliation, (3) Docker Compose Deployment & Runbooks (`RB-001`..`RB-010`).
- [ ] **Shadow Operation Sign-Off:** Incoming junior student cohort or College IT staff independently execute 1 backup restore drill (`RB-010`) and 1 release rollback (`RB-008`) before final sign-off.

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 & Member 5 | Routine maintenance cadence and post-graduation institutional handover plan |
