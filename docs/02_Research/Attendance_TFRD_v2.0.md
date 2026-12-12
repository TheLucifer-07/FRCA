# Technical Feasibility and Research Document (TFRD) v2.0

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-TFRD-001` |
| **Version** | 2.0 |
| **Status** | RESEARCHED |
| **Document Owner** | Member 1 (Architect) & Member 2 (CV Lead) |
| **Intended Audience** | Engineering Team, Faculty Mentor, HOD, Principal, Management |
| **Last Updated** | 2026-12-12 |

---

## 1. Executive Summary & Synthesis

This Technical Feasibility and Research Document synthesizes all evidence gathered across 32 repositories screened, with source-inspection depth limited as stated in the research method, NIST FRVT/FRTE literature, India DPDP Act 2023 / DPDP Rules 2025 timelines, Webpros ECAP public analysis, and capacity modeling for the **70-student AI & DS pilot** scaling to **11,000 students**.

### Preliminary Research Conclusions (not deployment approvals)
1. **Software Platform (React+JS+JSX+Vite + FastAPI + PostgreSQL):** **PROPOSED, pending compatibility and deployment review.** Core product boundaries are feasible at the design level; supporting libraries, license obligations, hosting cost, throughput, and campus-scale capacity require verification and measurement.
2. **Passive CCTV Facial Identification (Original Proposal):** **Not proposed as an attendance authority.** NIST evidence and documented angle, lighting, occlusion, and accessibility limitations support excluding passive face identification from the MVP; legal status and obligations require counsel review.
3. **Recommended Hybrid MVP:** **PROPOSED, unvalidated.** Anonymous occupancy research may be considered only after site and privacy approval. A separately approved individual method and professor review remain required; no model, verification technology, or review-time performance has been selected or measured.
4. **ECAP Integration:** **UNRESOLVED (PENDING INSTITUTION/VENDOR CONFIRMATION).** Public material reviewed does not establish the interface installed by the institution. The proposed design isolates integration, records durable intent, and requires reconciliation; batch exchange is an option only if authorized.

---

## 2. Summary of Research Artifacts

| Domain | Authoritative Research Document | Key Decision / Takeaway |
| :--- | :--- | :--- |
| Methodology | [Research_Methodology.md](./Research_Methodology.md) | Live web search executed `2026-12-12`; physical CCTV & vendor ECAP remain unmeasured (`DEP-001..006`) |
| GitHub Repos | [GitHub_Repository_Research.md](./GitHub_Repository_Research.md) | 32 repositories screened; `frappe/education` studied conceptually only (GPLv3) |
| Tech Stack | [Technology_Comparison_Matrix.md](./Technology_Comparison_Matrix.md) | Dated version observations are recorded; no supporting dependency set has been installed or selected |
| Licensing | [Open_Source_License_Assessment.md](./Open_Source_License_Assessment.md) | Ultralytics AGPL-3.0 rejected; FFmpeg restricted to LGPL builds; Grafana internal-ops isolated |
| Computer Vision | [Computer_Vision_Feasibility.md](./Computer_Vision_Feasibility.md) | Anonymous headcount only (`EXP-001`..`011` defined); zero raw frames leave classroom VLAN |
| CCTV Infra | [CCTV_Infrastructure_Assessment.md](./CCTV_Infrastructure_Assessment.md) | Site survey protocol for Lecture Room, AB-05, AB-04 |
| Student Verification | [Student_Verification_Research.md](./Student_Verification_Research.md) | RFID/QR Kiosk + Professor confirmation recommended over biometric CCTV |
| ECAP Integration | [ECAP_Integration_Research.md](./ECAP_Integration_Research.md) | Abstract adapter + outbox + reconciliation; zero browser scraping |
| Scalability & Cost | [Cost_and_Scalability_Analysis.md](./Cost_and_Scalability_Analysis.md) | Capacity, storage, cost, and edge-compute claims require an authorized workload and target-hardware benchmark |
| References | [Research_References.md](./Research_References.md) | 37 references (`REF-001`..`REF-037`) with source depth and limitations documented |

## 3. Go / No-Go Gates Before Pilot Deployment
1. **Documentation and feasibility (Stage 0):** Continue research and design review. Application implementation, generated student datasets, real roster access, and camera processing are outside this phase.
2. **Shadow-Mode Pilot (Stage 1):** **BLOCKED UNTIL** `DEP-001` (CCTV survey), `DEP-004` (verification method), `DEP-005` (DPDP notice & Principal approval), and `DEP-010` (AY 2025-2026 vs 07.12.2026 timetable confirmation) are signed off.

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 & Member 2 | Master technical feasibility synthesis |
