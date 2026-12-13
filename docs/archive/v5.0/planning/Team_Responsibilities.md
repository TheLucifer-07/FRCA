# Team Responsibilities & Ownership Matrix

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PLAN-TEAM-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Entire 5-Member Team |
| **Intended Audience** | 5 Developers, Faculty Mentor, HOD |
| **Last Updated** | 2026-12-12 |

---

## 1. Five-Engineer Ownership Matrix

| Member | Primary Role | Owned Modules & Deliverables | Primary Cross-Reviewers | Shared Responsibilities |
| :--- | :--- | :--- | :--- | :--- |
| **Member 1** | Architecture, Tech Lead & ECAP Integration | `docs/04_Architecture/Attendance_HLD_v2.0.md`, ADRs, ECAP boundary, outbox, and reconciler, `reconciler`, `SOURCE_INDEX` | Member 3, Member 5 | Privacy, security, code quality, docs |
| **Member 2** | Computer Vision, CCTV Feasibility & Edge Infra | `Computer_Vision_Feasibility.md`, `CCTV_Infrastructure_Assessment.md`, `Edge_Worker_Design.md`, `edge_worker/`, `EXP-001..011` | Member 1, Member 5 | Privacy (RAM-only), non-penalization |
| **Member 3** | Backend, PostgreSQL, Scheduling & Attendance Engine | `Database_Design.md`, `Data_Dictionary.md`, `Academic_Scheduler_Design.md`, `Attendance_Engine_Design.md`, `MOD-REG`, `MOD-SCH`, `MOD-ATT`, `MOD-COR` | Member 1, Member 5 | Data integrity, ACID locks, API contracts |
| **Member 4** | React+JS Frontend, Staff Workflows & Analytics | `Frontend_Architecture.md`, `Analytics_Design.md`, `frontend/` (pure JS/JSX/Vite, 36 screens), Vitest/RTL | Member 3 (API), Member 5 (a11y/XSS) | Zero TS compliance, WCAG 2.1 AA, `<30s` UX |
| **Member 5** | DevOps, Cybersecurity, Reliability & QA | `docs/05_Security/*`, `docs/07_Testing/*`, `docs/08_Operations/*`, Docker Compose, CI/CD, Playwright E2E, Backup/DR | Member 1, Member 3 | Threat modeling, failure injection, handover |

## 2. Combined Engineering Principles Alignment (`SRC-002`)
Maps 1-to-1 with `Combined engineering principles.heic`: Reliable observations (M2), Correct student/session association (M3), Scalable architecture (M1), Accurate timetable execution (M3), Secure staff access (M5), Valid attendance processing (M3+M5), Duplicate prevention (M3), ECAP integration integrity (M1), Failure recovery (M5), Regression prevention (M5), Data privacy (All), Maintainability & docs (All).

## 3. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Entire Team | Formalized 5-engineer module ownership and peer review matrix |
