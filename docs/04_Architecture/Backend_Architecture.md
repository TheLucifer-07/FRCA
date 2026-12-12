# Backend Architecture Specification

| Metadata | Details |
|---|---|
| **Document ID** | `ARCH-BE-001` |
| **Version** | 3.0 |
| **Status** | PROPOSED; supporting technologies require compatibility review |
| **Audience** | Backend, integration, and QA engineers |
| **Updated** | 2026-12-12 |

## 1. Purpose and scope

Describe the proposed backend boundaries, request lifecycle, transaction responsibilities, and operational qualities for the staff-operated attendance platform. This document defines architecture in prose and tables; it does not create a package tree or application source.

The proposed backend is a Python service using FastAPI and Pydantic, with PostgreSQL as the primary transactional store. SQLAlchemy and a migration tool are candidates that remain subject to the compatibility and technology review. A modular monolith is the initial architecture hypothesis; background scheduling and integration work may run independently while sharing explicit domain contracts.

## 2. Domain boundaries

| Boundary | Responsibilities | Rules |
|---|---|---|
| Identity and authorization | Staff identity, session security, role and organizational scopes | Deny by default; authorize every action at the resource and organization scope |
| Registry | Roster import, student identity, admission events, enrollment history | Preserve source values and provenance; unresolved identifiers remain unresolved |
| Academic scheduling | Calendars, timetable versions, overrides, session and roster snapshots | Resolve approved precedence; idempotent generation; no work for breaks or canceled sessions |
| Attendance and corrections | Evidence state, staff review, final approval, correction history | Missing evidence never means absent; approvals are versioned and audited |
| ECAP integration | Approved exchange, retry, reconciliation, and escalation | External interface remains pending; never blindly repeat an unknown write outcome |
| Operations and analytics | Scoped metrics, device/service health, audit views | Exclude unnecessary personal data; identify missing or incomplete data |

Keep transport validation, domain rules, persistence, and external adapters separate. A route should not make an attendance decision or perform an ECAP write directly.

## 3. Request and transaction lifecycle

An authenticated staff request passes through request correlation, input validation, identity and permission checks, organizational-scope checks, a domain service, a bounded persistence transaction, and response serialization. Every state-changing action records actor, time, target, reason where applicable, and outcome. Logs carry a correlation identifier and safe error category; they do not include credentials, raw video, or unnecessary roster values.

The service boundary must define which state changes are atomic. For attendance approval or correction, the finalized decision, version history, audit record, and integration intent belong in one transaction. ECAP network calls occur after commit. Long-running media processing and external calls must not hold a database transaction open.

Concurrency handling must detect stale versions and duplicate requests. The exact SQLAlchemy execution mode, transaction isolation, pool settings, worker claim strategy, and connection-pooler threshold depend on measured workload and supported dependency versions; no capacity values in this proposal are validated.

## 4. Error contract

The API should return a stable error envelope with a machine-readable code, safe message, optional field or conflict details, request identifier, and UTC event time. Validation errors identify affected fields without echoing sensitive values. Authorization failures do not reveal whether an out-of-scope record exists. Internal exceptions are logged with a correlation identifier and never returned as stack traces.

| Error class | Typical handling |
|---|---|
| Invalid input | Field-level response; no state change |
| Unauthenticated or unauthorized | Deny with safe response and audit security-relevant events |
| Missing or inaccessible record | Consistent response that does not leak organizational scope |
| Stale version or duplicate action | Conflict response with refresh/reconciliation guidance |
| Unresolved attendance state | Reject final approval and return reviewable exceptions |
| Temporary dependency failure | Safe retry only where idempotency is established; otherwise preserve unknown outcome |
| Unexpected internal failure | Generic response, correlation ID, protected diagnostic record |

The exact HTTP mapping and field names are defined by the human-readable [API Specification](./API_Specification.md) and remain proposed until reviewed.

## 5. Security and operations

- Use the approved identity provider and secure session pattern; do not assume a final authentication mechanism before the relevant decision is approved.
- Enforce least privilege and tenant/department/section scope in the backend, not only in the user interface.
- Validate and normalize input at the boundary, use parameterized persistence operations, and protect spreadsheet exports from formula interpretation.
- Apply request limits, safe timeouts, CSRF and browser security controls where relevant, and secrets management appropriate to deployment.
- Separate health status from readiness; expose metrics without student identifiers.
- Define graceful shutdown, bounded work queues, backup/restore, and incident escalation in operations documents.

## 6. Acceptance and references

Before implementation, settle supported runtime/library versions, authentication, transaction strategy, API schema, migration ownership, worker execution model, security controls, deployment topology, and operational thresholds. Validate permission boundaries, idempotency, concurrent updates, and recovery using controlled non-personal tests.

Related documents: [Technology Comparison Matrix](../02_Research/Technology_Comparison_Matrix.md), [Technology Compatibility Report](../02_Research/Technology_Compatibility_Report.md), [API Specification](./API_Specification.md), [Database Design](./Database_Design.md), [Security Architecture](../05_Security/Security_Architecture.md), and [Backend Components Diagram](./diagrams/04_backend_components.mmd).

## Revision history

| Version | Date | Summary |
|---|---|---|
| 3.0 | 2026-12-12 | Replaced generated package and response examples with domain boundaries, transaction rules, and open design decisions. |
