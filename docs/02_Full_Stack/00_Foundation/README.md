# Full-stack foundation

This document sets shared conventions for future implementation. It does not add a source tree or configure a project.

## Source-of-truth and module shape

- One root workspace may contain a Rust Cargo workspace, mobile app, web app, and shared documentation. Keep dependency manifests/lockfiles in their owning workspace once implementation is approved.
- Rust domain modules own rules and persistence. Transport handlers validate/translate requests and delegate to domain services; clients do not duplicate authorization or business rules.
- Mobile and web consume the same versioned API and share DTO semantics through the published contract, not cross-runtime source imports.
- Keep AI/ML as a separately owned bounded subsystem. Only the approved interface is part of the full-stack contract.
- Database changes are reviewed SQLx migrations with forward and rollback considerations. The Markdown data model is not executable DDL.

## Engineering rules

- Prefer stable toolchains and compatible locked dependencies; update lockfiles with reviewed dependency changes and supply-chain checks.
- Use JavaScript/JSX for both clients; do not add TypeScript/TSX without a recorded scope decision. Use Rust 2024 for backend code. Python may live only in the independently owned AI/ML subsystem.
- Validate input at API boundaries; enforce authorization server-side at object and organization scope; parameterize SQL; use explicit transactions for approval, audit and outbox coupling.
- Use structured logs with correlation/request IDs and redaction. Never log passwords, tokens, student PII, raw video, or secrets.
- Make state-changing endpoints idempotent through PostgreSQL-backed keys/constraints where required. Redis is not an idempotency authority.
- Keep business time zone explicit (`Asia/Kolkata` for the supplied timetable) and persist unambiguous timestamps; distinguish scheduled from actual start.
- Every change has owner, independent reviewer, linked requirement, tests, security/privacy review, documentation update and rollback note.

## Branch, review and release practice

Use small reviewable branches, protected main, required independent review, required checks, signed/reviewed release artifacts and least-privilege secrets. Do not permit untrusted pull-request code to access production credentials or production runners. Actual branch policies, workflows, signing and environments require institutional repository/IT approval and are specified in the DevSecOps and operations docs.
