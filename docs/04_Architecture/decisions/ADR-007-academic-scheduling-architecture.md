# ADR-007: PostgreSQL-Backed Academic Calendar & Session Scheduling Architecture

- **ADR Identifier:** `ADR-007`
- **Title:** Database-Backed Precedence Scheduler with Section-Isolated Templates
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
Different academic years have different lunch/morning breaks (`III B.Tech` vs `II B.Tech`), timetables evolve mid-semester, classes get delayed/swapped/cancelled, and breaks must never trigger attendance.

## Requirements
`SCH-001`..`SCH-011`, `FR-006`..`FR-009`.

## Alternatives Considered
1. **Materialized `academic_sessions` + `attendance_jobs` in PostgreSQL**
2. Static cron expressions / APScheduler in-memory jobs
3. Global college-wide period timers

## Evaluation Criteria
Break exclusion guarantee, reactivity to same-day delays/holidays, timezone safety (`Asia/Kolkata` -> UTC), auditability.

## Decision
Materialize daily `academic_sessions` from section-specific `schedule_templates` + effective-dated `timetable_versions` + `academic_calendars` + `daily_overrides`, backed by a PostgreSQL `attendance_jobs` table and DB trigger `trg_no_break_sessions`.

## Justification
Makes every scheduled trigger visible in the DB and UI ahead of time, allows atomic recalculation on delays/cancellations, and enforces break prohibition at the SQL schema level.

## Consequences
- **Positive:** Zero phantom triggers on holidays/breaks; deterministic DST-free IST-to-UTC scheduling; full audit trail of overrides.
- **Negative:** Nightly materialization job must succeed (mitigated by idempotent on-demand fallback on dashboard load / morning check).

## Risks & Reconsideration
- **Risk:** Nightly cron missed due to server reboot at `00:05 IST`. *Mitigation:* Worker checks & runs generation on startup + hourly catch-up check for `today`.

## References
- `Academic_Business_Rules.md`, `Academic_Scheduler_Design.md`.
