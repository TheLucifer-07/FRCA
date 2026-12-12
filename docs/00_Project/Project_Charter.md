# Project Charter

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PROJ-CHARTER-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 1 (Architecture & Technical Lead) |
| **Intended Audience** | Project Team (5 Engineers), HOD (AI & DS), Principal, College Management, ECAP Admin |
| **Last Updated** | 2026-12-12 |

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [Scope & Out-of-Scope](#2-scope--out-of-scope)
3. [Terminology](#3-terminology)
4. [Business Case & Institutional Problem](#4-business-case--institutional-problem)
5. [Project Objectives & Success Criteria](#5-project-objectives--success-criteria)
6. [Governance, Team & Institutional Stakeholders](#6-governance-team--institutional-stakeholders)
7. [Constraints, Assumptions, Dependencies & Risks](#7-constraints-assumptions-dependencies--risks)
8. [Approval Gates & Revision History](#8-approval-gates--revision-history)

---

## 1. Purpose

This charter establishes the engineering mandate, governance structure, institutional boundaries, and phased delivery expectations for the **Intelligent Academic Attendance Automation Platform** — a staff-operated middleware platform bridging classroom infrastructure and the college's existing **ECAP** (Engineering College Automation Package) academic management system.

## 2. Scope & Out-of-Scope

### In Scope
- Staff-operated web platform (React + JavaScript ES6+ + JSX + Vite) for Professors, HODs, Principal/Vice Principal, Management, and System/ECAP Administrators.
- Backend modular monolith (Python + FastAPI + SQLAlchemy + Alembic) backed by PostgreSQL.
- Section-isolated academic calendar, timetable versioning, session generation, and 15-minute post-start attendance initiation.
- Authorized classroom infrastructure management, anonymous occupancy observation interface, and pluggable approved individual verification interface.
- Professor review, correction workflow, versioned audit history, and transactional outbox synchronization/reconciliation with ECAP (via mock adapter initially, authorized adapter upon institutional approval).
- Staged rollout planning starts with the expected **70-student** AI & DS III B.Tech Semester II section. Cohort, current enrollment, section label, and timetable metadata require institutional verification. Future architecture may be evaluated for approximately **10,000–11,000 students** after workload evidence.

### Out of Scope
- Any student-facing portal, login, account, or mobile app (students view official attendance exclusively in ECAP).
- General college ERP features: Learning Management System (LMS), fee management, examination grading, hostel/transport modules.
- Unapproved passive biometric surveillance, centralized facial identity databases over live CCTV, or continuous tracking of individuals.
- Automated bypassing of ECAP authentication, headless browser scraping of ECAP, or unauthorized production ECAP writes.

## 3. Terminology

| Term | Definition |
| :--- | :--- |
| **ECAP** | Existing institutional ERP (Engineering College Automation Package, Webpros Solutions Pvt Ltd); authoritative system of record for official attendance. |
| **Academic Session** | A concrete scheduled class instance (date, period block, subject, section, classroom, assigned faculty, start/end timestamps). |
| **Attendance Trigger** | Calculated timestamp (`actual_or_scheduled_start + 15 minutes` by default) when attendance evidence collection initiates for an eligible session. |
| **Anonymous Occupancy Observation** | Aggregate headcount/presence metrics from classroom video without identifying individual faces; cannot establish individual student attendance. |
| **Individual Verification Evidence** | Independently authorized evidence linking a specific student ID to a session (mechanism pending institutional approval; professor confirmation is always authoritative). |
| **Shadow Mode** | Parallel validation phase where the platform runs alongside manual professor attendance without writing to official ECAP records. |

## 4. Business Case & Institutional Problem

Professors currently record attendance manually during each of the 7 daily 50-minute periods (Monday–Saturday). Manual roll-call consumes teaching time, introduces transcription errors between classroom notes and ECAP, delays visibility for HODs/Principals on student shortages, and creates administrative friction during corrections or laboratory blocks.

This platform eliminates repetitive roll-call overhead while **preserving academic fairness**: missing automated evidence never silently marks a student absent, every automated proposal requires explicit professor confirmation before official submission, and every post-approval change is immutably audited.

## 5. Project Objectives & Success Criteria

| Objective ID | Objective | Proposed Pilot Target |
| :--- | :--- | :--- |
| `OBJ-01` | Automate session resolution and trigger initiation without break/holiday violations | 0 observed trigger events during breaks/holidays |
| `OBJ-02` | Maintain academic correctness and prevent duplicate or wrong-period records | >= 99.9% finalized agreement with ground truth; 0 duplicates |
| `OBJ-03` | Reduce professor administrative time per period | < 30 seconds median professor review time per session |
| `OBJ-04` | Guarantee safe ECAP synchronization and conflict visibility | 100% of approved records reconciled or visibly escalated |
| `OBJ-05` | Deliver institutional continuity beyond student team graduation | Complete SDE docs, ADRs, runbooks, and handover guide |

## 6. Governance, Team & Institutional Stakeholders

### Engineering Team (5 III B.Tech AI & DS Students)
- **Member 1:** Architecture, Technical Leadership, and ECAP Integration (`docs/04_Architecture/*`, `ECAP_Connector_Design.md`)
- **Member 2:** Computer Vision Research, CCTV Feasibility, and Edge Infrastructure (`docs/02_Research/Computer_Vision_*`, `Edge_Worker_Design.md`)
- **Member 3:** Backend API, PostgreSQL Schema, Scheduling, and Attendance Engine (`Database_Design.md`, `Academic_Scheduler_Design.md`, `Attendance_Engine_Design.md`)
- **Member 4:** React + JavaScript Frontend, Staff Workflows, and Analytics (`Frontend_Architecture.md`, `Analytics_Design.md`)
- **Member 5:** DevOps, Cybersecurity, Reliability, and QA Automation (`docs/05_Security/*`, `docs/07_Testing/*`, `docs/08_Operations/*`)

### Institutional Authorities (Approval Required for Live Data/Pilot)
- **HOD (AI & DS):** Timetable confirmation, pilot section authorization, faculty coordination.
- **Principal / Vice Principal:** Institutional attendance policy, academic calendar, pilot sign-off.
- **College Management:** Infrastructure budget approval, hardware reuse, long-term hosting ownership.
- **ECAP Administrator / IT:** Official student/subject IDs, authorized integration interface/test sandbox.

## 7. Constraints, Assumptions, Dependencies & Risks

- **Fixed Frontend Mandate:** React + JavaScript (ES6+) + JSX + Vite only; zero TypeScript.
- **Legal & Privacy Constraint:** Applicable obligations and commencement dates require current counsel review before personal-data processing. The project will not infer that one future date activates every requirement.
- **Critical Unresolved Dependencies:** Tracked in [Decision_Register.md](./Decision_Register.md) and [Open_Questions.md](../../planning/Open_Questions.md).
- **Primary Risks:** Tracked in [Risk_Register.md](./Risk_Register.md).

## 8. Approval Gates & Revision History

| Gate | Requirement | Approver |
| :--- | :--- | :--- |
| **Gate 1: Design Readiness** | Complete SRS, HLD, LLD, DB, API, Security docs | Technical Lead & Faculty Mentor |
| **Gate 2: Design Contract Review** | Review identity, enrollment, session, attendance, and synchronization contracts using non-personal examples only; no operational dataset or application is part of this phase | All 5 Team Members + QA |
| **Gate 3: Physical Site & Policy Sign-off** | CCTV audit, verification method choice, DPDP review, timetable resolution | HOD, Principal, Management, ECAP Admin |
| **Gate 4: Shadow-Mode Pilot** | 30 teaching days in parallel without modifying live ECAP | HOD & Principal |

### Related Documents
- [Project_Scope.md](./Project_Scope.md)
- [Attendance_Project_Idea_v1.0.md](../01_Product/Attendance_Project_Idea_v1.0.md)
- [Team_Responsibilities.md](../../planning/Team_Responsibilities.md)

| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-12-12 | Project Team | Initial concept baseline |
| 2.0 | 2026-12-12 | Principal Architect | Formalized charter, governance, gates, and JS frontend constraint |
