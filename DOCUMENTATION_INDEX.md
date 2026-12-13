# Documentation index — v6.1

This index identifies current sources of truth. A document marked **direction** reflects the project owner's requested baseline; it is not evidence that implementation or institutional approval exists.

## Read in this order

1. [README](./README.md), [AGENTS.md](./AGENTS.md), [PROJECT_STATE.md](./PROJECT_STATE.md), [PLANS.md](./PLANS.md)
2. [Project context and boundaries](./docs/01_Main/01_Project_Context.md)
3. [Scope and requirements](./docs/01_Main/02_Scope_and_Requirements.md)
4. [Academic domain and supplied timetable](./docs/01_Main/03_Academic_Domain.md)
5. [Architecture and technology decisions](./docs/01_Main/04_Architecture_and_Decisions.md)
6. [Roles and team ownership](./docs/01_Main/05_Roles_and_Team.md)
7. [Risks, decisions and traceability](./docs/01_Main/06_Risks_Decisions_and_Traceability.md)
8. Read the relevant full-stack domain documents below.

## Current canonical documents

| Area | Canonical source |
|---|---|
| Foundation and engineering conventions | [Foundation](./docs/02_Full_Stack/00_Foundation/README.md) |
| Mobile client | [Mobile architecture and workflow](./docs/02_Full_Stack/01_Mobile/Mobile_Architecture.md) |
| Rust backend | [Backend architecture](./docs/02_Full_Stack/02_Rust_Backend/Backend_Architecture.md) |
| Data and cache | [Data architecture](./docs/02_Full_Stack/03_Data_Engineering/Data_and_Cache_Architecture.md) |
| APIs and external integrations | [Contracts and integrations](./docs/02_Full_Stack/04_API_and_Integrations/Contracts_and_Integrations.md) |
| Web client | [Web architecture](./docs/02_Full_Stack/05_Web/Web_Architecture.md) |
| Security and privacy | [Security baseline](./docs/02_Full_Stack/06_Security/Security_and_Privacy.md) |
| Quality and validation | [Quality plan](./docs/02_Full_Stack/07_Testing_and_Quality/Quality_Plan.md) |
| CI/CD and software supply chain | [DevSecOps design](./docs/02_Full_Stack/08_DevSecOps_and_CI_CD/DevSecOps_Design.md) |
| Infrastructure and operations | [Operations baseline](./docs/02_Full_Stack/09_Infrastructure_and_Operations/Operations_Baseline.md) |
| Phased delivery | [Implementation backlog](./PLANS.md) |
| AI/ML team handoff | [AI/ML onboarding README](./docs/03_AI_ML_CV/README.md) (only active AI/ML document in this baseline) |
| Historical source documents | [v5.0 archive](./docs/archive/v5.0/README.md), [source index](./docs/references/SOURCE_INDEX.md), [preserved source archive](./docs/references/Attendance.zip) |

## Supersession and migration

The v5.0 files remain unchanged under `docs/archive/v5.0/`. They preserve research and historical requirement IDs, but their proposed Python/FastAPI/SQLAlchemy backend, five-person roster, web-first plan, and any conflicting role or CV policy are superseded by v6.1. Do not cite an archived design as current approval. The [migration report](./docs/01_Main/07_Documentation_Migration_and_Readiness.md) maps the consolidation and records the agent-readiness walkthrough.

## Status vocabulary

**Direction** = user-directed target; **documented** = described in this repository; **proposed** = awaits evidence or decision; **implemented**, **tested**, **verified**, **approved**, and **deployed** require direct evidence and must not be inferred from documentation.
