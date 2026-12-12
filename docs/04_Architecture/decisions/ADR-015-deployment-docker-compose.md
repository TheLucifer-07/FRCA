# ADR-015: Local-First Docker Compose Deployment (Deferring Kubernetes)

- **ADR Identifier:** `ADR-015`
- **Title:** Deploy via Docker Compose on Campus Linux Host Instead of Kubernetes or Cloud PaaS
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
The platform runs on campus infrastructure starting with 70 students, zero cloud budget, and a 5-student team responsible for long-term handover to college IT.

## Requirements
`NFR-001`, `NFR-015`, `NFR-016`, `NFR-017`.

## Alternatives Considered
1. **Docker Compose v2 (`nginx`, `frontend-build`, `api`, `worker`, `postgres`, `prometheus`, `grafana`)**
2. Kubernetes (k3s/EKS)
3. Bare-metal systemd Python virtualenvs without containers

## Evaluation Criteria
Ops simplicity for college IT handover, zero cloud cost, offline LAN continuity, reproducible dev/staging/prod parity.

## Decision
Standardize on **Docker + Docker Compose v2** on Ubuntu LTS Linux with pinned container digests, Nginx TLS reverse proxy, and automated `pg_dump`/WAL backup timers. Reject Kubernetes and paid cloud services.

## Justification
Delivers clean container isolation and repeatable upgrades/rollbacks without requiring a dedicated Kubernetes administrator after the student team graduates.

## Consequences
- **Positive:** One-command startup (`docker compose up -d`); `$0` cloud bills; works offline on campus LAN.
- **Negative:** Single-host SPOF in Pilot (mitigated via UPS, tested backups, `RTO <= 60m`, and paper fallback).

## Risks & Reconsideration
- **Reconsideration:** Evaluate multi-node HA (active-standby PG + load balancer) at `>= 2,000` students; Kubernetes only if college IT already operates an institutional cluster.

## References
- `Deployment_Architecture.md`, `Cost_and_Scalability_Analysis.md`.
