# ADR-004: PostgreSQL as Single Authoritative Transactional Store

- **ADR Identifier:** `ADR-004`
- **Title:** Use PostgreSQL as the Primary Relational, Audit, and Queue Database (No MongoDB/Vector DB)
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
Academic attendance requires strict relational integrity (`students`, `enrollments`, `sessions`, `attendance_records`), non-overlapping temporal dates, immutable audit trails, and ACID coupling between approvals and ECAP outbox rows.

## Requirements
`DATA-001..007`, `NFR-003`, `NFR-004`, `NFR-006`, `NFR-016`.

## Alternatives Considered
1. **PostgreSQL `17`/`19` alone (MVP through Pilot/Dept)**
2. PostgreSQL + MongoDB (audit logs) + Redis (queues) + Vector DB (face embeddings)
3. MySQL 8

## Evaluation Criteria
ACID transactions, `EXCLUDE USING gist`, `SKIP LOCKED`, JSONB audit support, future growth only if measured workload justifies the design; operational simplicity.

## Decision
Standardize on **PostgreSQL (17 LTS / 19)** as the sole persistent store for MVP and Pilot. Reject MongoDB and Vector DBs (`pgvector`/Milvus/Qdrant).

## Justification
Eliminating unnecessary databases avoids split-brain transactions and backup drift. PostgreSQL natively provides GiST exclusion constraints for temporal enrollments, `FOR UPDATE SKIP LOCKED` for queues, JSONB for audit diffs, and range partitioning at campus scale.

## Consequences
- **Positive:** Single backup/restore target; 100% atomic approval+outbox commits; `$0` PostgreSQL License.
- **Negative:** High analytics export loads at 5,000+ students will require materialized views or a read replica.
- **Security / Ops / Cost:** Encrypted `pg_dump` + WAL archiving; zero separate NoSQL/vector patching burden.

## Risks & Reconsideration
- **Reconsideration:** Introduce a read replica at `>= 5,000` students; introduce vector storage only if an institutionally approved biometric project requires similarity search later.

## References
- `REF-012` (`postgres/postgres`), `Database technology.heic` (`SRC-002`).
