# ADR-003: Python 3.12 and FastAPI Modular Backend Framework

- **ADR Identifier:** `ADR-003`
- **Title:** Adopt Python 3.12+, FastAPI, and Pydantic v2 for the Backend API
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
The 5-member AI & DS engineering team is highly proficient in Python, needs human-readable, implementation-independent interface contracts, strict schema validation, and seamless integration with Python CV/ONNX tooling.

## Requirements
`NFR-005`, `NFR-007`, `NFR-010`, `NFR-012` (OpenAPI interoperability).

## Alternatives Considered
1. **Python 3.12+ + FastAPI `0.167` + Pydantic `2.14`**
2. Django + Django REST Framework
3. Node.js (Express/Fastify) or Go (Gin)

## Evaluation Criteria
Team fluency, OpenAPI generation, validation rigor, performance the possible future institutional scope, license permissiveness.

## Decision
Use **Python `3.12`** (compatible with FastAPI `0.167+` and SQLAlchemy `2.1+` requiring `>=3.11`) with **FastAPI**, **Pydantic v2**, and **Uvicorn**.

## Justification
FastAPI dependency injection cleanly centralizes DB sessions and RBAC scope guards (`deps.py`), while keeping domain behavior separate from transport. The API contract is maintained as Markdown in this documentation-only baseline.

## Consequences
- **Positive:** High team velocity; strong runtime request validation; shared Python skills across backend & edge worker.
- **Negative:** GIL limits CPU-heavy tasks inside API workers (resolved by isolating CV to Edge Workers and running 2–8 Uvicorn processes).
- **Security / Ops / Cost:** MIT license (`$0`); ~200 MB RAM/worker; requires `uv` lockfiles for deterministic builds.

## Risks & Reconsideration
- **Risk:** Blocking sync calls accidentally placed in `async def` routes. *Mitigation:* Standardize DB routes as `def` (threadpool) + ESLint/Ruff review rule.
- **Reconsideration:** Only if campus API load exceeds 2,000+ sustained RPS (unlikely at 11k students).

## References
- `REF-001` (`fastapi/fastapi`), `REF-002` (`full-stack-fastapi-template`), `REF-010`.
