# Security & Data Incident Response Plan

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `SEC-IR-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 5 (Cybersecurity Lead) & Principal / College IT |
| **Intended Audience** | SysAdmin, Engineering Team, Principal, Legal Counsel |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Establishes rapid containment, investigation, notification (aligned to DPDP Rules 2025 72-hour reporting readiness), and recovery steps for security, privacy, or data integrity incidents.

## 2. Incident Severity Classification

| Severity | Examples | Initial Response SLA | Escalation Target |
| :--- | :--- | :---: | :--- |
| **SEV-1 (Critical)** | Suspected student PII breach, compromised `PRINCIPAL`/`ADMIN` token, unauthorized DB modification, ECAP credential leak | **<= 15 minutes** | Principal, HOD, SysAdmin, Legal Counsel |
| **SEV-2 (High)** | Repeated cross-scope `403` probes, edge node tampering, `UNKNOWN_OUTCOME` sync pile-up | **<= 60 minutes** | Tech Lead, Security Lead, ECAP Admin |
| **SEV-3 (Medium)** | Single camera offline, expired TLS cert warning, failed backup job | **<= 4 hours** | SysAdmin / Maintenance |

## 3. Six-Phase Response Playbook

1. **Detect & Triage:** Triggered by Prometheus alerts, `SEC_AUTHZ_DENIED` bursts, or staff report. Assign Incident Commander (`IC`).
2. **Contain Immediately:**
   - Compromised staff account -> `POST /api/v1/admin/users/{id}/revoke` + lock account (`account_status = LOCKED`).
   - Compromised edge node -> Disable `edge_nodes.status = MAINTENANCE` + block VLAN IP at firewall.
   - Suspected API/DB breach -> Take forensic PostgreSQL snapshot (`pg_dump` + container logs) before restarting; rotate `JWT_SECRET` & ECAP credentials.
3. **Investigate (Read-Only):** Query `audit_logs` by `request_id`, `actor_staff_id`, and `client_ip` + Nginx access logs to scope affected records/students.
4. **Notify (legal review):** If a personal data breach is suspected or confirmed, notify the Principal and institutional legal counsel immediately. Counsel determines applicable recipients, content and deadlines under the provision effective at the time. Rule 7(2) of the notified DPDP Rules provides for Board intimation without delay and updated information within 72 hours after its commencement; do not apply this as a blanket deadline without legal assessment.
5. **Eradicate & Recover:** Patch root cause, deploy verified container digest, verify `audit_logs` integrity, and reconcile ECAP discrepancies.
6. **Post-Incident Review:** Document blameless root-cause postmortem within 5 business days and add regression tests (`tests/security/`).

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | Six-phase security IR plan with 72h DPDP reporting readiness |
