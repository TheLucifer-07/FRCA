# User roles and six-person engineering ownership

## Product actors

| Role | Scope and duties | Prohibited actions |
|---|---|---|
| Professor/faculty | Assigned sections, subjects and sessions; review/mark attendance; approve within institutional policy; request/perform authorized corrections | View unrelated sections; erase history; bypass approval or create absence from missing evidence |
| HOD | Department-wide authorized review, timetable/policy oversight, escalations and correction approval per institutional policy | Cross-department access without assignment; edit/delete audit history |
| Principal / designated academic administrator | Institution-scoped policy approval and escalation as formally delegated | Erase audit or perform unrecorded academic changes |
| System administrator | Technical infrastructure, accounts and service health using least privilege | Mark, approve or alter attendance decisions; modify/delete audit history |
| ECAP integration administrator | Authorized mappings, connector health and reconciliation | Fabricate class sessions or silently resolve academic conflicts |
| Student | Not a platform user | No account, login, app or direct API access |

The old `MANAGEMENT` aggregate analytics role is not carried forward as an independent role. If the institution needs a management viewer, the sponsor must define a named authorized staff role, purpose, scope, privacy controls and approved aggregate fields. No student-identifiable access is implied.

## Team of six

| Team member | Primary area | Shared full-stack responsibilities and reviewer pairing |
|---|---|---|
| FS-1 | Architecture, Rust API/domain and API contracts | Cross-review FS-2; security review with FS-3 |
| FS-2 | PostgreSQL/SQLx, academic scheduler, attendance invariants | Cross-review FS-1; operations review with FS-3 |
| FS-3 | Mobile/web foundation, CI/CD, security and quality coordination | Cross-review FS-1 and FS-2; no sole ownership of release/security decisions |
| ML-1 | AI/ML team lead, research governance and scope handoff | Independent ML-team review; integration review with FS-1 |
| ML-2 | ML/CV research and evaluation | Independent dataset/model validation; privacy review with institutional owner |
| ML-3 | Edge/ML operations and reproducibility | ML-team cross-review; deployment interface review with FS-3 |

This is a provisional responsibility map, not a claim about named people's skills. Assign names and balance workload with the actual team. Every critical change gets a reviewer from a different primary owner; credentials, production deploy, security approval, model release, and attendance-policy approval must not be controlled by one person alone.

## AI/ML boundary

The only active AI/ML document in this repository is the [team onboarding README](../03_AI_ML_CV/README.md). The full-stack team defines only the API/privacy boundary and receives an approved aggregate signal if needed. The AI/ML team owns its internal research documents, evaluation evidence, model cards, data lineage and deployment detail. No model can approve attendance, identify a student, or turn missing evidence into absence.
