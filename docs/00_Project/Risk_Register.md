# Project & Engineering Risk Register

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PROJ-RISK-001` |
| **Version** | 2.0 |
| **Status** | RESEARCHED |
| **Document Owner** | Member 5 (DevOps, Security & QA Lead) & Member 1 (Architect) |
| **Intended Audience** | Project Team, Institutional Leadership |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Catalogs technical, legal, operational, and institutional risks identified during discovery and research, paired with preventive mitigations, fallback postures, and traceability links.

## 2. Risk Scoring Scale

- **Likelihood / Impact:** Low (`1`), Medium (`2`), High (`3`), Critical (`4`).
- **Score (`L x I`):** `1–3` Low, `4–6` Medium, `8–9` High, `12–16` Critical.

## 3. Master Risk Register

| Risk ID | Category | Risk Description | L | I | Score | Preventive Mitigation | Contingency / Fallback | Owner | Related Docs |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| `RISK-001` | Integration | The installed ECAP interface may not support the needed authorized exchange, or access may not be granted during the pilot timeline. | 3 | 4 | **12 (Critical)** | Confirm the supported interface, define a human-readable integration boundary, and document an authorized manual/batch fallback only if the institution approves it. | Use only a workflow documented and authorized by ECAP administrators; retain auditability and reconciliation ownership. | Member 1 | [ECAP_Integration_Research.md](../02_Research/ECAP_Integration_Research.md) |
| `RISK-002` | Privacy / Legal | Biometric or classroom monitoring may be unauthorized, incompatible with applicable privacy obligations, or lack a valid institutional purpose and safeguards. | 3 | 4 | **12 (Critical)** | Exclude passive individual facial identification and behavioral profiling; keep any camera use limited to an independently approved aggregate purpose; require counsel and institutional privacy review before collection. | Purely manual / non-biometric credential verification with anonymous room headcount check. | Member 2, Member 5 | [Privacy_and_Data_Governance.md](../05_Security/Privacy_and_Data_Governance.md) |
| `RISK-003` | Computer Vision | **Existing CCTV placement, low resolution, backlighting, or back-row occlusion** causes high false-non-detection rates (NIST FRVT/IEC 62676-4 gap). | 4 | 3 | **12 (Critical)** | Conduct physical site survey (`CCTV_Infrastructure_Assessment.md`) before committing hardware; never convert non-detection into automatic absence (`PENDING_REVIEW` only). | Immediate manual attendance fallback per session in Staff UI. | Member 2 | [Computer_Vision_Feasibility.md](../02_Research/Computer_Vision_Feasibility.md) |
| `RISK-004` | Licensing | **AGPL-3.0 copyleft contamination** from Ultralytics YOLO or Grafana components if redistributed/exposed improperly. | 3 | 3 | **9 (High)** | Mandate Apache-2.0 models (`RT-DETR` / `YOLOX`) on ONNX Runtime; isolate Grafana strictly as an internal ops dashboard tool. | Replace any copyleft inference library before Stage 1 pilot. | Member 2, Member 5 | [Open_Source_License_Assessment.md](../02_Research/Open_Source_License_Assessment.md) |
| `RISK-005` | Domain / Schedule | **Timetable AY discrepancy (`AY 2025–2026` vs `07.12.2026`)** and unconfirmed lab/special-slot rules (`DL LAB`, `AB-04 NLP`, `Weekly`, `Sports`, `Counselling`) cause wrong attendance units. | 4 | 3 | **12 (Critical)** | Parameterize attendance units per subject/slot type (`SINGLE_PERIOD`, `MERGED_BLOCK`, `NON_GRADED`); preserve discrepancy in Decision Register until HOD confirms. | Require explicit HOD timetable confirmation before Stage 1 activation. | Member 3 | [Academic_Business_Rules.md](../03_Requirements/Academic_Business_Rules.md) |
| `RISK-006` | Integration | **ECAP network timeout / lost response** causes unsafe duplicate attendance submission or silent divergence. | 3 | 4 | **12 (Critical)** | Transactional outbox + `UNKNOWN_OUTCOME` state + mandatory reconciliation query before retry; never blind-retry non-idempotent POSTs. | Escalate to ECAP Admin conflict queue for manual verification. | Member 1, Member 3 | [ECAP_Connector_Design.md](../04_Architecture/ECAP_Connector_Design.md) |
| `RISK-007` | Security | **Privilege escalation or admin abuse** modifies historical attendance or deletes audit logs. | 2 | 4 | **8 (High)** | Enforce scope-based RBAC in backend dependencies; separate `SYS_ADMIN` (infra) from academic approval roles; append-only audit log with DB trigger preventing UPDATE/DELETE. | Periodic cryptographic/hash-chain audit verification and principal review. | Member 5 | [Threat_Model.md](../05_Security/Threat_Model.md) |
| `RISK-008` | Reliability | Unmeasured concurrency at a future institutional scale may exceed available database, integration, or edge-processing capacity. | 2 | 3 | **6 (Medium)** | Measure realistic concurrency, compare durable job strategies, bound work queues, and expand only through evidence-based institutional stages. | Shed CV observation jobs gracefully and fall back to manual/credential verification. | Member 3, Member 5 | [Cost_and_Scalability_Analysis.md](../02_Research/Cost_and_Scalability_Analysis.md) |
| `RISK-009` | Continuity | **Student team graduates** leaving unmaintained institutional infrastructure. | 4 | 3 | **12 (Critical)** | Standard Python/FastAPI + React/JS stack, 16 ADRs, Docker Compose packaging, operational runbooks, and formal institutional handover checklist. | Handover to College IT & next B.Tech cohort 60 days prior to graduation. | Member 1, Member 5 | [Maintenance_and_Handover.md](../08_Operations/Maintenance_and_Handover.md) |
| `RISK-010` | Development | **Accidental TypeScript drift** in frontend PRs violating confirmed React+JS+JSX constraint. | 2 | 2 | **4 (Medium)** | ESLint rules, `jsconfig.json` (no `tsconfig.json`), CI check rejecting `.ts`/`.tsx` files in `frontend/`. | Reject PR in GitHub Actions CI. | Member 4, Member 5 | [Coding_Standards.md](../06_Implementation/Coding_Standards.md) |

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 & Member 1 | Comprehensive risk register covering legal, CV, ECAP, security, and scaling |
