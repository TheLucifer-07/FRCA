# Rust backend architecture

## Runtime and workspace direction

Use stable Rust Edition 2024, Axum on Tokio, Tower/Tower HTTP middleware, SQLx with PostgreSQL, Serde, Utoipa/OpenAPI, Reqwest for approved outbound integration, Argon2id for password hashing when local credentials are authorized, and `tracing` for structured telemetry. Use Cargo workspaces to separate deployable API/worker binaries from domain libraries without creating microservices by default. Pin mutually compatible dependencies only after a clean build and CI spike.

## Domain ownership

Suggested modules: identity/session and authorization; institutional organization/roster; academic calendar/timetable; session scheduler; attendance collection/review/approval/correction; reporting; audit; PostgreSQL-backed job/outbox; ECAP adapter (disabled by default); optional cache adapter; health/operations. Each module exposes domain services and data contracts, not another module's tables as a public API.

## Request path

1. Apply request-size/time limits, TLS termination boundary, correlation ID and tracing redaction.
2. Authenticate session/token and resolve current authorization scope from PostgreSQL or a specifically reviewed short-lived identity mechanism. Do not authorize from Redis cache entries alone.
3. Validate typed request and idempotency key where required; use domain service and a SQLx transaction.
4. Enforce record uniqueness, state transition, audit append, and transactional outbox/job insert in PostgreSQL.
5. Commit before responding with versioned representation and request/audit correlation reference.
6. Perform slow external work in independent Rust workers; reconcile outcomes back into PostgreSQL. Retry with bounded backoff and explicit terminal/manual-review state.

## Attendance invariants

- Missing/unavailable/inconclusive evidence => review state; never infer official absence.
- Only explicit authorized faculty approval can move a candidate record to approved and create an eligible integration outbox event.
- Corrections append version/audit entries with actor, scope, reason, before/after and timestamps; no silent overwrite or deletion.
- Enforce uniqueness and state transitions in database constraints/transactions as well as service code.
- ECAP errors/conflicts remain visible and reconcilable; platform state never claims sync success before remote confirmation.

## Failure behavior

PostgreSQL unavailable means state-changing requests fail safely and visibly; do not acknowledge writes that did not commit. Worker restart recovers durable jobs from PostgreSQL leases/claims. Redis unavailable follows the documented cache fallback. External integration timeout leaves a durable pending/retry or reconciliation state, not an assumed success. Bound request, DB-pool, outbound, worker concurrency and retry budgets; expose readiness separately from liveness.

## Security and diagnostics

Use centralized server-side object-scope authorization, strict DTO allowlists, prepared queries, secret rotation, password throttling and audit for privileged changes. Health endpoints reveal no sensitive information. Traces exclude credentials, student identifiers, video or model outputs that could identify a person. OWASP/API controls are specified in the security source.
