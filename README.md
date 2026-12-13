# Intelligent Academic Attendance Platform

**Documentation baseline: v6.1.** This repository is the design and delivery baseline for a staff-operated attendance assistance platform for one academic department. It contains no application implementation or live institutional data.

## Read first

1. [Agent and contributor rules](./AGENTS.md)
2. [Current project state](./PROJECT_STATE.md)
3. [Implementation plan and backlog](./PLANS.md)
4. [Documentation index](./DOCUMENTATION_INDEX.md)
5. [Project scope and requirements](./docs/01_Main/02_Scope_and_Requirements.md)
6. [Architecture and technology decisions](./docs/01_Main/04_Architecture_and_Decisions.md)

## Product boundary

- The first client is a faculty-operated React Native mobile app; the second is a React web app. Both use the same versioned Rust API.
- PostgreSQL is authoritative. Redis is an optional, disposable cache. ECAP remains the institutional source of official attendance until an authorized integration is proven and approved.
- Students have no platform account or student-facing app. Professors and explicitly authorized institutional staff use scoped access; technical administrators cannot make academic attendance decisions.
- No facial recognition or biometric identification is in scope. Computer vision is an optional, internal research track for anonymous room-level signals only; it cannot create an individual presence or absence decision.
- The supplied timetable, provisional 70-student roster, academic-year discrepancy, and policy items are preserved as reported and require institutional confirmation before operational use.

## Repository boundary

Only documentation and preserved source material belong here. Do not add application code, executable migrations, configuration, generated datasets, credentials, student records, footage, or model artifacts in this documentation task. v5.0 documents are preserved under [`docs/archive/v5.0`](./docs/archive/v5.0/README.md) as historical material and are not current specifications.
