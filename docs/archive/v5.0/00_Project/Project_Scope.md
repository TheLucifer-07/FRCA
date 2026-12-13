# Project Scope Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PROJ-SCOPE-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 1 (Architecture & Technical Lead) |
| **Intended Audience** | Project Team, Faculty, HOD, Principal, Management |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines exact system boundaries, deliverable phases, deployment stages, and explicit exclusions so neither scope creep nor unapproved surveillance capabilities enter the architecture.

## 2. System Boundary Matrix

| Domain | Included in Our Platform | Remains in ECAP | Explicitly Excluded |
| :--- | :--- | :--- | :--- |
| **Student Identity** | Local operational registry uses distinct roll, institution, and ECAP identifiers; audited import/edit after authorization | Authoritative student master, admission records, fee/exam status | Student self-service accounts, logins, or passwords |
| **Timetables & Calendars** | Academic-year calendars, break definitions, versioned section timetables, daily overrides, session generation | Master curriculum & official course registration | General college event booking, room billing |
| **Attendance Capture** | 15-min trigger scheduling, anonymous room occupancy observation, pluggable authorized verification evidence, manual fallback | Official attendance ledger & student-facing percentage display | Passive 1-to-N facial identification over CCTV without legal/institutional approval |
| **Review & Corrections** | Professor session review, exception handling, correction requests, multi-level approvals, immutable version history | Final official record lock & institutional transcript export | Silent overwrites without version history or audit trail |
| **Analytics** | Role-scoped operational & academic dashboards (Professor, HOD, Principal, Management) | Official statutory/university reports | Individual faculty surveillance/punitive ranking from correction counts |
| **Infrastructure** | Classroom/room registry, camera/edge node health monitoring, local edge workers | Not applicable | Continuous video archival or general campus security DVR management |

## 3. Staged Rollout Boundaries

| Stage | Target Population | Infrastructure | ECAP Integration Mode | Precondition Gate |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 0: Documentation and feasibility** | No student records or operational dataset | No deployment | No ECAP connection | Reviewed specifications, source evidence, compatibility research, and decisions |
| **Stage 1: Shadow Pilot (proposed)** | Students on an approved current roster, with approximately 70 as the planning target | Institution-approved server and surveyed edge equipment | No official ECAP writes; roster access requires specific authorization | Site, privacy, verification, roster, timetable, and pilot approvals |
| **Stage 2: Authorized Pilot (proposed)** | Institution-approved section population | Same as Stage 1 | Vendor- and institution-authorized integration with reconciliation | Provisional 99.9% finalized-agreement target evaluated over an approved period |
| **Stage 3: Dept Expansion** | ~500 students (all AI & DS years/sections) | Scaled worker pool + per-wing edge nodes | Production ECAP Adapter | Pilot retrospective + verified multi-year break isolation |
| **Stage 4–5: Campus Scale** | 2,000 -> 5,000 -> 10,000–11,000 students | Read replicas, distributed edge nodes, benchmarked Redis/queue tuning | Batched/rate-limited ECAP Adapter | Proven latency, DB connection, and ops SLA at prior stage |

## 4. Assumptions, Dependencies & Acceptance Criteria

- **Assumption A-01:** Professors have reliable browser access on desktop/tablet/mobile via campus Wi-Fi or LAN to review sessions.
- **Assumption A-02:** Classroom cameras (or authorized edge capture hardware) reside on an isolated campus VLAN reachable by authorized edge workers only.
- The planning brief supplies a provisional mix of 63 regular, 6 lateral-entry, and 1 readmitted student. These classifications and the section roster are unverified; no enrollment facts may be imported from this proposal or the internship-status PDF.
- The seven-period timetable is a planning baseline. Its academic-year conflict and official section designation remain unresolved.
- **Acceptance Criterion:** Every functional module maps cleanly to an entity in [Database_Design.md](../04_Architecture/Database_Design.md) and an endpoint in [API_Specification.md](../04_Architecture/API_Specification.md) with zero student-portal endpoints.

## 5. Related Documents & Revision History
- [Project_Charter.md](./Project_Charter.md)
- [Campus_Scaling_Plan.md](../09_Production_Readiness/Campus_Scaling_Plan.md)

| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Principal Architect | Initial formal scope boundary specification |
