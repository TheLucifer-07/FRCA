# Project state

**Baseline:** v6.1 documentation direction, 13 December 2026 (Asia/Kolkata).  
**Repository state:** specification and planning only; no implementation is present in this repository audit.

## What is known

- Product intent is a faculty/staff attendance assistance workflow for one department, initially based on a supplied section timetable and approximately 70 students.
- The user-directed stack is React Native mobile first, React web second, Rust with Axum/Tokio/SQLx, PostgreSQL as the authoritative store, and optional Redis cache.
- Six-person team shape: three full-stack engineers and three separate AI/ML engineers. Detailed AI/ML design is owned by that team and is not part of the full-stack specification.
- ECAP remains authoritative for official attendance. The platform must not silently write official records; any future connector requires institution-approved access and an explicit faculty approval boundary.
- The source timetable identifies AI & DS, III B.Tech, II Semester, Section 1, 2023 admitted batch, AY 2025–2026, and effective date 07 December 2026. The date metadata conflicts and must be clarified.
- Prior v5 docs report roster categories of 63 regular, 6 lateral-entry, and 1 readmission student. Treat these as provisional aggregate claims, not verified current enrollment.

## Status by evidence

| Area | State | Evidence / next gate |
|---|---|---|
| Product scope and constraints | Documented | v6.1 request; confirm with institutional sponsor before pilot |
| Timetable and roster facts | Supplied, unverified | Registrar/HOD-approved current timetable and roster; resolve academic-year/effective-date mismatch |
| Requirements | Documented; historical IDs retained | Review policy and traceability with HOD, faculty, and ECAP owner |
| Mobile/web/backend architecture | Selected project direction; exact dependencies unpinned | Compatibility spike and institutional device/distribution review |
| PostgreSQL data model | Conceptual historical design, not implementation | Review v5 data dictionary against current requirements before schema work |
| Redis | Optional design only; no service selected or running | Benchmark PostgreSQL-only baseline, approve license/hosting, then decide whether to add |
| ECAP integration | Research/design only | Written authorization, interface details, test environment, and reconciliation owner |
| AI/ML subsystem | Reserved for separate team; no implementation or training artifacts | AI/ML team onboarding and privacy authorization before experiments |
| Security/privacy approvals | Not approved | Institutional counsel, data protection owner, and IT review |
| Tests, deployments, live integrations | Not implemented or executed | Begin only through approved implementation plan |

## Blocking unknowns

1. Confirm timetable version, academic year, effective date, and whether this is the current class roster.
2. Confirm attendance policy, correction/appeal rules, approval authority, and whether ECAP permits an integration.
3. Confirm institution-owned Android/iOS devices, OS versions, faculty connectivity, app distribution and signing arrangements, and available build hardware.
4. Confirm hosting location, campus IT ownership, network boundaries, backup target, retention, incident contacts, and supported operating hours.
5. Obtain institutional privacy/security review for any personal data. No camera/video or ML data collection is approved by this state document.

## State transition rule

Update this file when repository evidence changes. Record what changed, its evidence, date, owner, and resulting state. A proposed design becomes implemented only when source exists; tested only after tests run; approved only with recorded approval; and deployed only with deployment evidence.
