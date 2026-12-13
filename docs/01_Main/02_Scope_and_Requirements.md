# Scope and requirements baseline

**Status:** project direction documented; institutional policy and source records need approval. The prior requirement identifiers are retained for traceability in the v5 archive; confirm each against source before implementation.

## In scope

- Faculty workflows to view assigned timetable/session context, collect and review attendance evidence, record manual decisions where policy permits, approve attendance, correct records with reason and audit history, view scoped reports, and manage authorized session overrides.
- Authorized institutional roles for department-wide or institution-wide administration, plus tightly separated technical and integration administration.
- Mobile-first React Native client, secondary React web client, shared versioned API, Rust services/workers, PostgreSQL, operational controls, and an optional Redis cache.
- Timetable/calendar rules, enrollment/roster import through authorized sources, accessibility, audit and reconciliation boundaries.
- Documentation and separately gated AI/ML onboarding for a distinct team.

## Out of scope

- Student accounts, app, self-service attendance or notification portal.
- Automatic official attendance submission, automatic absence based on non-detection, or unreviewed model decisions.
- Facial recognition, biometric templates, named-person detection from cameras, or collection of real student data for research without explicit institutional approval.
- Multi-college SaaS, unapproved scale assumptions, public internet exposure, invented camera/edge infrastructure, or a particular cloud/vendor.
- Redis as a database, durable queue, audit store, transactional authority, or business-critical idempotency store.

## Requirements and legacy identifiers

Preserve existing `FR-*`, `NFR-*`, `BR-*`, `SCH-*`, `DATA-*`, `SEC-*`, `API-*`, `INT-*`, `OPS-*`, `TEST-*`, `ADR-*`, `DEP-*`, and `EXP-*` identifiers where they still apply. The definitive original text is preserved in `docs/archive/v5.0/03_Requirements/`; new requirement IDs must not recycle a retired identifier. In particular, keep the historic invariants: `BR-001` no automatic absence on missing evidence; `BR-005` faculty approval before any official sync; `BR-006` one record per student per attendance unit; `BR-007` no student portal; `BR-008` append-only correction/audit history; `SCH-001..011` scheduling and restart/idempotency controls.

New v6.1 cross-cutting requirements:

| ID | Requirement | Acceptance evidence |
|---|---|---|
| CACHE-001 | PostgreSQL is authoritative; all cache entries are rebuildable and disposable | Restart/flush Redis and demonstrate correct PostgreSQL-backed behavior |
| CACHE-002 | No attendance, approval, audit, durable jobs/outbox, authoritative idempotency, or correction state exists only in Redis | Data ownership review and failure test |
| CACHE-003 | Cache design defines keys, encoding, authorization scope, TTL/staleness, invalidation, races, outage, bounds, memory, security, metrics, and fallback | Design review against full cache checklist |
| INT-001 | Mobile and web use the same versioned API and server-side authorization rules | Contract and role-scope tests across both clients |
| SEC-001 | No identity or student-level decisions from video/CV; aggregate signals cannot determine individual attendance | Threat/privacy review and acceptance scenarios |
| OPS-001 | Campus deployment, CI runners, artifacts, secrets, backups and rollback have explicit owners and trust boundaries | Operations and security sign-off |
| TEAM-001 | Work is divided across 3 full-stack and 3 independent AI/ML engineers with cross-review | Ownership/reviewer assigned in each work item |

## Traceability rule

For every active requirement, record its source/evidence, owner, design location, API/data implications, acceptance tests to create, operational control, and backlog task. Unverified user/story facts remain marked as such. Historical route tables and data entities are not executable contracts until reviewed.
