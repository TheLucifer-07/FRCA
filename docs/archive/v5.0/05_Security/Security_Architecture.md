# Security Architecture Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `SEC-ARCH-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (Aligned to OWASP ASVS v5.0.0) |
| **Document Owner** | Member 5 (Cybersecurity & Ops Lead) |
| **Intended Audience** | All 5 Engineers, College IT, Security Auditors |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines defense-in-depth security controls across identity, authorization, transport, edge devices, file imports, audit protection, and CI/CD hygiene for the Attendance Platform.

## 2. Authentication, Session & Password Security (`OWASP ASVS V2/V3`)

- **Password Hashing:** `Argon2id` (`argon2-cffi`, time=3, memory=64 MiB, parallelism=4). Minimum password length 12 chars for staff; breached-password check optional.
- **Session Tokens:** Short-lived JWT access token (`15 min`, HS256/EdDSA rotated key) stored strictly in `HttpOnly; Secure; SameSite=Lax` cookie — **never** `localStorage` or `sessionStorage`. Opaque 256-bit refresh token hashed (SHA-256) in `auth_sessions` (`8 hr` TTL) enabling instant server-side revocation (`API-ADM-02`).
- **Brute-Force & Lockout:** Rate limit `/auth/login` to `10 req/min/IP` at Nginx + account lockout for `15 min` after `5` failed attempts.
- **MFA:** Optional TOTP (`pyotp`) for Professors; **mandatory** for `PRINCIPAL`, `SYS_ADMIN`, and `ECAP_ADMIN` in Pilot/Production.

## 3. Authorization & Separation of Duties (`OWASP ASVS V4`)

- Backend dependency `require_permission(perm_code)` + scope check (`section_id` / `department_id` / `institution_id`) executes on **every** endpoint (`SEC-002`).
- **BOLA / IDOR Prevention:** Never trust client-supplied `department_id` or `faculty_id` filters without intersecting against `current_staff.scopes`.
- **Admin Abuse Prevention:** `SYS_ADMIN` lacks `attendance:review_approve`, `correction:*`, and `student:update_identity` permissions; `audit_logs` has a PostgreSQL trigger blocking `UPDATE`/`DELETE` even by the app DB role.

## 4. API, Transport & Input Protection (`OWASP ASVS V5/V13/V14`)

- **Encryption in Transit:** TLS 1.2/1.3 (Nginx reverse proxy) for all browser and edge connections; PostgreSQL TLS (`sslmode=require`) in multi-host deployments.
- **Encryption at Rest:** Full-disk encryption (LUKS) recommended on campus server/edge mini-PCs; `age`/GPG AES-256 encryption mandatory on all `pg_dump` backups.
- **CSRF & CORS:** `SameSite=Lax` cookies + `X-CSRF-Token` double-submit header on state-changing routes; strict `CORS_ALLOWED_ORIGINS` allowlist (no `*` wildcard with credentials).
- **XSS Prevention:** React JSX escaping + strict `Content-Security-Policy` (`default-src 'self'; script-src 'self'; object-src 'none'; frame-ancestors 'none'`).
- **SQL Injection Prevention:** 100% SQLAlchemy bound parameters; zero raw string-interpolated SQL.
- **Secure CSV/XLSX Imports:** Enforce `<= 5 MB`, `<= 2,000 rows`, MIME/magic-byte check, `defusedxml`/safe `openpyxl(read_only=True)` parsing, and strip/quote leading formula characters (`=`, `+`, `-`, `@`, `\t`, `\r`).

## 5. Edge Device Authentication & Network Segmentation

- **VLAN Isolation:** Cameras/NVRs on isolated `CCTV_VLAN` (outbound internet blocked). Edge nodes communicate strictly with Backend `/api/v1/edge/*`.
- **Per-Device Auth:** Each edge node/kiosk has a unique `device_id` + 256-bit secret signing `X-Device-Signature: HMAC-SHA256(secret, timestamp_utc + "." + body)` + `X-Timestamp-UTC`. Backend rejects requests with `|server_utc - header_utc| > 30s` (replay protection).

## 6. Secure SDLC, Secrets & Dependency Hygiene

- **Zero Real PII/Secrets in Git:** `.env` files gitignored; `.env.example` placeholders only.
- **Automated CI Scanners:** `gitleaks` (secrets), `bandit` & `semgrep` (SAST Python/JS), `pip-audit` & `npm audit` (CVEs), Trivy (Docker images).

## 7. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | Complete OWASP ASVS-aligned security architecture |
