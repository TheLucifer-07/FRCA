# ADR-005: SQLAlchemy 2.1 ORM (Separate from Pydantic) and Alembic Migrations

- **ADR Identifier:** `ADR-005`
- **Title:** Use SQLAlchemy 2.1 ORM, Psycopg 3, and Nested Alembic Instead of SQLModel
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
`full-stack-fastapi-template` uses `SQLModel` to combine ORM and Pydantic schemas, whereas our domain requires normalized PostgreSQL tables, partial unique indexes, GiST exclusion constraints, PostgreSQL triggers, and explicit `FOR UPDATE SKIP LOCKED` queries. The current proposed DDL has 47 tables; its versioned migration and full regression suite remain pending.

## Requirements
`DATA-004`, `NFR-003`, `NFR-010`.

## Alternatives Considered
1. **SQLAlchemy `2.1.x` + Pydantic `2.14.x` + Alembic `1.20.x` + Psycopg `3.3.x`**
2. SQLModel (thin wrapper over SQLAlchemy + Pydantic)
3. Raw `psycopg` SQL without ORM

## Evaluation Criteria
Control over Postgres-specific DDL/locking, clean DTO separation (never leaking DB columns to API), migration determinism.

## Decision
Use **SQLAlchemy 2.1 declarative ORM** strictly for persistence, **Pydantic v2** strictly for API schemas, **Alembic** nested at `backend/app/alembic/`, and **Psycopg 3**.

## Justification
Separating ORM models from API schemas prevents accidental PII/password-hash exposure and avoids SQLModel friction on complex PostgreSQL constraints and triggers.

## Consequences
- **Positive:** Explicit SQL locking control; clean migration history; MIT (SQLAlchemy/Alembic) + LGPL-3.0 package (`psycopg`).
- **Negative:** Slightly more boilerplate mapping ORM <-> Pydantic DTOs.
- **Security / Ops:** Parameterized queries prevent SQLi; CI verifies forward & downgrade migrations.

## Risks & Reconsideration
- **Risk:** Alembic `--autogenerate` misses custom PL/pgSQL triggers. *Mitigation:* Mandatory manual review of every migration + CI schema diff check.

## References
- `REF-010` (`SQLAlchemy`), `REF-011` (`Alembic`), `REF-013` (`Psycopg 3`).
