# Risks, decisions and requirements traceability

## Open decisions and blockers

| ID | Decision | Needed from | Consequence while open |
|---|---|---|---|
| DEP-001/002 | Camera/location inventory and written permissions, if aggregate CV is even considered | Campus IT, privacy owner, HOD | No camera connection or data collection |
| DEP-004/005 | Approved individual verification and authorized roster source | HOD, Registrar, privacy owner | No automatic person-level inference; no live roster import |
| DEP-006 | ECAP interface, owner, authorization, test environment, terms | ECAP owner, institution IT | Connector remains disabled; ECAP stays official |
| DEP-007/008 | Enrollment, readmission, electives, multi-period attendance unit rules | Registrar, HOD | Data modeling and percentage denominator remain provisional |
| DEP-009 | Authorized role/policy/correction approvals | HOD, Principal | No operational RBAC policy inferred from old matrix |
| DEP-010 | AY 2025–2026 versus effective 07 Dec 2026 mismatch | HOD/Registrar | Supplied timetable is not activated |
| DEP-011 | Current section enrollment and admission classifications | Registrar | Approx. 70 remains a planning estimate only |
| V6-PLAT-01 | Actual Android/iOS device support, signing, distribution, build hardware | Faculty, campus IT | Mobile platform/release plan not final |
| V6-OPS-01 | Hosting, network, owner, backup, retention and incident response | Campus IT, privacy owner | No deployment topology or cost claim |
| V6-CACHE-01 | Whether Redis improves measured workload enough to justify operations/license | Backend, IT, legal | PostgreSQL-only remains default |

## Major risks and treatment

- **Wrong academic source data:** block activation until source records are approved; preserve effective dating and audit overrides.
- **Absence harm from weak evidence:** keep non-detection as review-required; faculty approval and correction history are mandatory.
- **Overbroad access/insider misuse:** server-side role and object-scope checks, separation of duties, audit review, least privilege.
- **Mobile device loss/connectivity:** minimize local PII, protect token storage, define revocation and short-lived sessions; do not promise offline approvals.
- **ECAP conflict or duplicate:** no connector until authorized; use PostgreSQL transaction/outbox, idempotent requests, reconciliation and visible conflict queue.
- **Cache stale data/outage:** Redis never authoritative; bounded staleness, versioned keys, invalidation event after commit, PostgreSQL fallback and health metrics.
- **Unapproved camera/ML processing:** default disabled, privacy/security approval before collection, aggregate-only output boundary, no face recognition.
- **Single-person operational control:** independent reviewers for releases, policy, production secrets, restore, and model promotion.
- **Spec treated as implementation:** report state in `PROJECT_STATE.md`; no claim of tests, performance, approval or deployment absent evidence.

## Traceability practice

Maintain stable historic IDs and trace each active requirement to its evidence/source, canonical design, API/data contract, acceptance check, operational control, and `PLANS.md` backlog item. When a requirement is changed or retired, retain the old ID and disposition rationale. The detailed v5 matrix remains under `docs/archive/v5.0/03_Requirements/Requirements_Traceability_Matrix.md`; it requires review against the current scope before use.
