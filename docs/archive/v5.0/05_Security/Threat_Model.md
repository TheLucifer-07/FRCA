# STRIDE Threat Model

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `SEC-THREAT-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 5 (Cybersecurity Lead) |
| **Intended Audience** | All 5 Engineers, Security Reviewers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Applies STRIDE threat modeling (**S**poofing, **T**ampering, **R**epudiation, **I**nformation Disclosure, **D**enial of Service, **E**levation of Privilege) across all platform assets, explicitly covering insider threats and administrator privilege abuse.

---

## 2. STRIDE Threat Analysis Matrix

| Threat ID | Asset | Threat (STRIDE) | Attack Surface | Preconditions | Impact | L | Sev | Preventive Controls | Detection Controls | Recovery Controls | Residual Risk | Test Cases |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- | :---: | :--- |
| `THR-001` | Staff Accounts | **Spoofing:** Credential stuffing / brute-force | `/api/v1/auth/login` | Weak password / leaked email | Unauthorized attendance approval | M | **HIGH** | Argon2id, min 12-char pw, IP rate limit, 5-fail lockout, TOTP MFA on privileged roles | `AUTH_LOCKOUT` alert + failed login metrics | Revoke `auth_sessions`, force pw reset | Low | `TC-SEC-001` |
| `THR-002` | Session Roster / Attendance | **Elevation of Privilege / BOLA:** Prof A edits Prof B's class | `/api/v1/sessions/{id}/*` | Authenticated Prof A guesses/enumerates `session_id` | Unauthorized attendance manipulation | M | **HIGH** | Backend `enforce_session_faculty_scope` checks DB assignment; UUIDv4 IDs | `SEC_AUTHZ_DENIED` audit event + alert | Revert via version history if ever bypassed | Low | `TC-SEC-002` |
| `THR-003` | Official Attendance & Audit Logs | **Tampering / Insider Abuse:** `SYS_ADMIN` alters student attendance or erases `audit_logs` | Admin API / Direct DB access | Compromised or rogue `SYS_ADMIN` | Fraudulent academic records; unprovable audits | L | **CRIT** | Role separation (`SYS_ADMIN` lacks academic perms); `trg_audit_logs_immutable` blocks UPDATE/DELETE; separate `app_rw` DB role without DDL ownership | Alert on DB trigger exception or off-hours DDL; external off-box log ship | Restore from verified backup; compare `attendance_record_versions` | Low-Med | `TC-SEC-004`, `TC-SEC-005` |
| `THR-004` | Edge Verification / Occupancy | **Spoofing / Replay:** Rogue laptop on LAN posts fake presence events | `/api/v1/edge/*` | Attacker obtains LAN access or replays captured packet | Fake student attendance proposals | M | **HIGH** | Isolated CCTV VLAN ACL + per-device HMAC-SHA256 + `<=30s` timestamp replay window + `idempotency_key` | `EDGE_SIG_INVALID` / `REPLAY_REJECTED` alerts | Rotate device key, reject draft before prof approval | Low | `TC-SEC-006` |
| `THR-005` | Student Roster PII | **Information Disclosure:** `MANAGEMENT` or XSS leaks student PII | `/api/v1/analytics/*`, `/students` | XSS payload or missing scope check | Exposure of 70–11,000 student PII (`DPDP` breach) | L | **CRIT** | `MANAGEMENT` endpoints return aggregates only; React JSX escaping + strict CSP + HttpOnly cookies | CSP violation reports; anomalous bulk export alert | Execute `Incident_Response_Plan.md` (72h DPBI SLA) | Low | `TC-SEC-007` |
| `THR-006` | Classroom Video Feeds | **Info Disclosure / Privacy Violation:** Raw classroom footage exfiltrated or stored | Edge node disk / network | Compromised edge mini-PC | Mass student privacy breach (`DPDP`) | L | **CRIT** | RAM-only <=10s decode (0 disk writes); outbound internet blocked on CCTV VLAN; LUKS disk encryption | Edge file-integrity monitor / outbound firewall drop logs | Isolate compromised edge node, rotate NVR creds | Low | `TC-CV-005` |
| `THR-007` | CSV/XLSX Import | **Tampering / Code Exec:** Malicious formula (`=CMD\|...`) or XXE payload | `/api/v1/students/import` | Malicious roster file uploaded by staff | Staff Excel compromise on export; server XML exploit | M | **MED** | Strip/escape leading `=,+,-,@`; safe read-only parser; 5 MB limit | Reject malformed MIME/XML (`400`) & log | Discard upload cleanly | Low | `TC-STU-005` |
| `THR-008` | Attendance Decisions | **Repudiation:** Staff denies approving or altering attendance | Review / Correction APIs | Shared account or missing audit context | Unresolvable student grade dispute | M | **HIGH** | Individual non-shared staff logins, MFA, immutable `attendance_record_versions` + `audit_logs` w/ IP & timestamp | Cross-check `audit_logs` vs `correction_approvals` | Present signed version trail to Principal | Low | `TC-SEC-005` |
| `THR-009` | API / Scheduler | **Denial of Service:** Flood at `08:45` period start or login flood | Nginx / FastAPI | Malicious client or misconfigured edge loop | Delayed triggers / unavailable review UI | M | **MED** | Nginx `limit_req` per IP, edge jitter, bounded Uvicorn/DB pools, manual fallback | Prometheus latency/5xx spike alert | Drop rogue IP at firewall; staff use manual/ECAP direct | Low | `TC-PERF-001` |
| `THR-010` | ECAP Integration | **Tampering / Spoofing:** Man-in-the-middle or leaked ECAP creds | Outbox -> ECAP | Plaintext HTTP or hardcoded secret in Git | Corrupted official ECAP records | L | **CRIT** | TLS + vaulted env secrets + `gitleaks` CI gate + reconciliation conflict checks | Outbox failure & `CONFLICT_DETECTED` alerts | Revoke ECAP token, reconcile via `reconciliation_records` | Low | `TC-INT-007` |

## 3. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | Complete 10-threat STRIDE matrix including insider/admin abuse and privacy threats |
