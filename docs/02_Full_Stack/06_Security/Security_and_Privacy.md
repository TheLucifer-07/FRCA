# Security and privacy baseline

Security controls span mobile devices, web, API, PostgreSQL, optional Redis, workers, ECAP, internal AI/ML interfaces, CI, build artifacts, campus network and operations. Institutional privacy/legal review is a blocker, not a presumed approval.

## Identity and access

- Explicit staff identity lifecycle, MFA decision, secure recovery, session expiry/revocation, account disablement and periodic access review.
- Role and object-level authorization in Rust on every operation; organization/session scope from trusted server data, never client-supplied scope alone.
- Separation of duties between academic approval, technical administration and integration administration. No technical administrator can approve or alter attendance.
- Audit privileged access, approval, correction, roster import, role change, export and sync reconciliation. Audit records are append-only and protected against ordinary operator deletion.

## Application/data controls

Threat-model credential theft, IDOR/BOLA, injection, XSS/CSRF, mobile storage loss, replay, duplicate approval, schedule tampering, malicious roster imports, export leakage, worker compromise, cache poisoning/staleness, backup exposure, CI artifact poisoning, and insider misuse. Apply least privilege, TLS at trust boundaries, secrets management/rotation, parameterized SQL, validation, size/rate limits, secure headers, dependency/SBOM review, signed/reproducible release artifacts where supported, encrypted backups and restore drills.

Use OWASP ASVS for web/API verification and its current supported version at implementation time; OWASP API Security risks for API-specific review; OWASP MASVS for mobile control selection. Map controls to requirements and tests rather than claiming blanket compliance. [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) · [OWASP API Security](https://api-security.owasp.org/) · [OWASP MAS](https://mas.owasp.org/)

## Privacy boundary

Collect only fields needed for the stated academic purpose, define legal basis, notices, retention/deletion, access/export, breach response and processor terms with institutional counsel. Store no real student data, credentials, CCTV footage or model artifacts in this repository. Camera use is disabled absent specific approval and impact assessment. No face recognition, biometric templates, or individual CV-based attendance decision. ML research must use approved data only and maintain provenance, access controls and independent evaluation in its own team-owned materials.

## Redis-specific controls

Private network, least-privilege ACL, approved server/license/version, TLS when crossing a trust boundary, strict key namespace, no tokens or unnecessary PII, bounded connection/timeouts, protected metrics, secret rotation, eviction and outage testing. Because cache contents are disposable, restore or flush must not require a Redis backup to restore business truth.

## Review gates

Before handling personal data: threat model, privacy review, data inventory/retention, access matrix, incident owner, tested restore, dependency/license review, mobile/web security verification and documented risk acceptance by authorized institutional owner. Applicable laws and commencement timelines must be checked by institutional counsel at the time of deployment; this document is not legal advice or compliance certification.
