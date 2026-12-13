# ADR-012: Application-Managed Auth (Argon2id + HttpOnly JWT + Scope RBAC) with OIDC Readiness

- **ADR Identifier:** `ADR-012`
- **Title:** Implement Local Staff Auth Behind `IdentityProvider` Adapter, Deferring Keycloak to Stage 3+
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
The 70-student pilot has ~10–25 staff users and no existing institutional OIDC/SAML server confirmed yet. Deploying Keycloak immediately adds ~512MB–1GB JVM overhead and realm administration complexity.

## Requirements
`FR-001`, `SEC-001`, `SEC-002`, `NFR-015`, `NFR-016`.

## Alternatives Considered
1. **FastAPI local auth (Argon2id + HttpOnly JWT + DB refresh + optional TOTP) behind `IdentityProvider` adapter**
2. Deploy Keycloak `v26.8.2` container in MVP
3. Stateless JWT without DB refresh revocation

## Evaluation Criteria
Immediate session revocation, MFA support, low MVP RAM footprint, seamless migration to college SSO later.

## Decision
Use local Argon2id + short-lived JWT (`HttpOnly; Secure; SameSite=Lax`) + revocable `auth_sessions` + TOTP MFA in FastAPI behind an abstract `IdentityProvider` interface, keeping Keycloak/OIDC ready for Stage 3+ campus SSO.

## Justification
Delivers OWASP ASVS L2 session security and instant revocation (`API-ADM-02`) without heavyweight JVM ops during the 70-student pilot.

## Consequences
- **Positive:** <10 MB auth footprint; zero extra container; instant token revocation.
- **Negative:** Admins manage initial pilot passwords until institutional SSO connects.
- **Security / Ops:** Lockout after 5 bad logins; TOTP enforced for `PRINCIPAL`/`SYS_ADMIN`/`ECAP_ADMIN`.

## Risks & Reconsideration
- **Reconsideration:** Switch `IdentityProvider` to OIDC when college IT deploys campus-wide SSO or user count exceeds 100 staff.

## References
- `REF-024` (`OWASP ASVS v5.0.0`), `REF-025` (`Keycloak v26.8.2`).
