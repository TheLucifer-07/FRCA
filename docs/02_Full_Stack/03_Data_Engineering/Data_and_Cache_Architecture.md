# Data and cache architecture

## Authoritative data

PostgreSQL is the only system of record for users/roles, section/subject assignments, roster/enrollment, academic calendar and timetable, sessions, attendance candidates and approved records, corrections, audit, durable jobs, transactional outbox, integration cursors/results and idempotency. The existing v5 conceptual model includes 47 entities; treat its dictionary as a design input, not a final schema. Reconcile entity, field, retention and access rules before SQLx migrations.

Use SQLx migrations with review, backup/restore consideration, forward and rollback plan, and schema compatibility for rolling release. Enforce foreign keys, uniqueness, checks, effective-date semantics and transaction boundaries in PostgreSQL. Never introduce a generated migration or data fixture as part of this documentation baseline.

## Redis role

Redis is optional, non-authoritative, cache-aside only. Default operation is PostgreSQL without Redis. No user-facing requirement may depend on the cache being available. No Redis queue, stream, lock, audit, approval, durable record, transactional outbox, or business-critical idempotency key is allowed without a separately evidenced architecture decision; the current direction rejects those roles.

### Cache policy

| Concern | Required behavior |
|---|---|
| Key namespace | `attendance:v1:{institution}:{domain}:{scope}:{entity}:{record-version}`; include tenant/institution and authorization-relevant scope. Do not place names, tokens or raw personal data in keys. Use a new schema prefix on incompatible serialization changes. |
| Authorization | Authorize every request against current server-side policy. Never treat cache possession or cached UI permissions as authority. Cache only already-authorized response projections; re-check scope before serving. |
| Serialization | Versioned, explicit JSON/MessagePack contract with schema version, source row/version, generated-at time and expiry; reject unknown versions and malformed payloads as cache miss. No secrets. |
| TTL/staleness | Set per projection and document a hard maximum stale window. Starting proposals: timetable metadata ≤5 min; read-only dashboard aggregates ≤60 sec; session/attendance review views ≤15 sec; no cached authorization or mutation result. These are design limits to validate against policy and measured workload before implementation. |
| Invalidation | A successful PostgreSQL transaction increments the affected durable cache-version token and writes an invalidation event/outbox record in the same transaction. A worker best-effort evicts/warm-invalidates; expiry is the bound if Redis is down. Never report write success before PostgreSQL commit. |
| Race avoidance | Read the authoritative row/version from PostgreSQL. Key cached projection by that monotonic durable version. A delayed reader can populate an old-version key after a write, but new readers select the new DB version and cannot see it. List/aggregate projections need a durable dependency/version token or must not be cached. |
| Miss/stale/corrupt | Treat as miss, fetch PostgreSQL, apply authorization, validate and populate with TTL plus bounded random jitter. Do not use stale-while-revalidate for policy-sensitive or attendance decision states. |
| Outage/restart | Bound connect/read/write timeout and pool size; short circuit repeated failures with a circuit breaker. On cache read/write failure, use PostgreSQL within DB pool/concurrency limits. Health signals distinguish cache degraded from application unready. Restart/flush is safe; entries rebuild. |
| Stampede | Per-process request coalescing for hot read keys or bounded jitter; do not add distributed locks without evidence. Apply DB concurrency limits and protect critical write pool capacity. |
| Memory/eviction | Set `maxmemory` and an eviction policy suitable for disposable cache, monitor memory/evictions, size to campus measurements, and handle eviction as normal miss. No persistence setting is relied on for correctness. |
| Security | Private network only, authenticated ACL users with command/key-prefix least privilege, TLS where traffic crosses a trust boundary, secret rotation, no public binding, no sensitive payloads, reviewed server distribution/license. |
| Observability | Measure hit/miss, stale rejection, fallback, error/timeout, evictions, memory, invalidation lag, query cost and p50/p95 latency. Avoid labels containing student/user IDs. Alert on sustained fallback/lag without exposing PII. |

### Adoption gate

Benchmark representative PostgreSQL-only requests first, then identical requests with cache. Measure latency, DB load, correctness under concurrent writes, and operational burden on real approved non-sensitive workloads. Adopt Redis only if it materially meets a stated objective, the college IT/legal owner approves hosting/license/network/security, and outage/race/stale/flush acceptance scenarios pass. Otherwise remain PostgreSQL-only.

## Data protection

Classify fields, minimize collection, define ownership and retention, encrypt transport/backups, restrict exports, redact logs, record access, and execute deletion/retention only under approved policy. No production or synthetic student records in this repository.
