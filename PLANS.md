# Implementation plan and backlog

This is the active dependency-aware plan. Work is documentation/planning only until the institution authorizes implementation and required blockers are resolved. Each task must meet its stated acceptance criteria and update the canonical specification when evidence changes.

## Delivery phases

| Phase | Goal | Depends on | Exit evidence |
|---|---|---|---|
| FS00 | Confirm product, timetable, roster, policy, roles, privacy owner, ECAP boundary | Sponsor/HOD/Registrar inputs | Signed decision log; discrepancies resolved or explicitly excluded |
| FS01 | Agree UX workflows and mobile device/distribution target | FS00; device inventory | Approved faculty workflow and platform support matrix |
| FS02 | Foundation: repo/workspace conventions, Rust workspace, API versioning, local development and CI design | FS00; FS01 for client conventions | Reviewed architecture decisions and reproducible-toolchain plan |
| FS03 | PostgreSQL schema, SQLx migrations, auth/RBAC, audit and seed-free test strategy | FS00, FS02 | Reviewed data model, migration/rollback design, access-control tests |
| FS04 | Rust domain modules, API contract, timetable and attendance workflows | FS03 | Requirement-linked service/API acceptance evidence |
| FS05 | Faculty mobile app MVP | FS01, FS02, stable API slices from FS04 | Android-first device review, accessibility and E2E acceptance |
| FS06 | Staff web app | FS02, API slices from FS04 | Browser/accessibility acceptance |
| FS07 | Operational readiness: campus deployment, backups, monitoring, incident response | FS02–FS06 | IT runbooks, restore drill, security sign-off |
| FS08 | Optional Redis evaluation and cache rollout | FS04, PostgreSQL-only baseline, FS07 | Comparative benchmark and failure-mode acceptance; otherwise remain PostgreSQL-only |
| FS09 | Optional ECAP connector | Written authorization, interface and test environment | Reconciliation, idempotency, audit, and rollback acceptance |
| FS10 | Pilot readiness and supervised shadow operation | FS00–FS07; FS09 only if approved | Institutional GO decision, documented pilot evidence and stop criteria |
| FS11 | AI/ML onboarding and independent feasibility work | Privacy authorization and AI/ML team ownership | Handoff, data governance, independent validation gates |
| FS12 | Controlled pilot evaluation and operational handover | FS10, institutional approval | Evaluated outcomes, incident/rollback readiness, accountable owner |
| FS13 | Post-pilot decision | FS12 evidence | Continue, revise, or stop decision; no scale-up by default |

## Initial actionable backlog

| ID / phase | Requirement / area | Owner | Scope / exclusion | Verification, output and acceptance | Dependencies / status |
|---|---|---|---|---|---|
| FS00-01 / FS00 | BR/SCH; source facts | Product owner + HOD/Registrar | Confirm source timetable, AY/effective date and section count; exclude live student data in Git | Approved source record and decision log; compare timetable slots and count; resolve date mismatch or keep blocked | Institutional evidence; **blocked** |
| FS00-02 / FS00 | BR-002/005, SEC, ECAP | HOD + ECAP owner | Marking, correction, approval, official authority and integration permission; exclude connector implementation | Signed policy and role matrix; review each invariant and ECAP authorization; keep connector disabled without approval | Policy decision; **blocked** |
| FS00-03 / FS00 | Privacy/security | Institutional privacy owner + IT | Data inventory, purpose, lawful basis, notice, retention, access, incident ownership and camera/ML decision; exclude collection | Approved privacy/security record; review field lifecycle and incident path; no collection before approval | Privacy review; **blocked** |
| FS01-01 / FS01 | Mobile platform | Mobile lead + faculty representatives | Inventory real devices, OS, connectivity, accessibility, distribution/signing and build hardware; exclude unsupported-device promises | Device/support matrix and faculty-reviewed recommendation; verify actual inventory and release constraints | FS00-01; **ready after input** |
| FS02-01 / FS02 | API/toolchain | Backend lead + reviewers | Compatibility spike for Rust 2024, Axum, Tokio, SQLx, Utoipa and Redis client; exclude feature work | Reproducible build/CI record, pins, licenses and support matrix; fail if selected components do not resolve/build together | FS00; **planned** |
| FS02-02 / FS02 | CI/CD | DevOps lead + backend/mobile/web reviewers | Design triggers, permissions, checks, trust, artifacts, environments, failure gates and rollback; exclude workflow files in docs phase | Reviewed pipeline spec; every stage has owner, inputs, artifacts and failure action; walk through untrusted PR and campus network | FS00; **planned** |
| FS03-01 / FS03 | DATA/API/SEC | Backend and data leads | Reconcile v5 conceptual entities with scope, retention, role access, invariants and migration boundary; exclude executable schema | Reviewed model and migration/rollback plan; trace fields to requirements, retention and roles; unresolved policy blocks | FS00-02; **planned** |
| FS03-02 / FS03 | SEC-*, RBAC | Security + backend | Threat model and server-side authorization across clients, API, DB, cache, workers and CI; exclude compliance claims | Peer-reviewed threat/control matrix with negative authorization cases; each privileged action has scope and audit path | FS00-03; **planned** |
| FS04-01 / FS04 | API/BR/SCH | Backend team | Versioned timetable/session, review, approval, correction and audit contract; exclude ECAP write implementation | Contract review and planned consumer/provider tests; every operation maps to requirement, role, error and transition | FS03; **planned** |
| FS05-01 / FS05 | Mobile UX/API | Mobile lead + faculty reviewer | Faculty flows, offline/error behavior, accessibility and session security; exclude student UX/offline approval | Faculty walkthrough and accessibility checklist; verify stale/offline/revoked session and authorization cases | FS01-01, FS04-01; **planned** |
| FS06-01 / FS06 | Web/API | Web lead + faculty reviewer | Staff workflows and shared API/error contract; exclude student pages and duplicate backend rules | Browser workflow and accessibility review; verify same scope and error semantics as mobile | FS04-01; **planned** |
| FS07-01 / FS07 | OPS/SEC | DevOps + institutional IT | Hosting/network topology, least-privilege secrets, backup/restore and runbooks; exclude provider/server sizing before inventory | IT/security review, restore-drill plan and rollback scenario; no public exposure without approval | FS00-03; **planned** |
| FS08-01 / FS08 | CACHE-001..003 | Backend + SRE | Compare PostgreSQL-only and Redis on measured approved workload; exclude Redis adoption absent need | Reproducible benchmark plus outage/race/staleness/flush acceptance; adopt only after legal/IT approval | Need and license/hosting approval; **blocked** |
| FS09-01 / FS09 | INT/ECAP | Integration lead + ECAP owner | Confirm interface/test authorization; exclude reverse engineering or production access | Written authorization, sandbox contract and reconciliation/rollback acceptance; no writes before approval | ECAP authorization; **blocked** |
| FS10-01 / FS10 | Acceptance/OPS/SEC | QA lead + sponsor | Pilot entry/exit/stop rules, human oversight, escalation and evidence handling; exclude go-live decision | Sponsor-reviewed checklist and failure tabletop; all approvals/owners recorded before recommendation | FS00–FS07; **planned** |
| FS11-01 / FS11 | AI/ML boundary | AI/ML team lead + privacy owner | Independent onboarding and internal research; exclude full-stack ML authoring and unapproved data collection | Team confirms aggregate-only interface, provenance, evaluation and rollback duties; evidence privacy gate before experiments | Privacy approval; **blocked** |
| FS12-01 / FS12 | Pilot evidence | QA + faculty + IT | Evaluate approved metrics, feedback and incidents; exclude unapproved retention | Reviewed evaluation record with sources, method, limits and incidents; retain only authorized evidence | FS10; **planned** |
| FS13-01 / FS13 | Sponsor decision | Sponsor/HOD/IT | Decide continue/revise/stop from evidence; exclude automatic scope expansion | Recorded decision cites pilot evidence, risks and next gate; scale only with new approval | FS12; **planned** |

## Work item template

Every implementation ticket must include: unique task ID; requirement IDs; objective; owner and reviewer; context/source; preconditions; exact files/modules in scope; exclusions; ordered steps; API/data/auth contracts; error and failure behavior; security/privacy review; migration/rollback; unit/integration/E2E checks; documentation updates; measurable acceptance criteria; status and evidence. Split tickets so independent work can be reviewed by the six-person team without conflicting ownership.
