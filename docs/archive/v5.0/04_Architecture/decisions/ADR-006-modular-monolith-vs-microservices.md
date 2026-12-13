# ADR-006: Modular Monolith with Independent Background & Edge Workers

- **ADR Identifier:** `ADR-006`
- **Title:** Adopt a Modular Monolith + Independent Workers Instead of Microservices
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
The system has 10 logical domains (`Student Registry`, `Scheduler`, `Attendance Engine`, `Corrections`, `ECAP Connector`, `Analytics`, etc.) built by a 5-student team starting with 70 students.

## Requirements
`NFR-003` (ACID consistency), `NFR-010`, `NFR-015` (Local Docker portability), `NFR-016` (Low cost).

## Alternatives Considered
1. **Modular Monolith (FastAPI) + Separate Worker Process + Edge Worker Process**
2. 6–8 Independent Microservices + Kafka/gRPC
3. Monolithic single-process app running CV and cron inside web requests

## Evaluation Criteria
Atomic cross-domain transactions, deployment simplicity, independent failure isolation for CCTV & ECAP, team size fit (5 students).

## Decision
Deploy a **FastAPI Modular Monolith** for synchronous staff/edge APIs, a separate **Background Worker** container (`scheduler`, `outbox`, `reconciler`), and distributed **Edge Worker** containers on classroom nodes.

## Justification
Gives microservice-like logical decoupling and worker isolation while keeping academic approvals, versioning, audit logs, and ECAP outbox creation inside one PostgreSQL ACID transaction.

## Consequences
- **Positive:** Zero distributed Saga complexity; fast local debugging; easy horizontal scaling of Uvicorn or workers.
- **Negative:** Requires discipline (import-linter in CI) so modules respect service boundaries.
- **Security / Ops / Cost:** 3–4 lightweight Docker containers total in MVP (`nginx`, `api`, `worker`, `postgres`).

## Risks & Reconsideration
- **Reconsideration:** Extract an individual module (e.g., Analytics Reporting or Edge Ingestion) only if profiling proves resource contention at >=5,000 students.

## References
- `Attendance_HLD_v2.0.md`, `Backend_Architecture.md`.
