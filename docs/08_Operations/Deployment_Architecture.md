# Deployment & DevOps Architecture

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `OPS-DEP-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (Implementation Files Not Yet Created) |
| **Document Owner** | Member 5 (DevOps & SRE Lead) |
| **Intended Audience** | DevOps, Developers, College IT |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines the local-first containerized deployment architecture using Docker Compose across Development, Test, Staging, Pilot, and Production environments, along with CI/CD, TLS, secret handling, and rollback rules.

> **Important Precondition Notice:** Deployment commands below (e.g., `docker compose -f compose.yml ...`) reference planned repository files (`compose.yml`, `Dockerfile`, `.env.example`) that will be authored during the Implementation Phase (`Attendance_SDE_v2.0.md`). They are **not** yet present in this documentation-only phase.

---

## 2. Five-Environment Matrix

| Environment | Purpose | Data & ECAP Mode | Hosting |TLS |
| :--- | :--- | :--- | :--- | :--- |
| **Development** | Individual feature coding | Ephemeral non-personal test identifiers, if separately authorized; no roster fixture is stored in this repository | Dev laptop (`docker compose`) | HTTP localhost |
| **Test (CI)** | Automated Pytest/Vitest/Playwright | Isolated test services and an approved interface test double, if later selected | GitHub Actions runners | N/A |
| **Staging** | Release candidate + failure injection | Parametric non-personal workload for staged scale validation; not executed | Campus staging VM/PC | Self-signed / internal CA |
| **Shadow Pilot** | 30-day parallel run (AI & DS Sec 1) | Real 70 students (authorized); **ECAP write disabled** | Campus Pilot Linux Host | Campus internal TLS |
| **Production** | Official pilot -> Campus scale | Live DB + Authorized `VendorRest`/`CSVBatch` ECAP | Hardened Campus Linux Server | Institutional TLS cert |

---

## 3. Docker Compose Service Topology & Networking

- **Networks:**
  - `edge_ingress` (bridge): `nginx` only exposed on `80/443`.
  - `app_internal` (internal: true): `api`, `worker`, `postgres`, `prometheus`, `grafana` — `postgres` port `5432` is **never** bound to `0.0.0.0` on host in Staging/Pilot/Prod.
- **Persistent Volumes:**
  - `pg_data` (PostgreSQL data directory)
  - `pg_backups` (local encrypted daily dumps before off-box rsync)
  - `prom_data`, `grafana_data`
- **Health Checks:** Every container defines a Docker `HEALTHCHECK` (`api` -> `GET /readyz`, `postgres` -> `pg_isready`, `nginx` -> static ping).

---

## 4. Configuration, Secrets & Reverse Proxy

- **Environment Variables:** Loaded via Pydantic `BaseSettings` from `.env` (gitignored). Mandatory variables: `DATABASE_URL`, `JWT_SECRET_KEY`, `DEVICE_HMAC_MASTER_SALT`, `ECAP_ADAPTER_MODE`, `TZ=Asia/Kolkata`.
- **Secrets Rule:** Never bake secrets into Docker images; in Pilot/Prod use restricted `0600 root:root` env files or Docker secrets mounted at `/run/secrets/`.
- **Nginx Reverse Proxy:** Terminates TLS 1.2/1.3, serves Vite static `dist/` with `Cache-Control: immutable` on hashed JS/CSS and `try_files $uri /index.html` for React Router, applies security headers (`CSP`, `HSTS`, `X-Content-Type-Options: nosniff`), and rate-limits `/api/v1/auth/login` (`10r/m`).

---

## 5. Edge-Worker Deployment & CI/CD Release Workflow

- **Edge Node Deployment:** Standalone `compose.edge.yml` on each classroom mini-PC containing `edge-worker` + bounded local SQLite spool volume (`/var/lib/edge-spool`, capped at 100 MB) + NTP client (`chrony`).
- **GitHub Actions CI/CD:**
  1. **PR Gate:** Ruff + Black/Format check + Pytest (real PG 17 service) -> ESLint + Zero-`.ts`/`.tsx` check + Vitest + Vite build -> Human-readable API contract review and implementation contract validation once implementation exists -> `gitleaks` + `bandit` + `pip-audit` + `npm audit` -> Browser workflow validation against an approved test boundary.
  2. **Release Tag (`vX.Y.Z`):** Build immutable Docker images tagged by Git SHA + SemVer -> push to private/campus registry -> run Trivy scan.
  3. **Deploy & Rollback (Planned Commands):**
     - Pre-upgrade backup (`pg_dump`) -> `docker compose run --rm api uv run alembic upgrade head` -> `docker compose up -d --wait`.
     - **Rollback:** `docker compose run --rm api uv run alembic downgrade -1` (only if DB schema changed & safe) + `IMAGE_TAG=<prev_sha> docker compose up -d --wait`.

## 6. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | Complete 5-env deployment, CI/CD, TLS, and rollback architecture |
