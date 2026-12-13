# Infrastructure and operations baseline

## Deployment boundary

Design for one college and actual institution-owned hosting/network constraints. No cloud provider, server size, camera/network inventory, Redis host, cost or public internet architecture is assumed. Keep application services private behind institution-approved ingress; expose only approved user entry points. Separate API, PostgreSQL, optional cache and workers by least-privilege network path.

## PostgreSQL and workers

Back up encrypted authoritative data, migration metadata and required secrets/configuration under institution policy; test restore to an isolated environment and record RPO/RTO only after the institution sets targets. Monitor connection saturation, storage, query latency, replication/backup health if applicable, job age, retry/dead-letter/manual-review counts, outbox delay and ECAP conflicts. Durable jobs and outbox remain in PostgreSQL.

## Redis operations if approved

Treat Redis as rebuildable cache. Define private network, authentication/ACL, TLS at trust boundaries, memory cap/eviction, safe restart/flush, version upgrade, secret rotation, health/latency/timeout/eviction/fallback/invalidation-lag alerts, and capacity. During outage, shed cache work and fall back to PostgreSQL with bounded concurrency; protect DB pool for state-changing traffic. No Redis backup is required for correctness.

## Monitoring and incident response

Use structured redacted logs, traces and metrics with request/correlation IDs. Avoid student IDs or sensitive content in labels. Define on-call/incident roles, escalation contacts, privacy incident process, evidence preservation, containment, restoration, user communication authority and post-incident review with campus IT. Health/readiness endpoints disclose no sensitive details.

## Change and rollback

Document migrations, backward-compatible rollout, backup/restore point, artifact digest, owner, approvals, stop criteria, rollback or forward-fix choice, and post-deploy validation. If schema rollback would lose valid records, favor reviewed forward repair rather than destructive rollback. Disable unapproved ECAP/ML/cache features by configuration under audited change control.

## Unresolved operations gates

Institution IT must choose hosting ownership/location, OS/runtime support, DNS/TLS, network segmentation, identity provider, secret store, telemetry, backup target/retention, monitoring, maintenance windows, incident contacts, campus runner/deployment route and service hours. Until then, deployment documentation is a baseline, not a runbook for a real system.
