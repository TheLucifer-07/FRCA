# Project context and boundary

## Purpose

Attendance is a staff-operated tool to help authorized faculty manage class sessions, review attendance evidence, approve changes, and prepare an auditable record. It is designed for one college/department first. It does not replace the institution's official attendance system.

## Current product direction

- React Native mobile is the first faculty client. React web is the second. Both consume one versioned API.
- A Rust modular monolith owns attendance, academic scheduling, identity/authorization, audit, and integration domain rules. Independent workers handle bounded asynchronous work. PostgreSQL is the system of record.
- Redis may be introduced only as a disposable cache after a measured need. PostgreSQL-only is the benchmark and safe baseline.
- The independently staffed AI/ML team owns any optional internal research subsystem. It may provide only a documented, privacy-approved integration boundary; it does not own attendance adjudication.

## Hard product rules

1. Authorized faculty and expressly authorized institutional staff only. There is no student login or student-facing application.
2. ECAP remains the official attendance authority unless the institution approves a tested integration and its operating policy.
3. Missing, late, conflicting, or low-confidence evidence cannot create an automatic absence. Faculty review and correction remain explicit and auditable.
4. No face recognition, biometric identification, or person-level inference from classroom video. Optional vision research is limited to anonymous aggregate room-level signals and requires separate written privacy/security authorization before any data collection.
5. Every permission is checked server-side and scoped to an institution, department, class, subject, and/or assigned session as applicable. Hiding a button is not authorization.
6. Only PostgreSQL stores authoritative records, audit, approvals, durable job state, and transactionally coupled outbox events. Cache failure must never change business correctness.

## Evidence boundary

The source archive and v5 documents are research inputs, not proof of current institutional policy. Supplied class and roster details are unverified. No hardware, cloud provider, cost, ECAP endpoint, approval, or deployment is assumed. See [current state](../../PROJECT_STATE.md) for blockers.
