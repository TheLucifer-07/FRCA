# Intelligent Academic Attendance Platform

**Documentation baseline v5.0 — research and system design only.** This repository describes a proposed staff-operated attendance assistance platform for an AI & Data Science department, initially scoped to one section of approximately 70 students and designed for evidence-gated growth. It contains no application implementation, operational student records, or live ECAP or classroom-camera access.

## Product boundaries

- ECAP remains the authoritative system for official attendance. The platform has no student-facing application or account.
- The initial department, year, semester, section label, and provisional admission counts require confirmation against authorized institutional records. The supplied timetable’s academic-year metadata also requires correction.
- The confirmed frontend mandate is React with JavaScript ES6+, JSX, and Vite, with no TypeScript. Supporting libraries and backend, database, CV, and operations technologies remain proposed pending source review, compatibility validation, and institutional decisions.
- Computer vision research is limited to authorized, anonymous room-level observation. It cannot determine individual student presence or attendance. Individual decisions require an approved verification method or professor confirmation.
- Missing or inconclusive evidence remains for human review; it cannot automatically create an official absence.
- Student records, classroom footage, credentials, and other sensitive institutional data belong in institution-approved private storage, outside this repository and version control.

## Start here

- [Documentation index](./DOCUMENTATION_INDEX.md) — reading order, domain authorities, and statuses.
- [Documentation review report](./DOCUMENTATION_REVIEW_REPORT.md) — audit scope, consolidation decisions, removals, validation, and outstanding work.
- [Project idea and source baseline](./docs/01_Product/Attendance_Project_Idea_v1.0.md) — preserved original product direction with current-scope notes.
- [Decision register](./docs/00_Project/Decision_Register.md) — institutional decisions and evidence still required.
- [Development roadmap](./planning/Development_Roadmap.md) — proposed, phase-gated plan; not implementation authorization.
- [Documentation validation report](./DOCUMENTATION_VALIDATION_REPORT.md) — structural checks and their limits.

## Repository boundary

This workspace is intentionally documentation-only. Database entities, field definitions, relationships, constraints, and API contracts are specified in Markdown; architecture diagrams remain editable Mermaid. Research findings distinguish verified sources, historical measurements, proposals, and work not executed. No generated datasets or executable database, API, application, or deployment artifacts are retained.
