# ADR-008: PostgreSQL `SKIP LOCKED` Durable Job Queue (Deferring Celery/Redis)

- **ADR Identifier:** `ADR-008`
- **Title:** Use PostgreSQL `FOR UPDATE SKIP LOCKED` for Durable Background Jobs Instead of Celery + Redis
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
We need durable execution, crash lease recovery, and duplicate prevention for `COLLECT_ATTENDANCE`, `SYNC_ECAP`, and `RECONCILE_ECAP` jobs without adding broker infrastructure prematurely.

## Requirements
`NFR-003`, `NFR-004`, `NFR-015`, `NFR-016`, `SCH-011`.

## Alternatives Considered
1. **PostgreSQL `SKIP LOCKED` + partial unique index + lease timeout**
2. Celery `5.7` + Redis
3. APScheduler `v4`

## Evaluation Criteria
Transactional atomicity with attendance state, crash recovery, ops footprint, throughput up to 11,000 students (~77k slots/day).

## Decision
Implement durable job claiming directly in PostgreSQL using `FOR UPDATE SKIP LOCKED` (referencing `pgqueuer` patterns) and 90-second worker leases.

## Justification
At 70 students (~490 jobs/day) and even 11,000 students (~77k jobs/day = ~0.9 jobs/sec average), PostgreSQL handles queue polling effortlessly with zero Redis/RabbitMQ maintenance or split-brain state.

## Consequences
- **Positive:** Zero extra containers; single backup boundary; partial unique index blocks duplicates natively.
- **Negative:** Polling every 5s adds minor constant DB queries (~0.2 QPS), reducible via `LISTEN/NOTIFY`.

## Risks & Reconsideration
- **Reconsideration:** Re-evaluate Redis/brokered worker queues only if job throughput exceeds `500 jobs/sec` or DB CPU saturation is observed in benchmarks.

## References
- `REF-014` (`pgqueuer`), `REF-015` (`APScheduler`), `REF-016` (`Celery`).
