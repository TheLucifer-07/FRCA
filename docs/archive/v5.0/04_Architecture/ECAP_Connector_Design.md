# ECAP Integration Boundary and Reconciliation Design

| Document Metadata | Details |
|---|---|
| **Document ID** | `ARCH-ECAP-001` |
| **Version** | 3.0 |
| **Status** | PROPOSED; external interface pending (`DEP-006`) |
| **Owner** | Integration and architecture leads |
| **Audience** | Integration, backend, QA, ECAP administrators |
| **Updated** | 2026-12-12 |

## 1. Purpose and integration boundary

This design describes a stable internal boundary around ECAP, durable delivery intent, and safe reconciliation. The institution and vendor must confirm the actual installed product, supported exchange method, data authorization, and operating procedure before any external connection is designed or enabled. Public material reviewed so far does not establish the installed institution's interface. This is not evidence that a private or vendor interface does not exist.

The system must not promise exactly-once delivery across an external system. It records durable intent, uses an idempotency or correlation key where the approved interface supports it, and reconciles uncertain outcomes before repeating a write.

## 2. Adapter operations

| Operation | Inputs | Output | Main failure cases |
|---|---|---|---|
| Check integration health | Approved connection context | Reachability and service status | Unauthorized, unavailable, timeout |
| Read authorized roster snapshot | Department, term, section identifiers confirmed by ECAP | Source roster and provenance | Scope denied, stale data, ambiguous identity |
| Submit approved attendance batch | Idempotency/correlation key and minimum approved attendance fields | Accepted, partial, rejected, locked, or unknown outcome | Validation failure, conflict, rate limit, timeout |
| Submit approved correction | Correlation key, prior reference, corrected decision and approval metadata | Accepted or reconciliation required | Locked record, stale version, timeout |
| Read status for reconciliation | External session reference and correlation key | Matching state, absent state, conflict, or unsupported | Interface cannot query, timeout, ambiguous match |

The adapter must not expose vendor-specific behavior to attendance and review modules. Unsupported operations are explicit capabilities, not silent success. The internal API contract is documented in [API Specification](./API_Specification.md).

## 3. Approved exchange options

The institution may authorize a documented vendor API, controlled batch import/export, or another supported interface. The choice depends on verified ECAP capabilities, security controls, administrator workflow, and institutional policy. A batch workflow must use institution-approved fields, protected transfer, checksum and batch provenance, restricted access, and a confirmation/reconciliation procedure. No sample student payload or mock institutional dataset is included in this repository.

Browser scraping and direct database writes are outside the proposed boundary unless an institution and vendor explicitly document and authorize a supported mechanism and its controls. A development mock can later be designed as an isolated test component, but this documentation baseline does not specify or provide mock server code or fixtures.

## 4. Durable delivery and transaction boundary

When an authorized professor approves attendance or an authorized approver finalizes a correction, the system must persist the finalized decision, its version history, the audit event, and a pending integration intent in one database transaction. If the transaction fails, none of those effects is committed. Delivery occurs after commit.

The worker claims a bounded set of due intents using a concurrency strategy selected after source review and realistic failure/throughput evaluation. It records attempt time, operation, correlation identifier, result category, and a safe external reference. Credentials and unnecessary student data are excluded from logs.

| Result | Required state and action |
|---|---|
| Confirmed acceptance | Mark the item reconciled and retain the source confirmation reference |
| Partial acceptance | Reconcile accepted and rejected rows separately; present actionable row-level errors to authorized staff |
| Explicit conflict or locked period | Stop automatic retries and route to the authorized administrator or approver |
| Definite transient failure | Retry under a bounded policy with backoff, jitter, and visible escalation after the limit |
| Validation or authorization rejection | Do not retry unchanged data; request correction through an authorized workflow |
| Timeout or lost response | Record `UNKNOWN_OUTCOME`; query remote state if supported before any repeat write |
| Remote status matches approved snapshot | Mark confirmed without sending a duplicate write |
| Remote record is absent | Retry only when the interface can establish absence reliably and the operation is safe |
| Remote state differs or cannot be determined | Preserve the conflict, pause automated writes, and escalate for reconciliation |

Retry counts, timing, remote idempotency guarantees, rate limits, and reconciliation lookup semantics are unresolved until the approved interface is documented.

## 5. Security and operations

- Use institution-approved credentials with least privilege, protected storage, rotation, and access logging.
- Limit outbound network routes to the approved endpoint or transfer mechanism.
- Minimize fields in transit and in persisted retry snapshots; define a separate retention schedule with institutional counsel.
- Authenticate the remote endpoint and validate transport security. Protect batch transfers against substitution and replay.
- Make queue depth, age, failure category, unknown outcomes, and reconciliation backlog observable without exposing roster data in general dashboards.
- Provide a manual review and escalation path during ECAP outage; attendance approval remains attributed and auditable.
- Test restore and recovery procedures before live integration. No external change is performed by this design document.

## 6. Dependencies and acceptance

`DEP-006` remains open until ECAP administrators and the vendor confirm the installed version, authorized data fields, interface mechanism, identity mapping, rate limits, locking rules, test environment, security process, and support ownership. Institution privacy/security approval and documented correction authority are also required.

Acceptance requires an approved interface specification, reviewed data flow, threat assessment, idempotency and unknown-outcome behavior agreed with the interface owner, test environment authorization, and an operational reconciliation owner. Until then this design is proposed, not validated.

## Related documents

[ECAP Integration Research](../02_Research/ECAP_Integration_Research.md), [Decision Register](../00_Project/Decision_Register.md), [API Specification](./API_Specification.md), [Database Design](./Database_Design.md), [Failure Handling Design](./Failure_Handling_Design.md), and diagrams [13](./diagrams/13_ecap_integration_sequence.mmd) and [14](./diagrams/14_ecap_reconciliation_workflow.mmd).

## Revision history

| Version | Date | Summary |
|---|---|---|
| 3.0 | 2026-12-12 | Removed implementation code and mock-server assumptions; retained the human-readable boundary and reconciliation requirements. |
