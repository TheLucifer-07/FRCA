# Open Institutional Questions & Action Items

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `PLAN-OPEN-001` |
| **Version** | 2.0 |
| **Status** | PENDING VALIDATION |
| **Document Owner** | Member 1 (Tech Lead) |
| **Intended Audience** | HOD (AI & DS), Principal, Management, ECAP Admin, College IT |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Provides an actionable interview & sign-off checklist for college authorities to resolve `DEP-001` through `DEP-011` prior to any real-data or shadow-mode pilot.

## 2. Prioritized Question List for Institutional Stakeholders

| Q-ID | Related Dep | Target Stakeholder | Specific Question Requiring Written Answer |
| :--- | :---: | :--- | :--- |
| `OQ-01` | `DEP-010` | HOD (AI & DS) | The supplied III B.Tech Sem II Sec 1 timetable displays `AY 2025–2026` alongside effective date `07.12.2026`. Should official records tag `AY 2026–2027` or `AY 2025–2026`? |
| `OQ-02` | `DEP-008` | HOD & ECAP Admin | How does ECAP count: (a) 3-period `DL LAB` (Tue P3–P5 in `AB-05`) — 1 block unit or 3 hourly units? (b) Thu `NLP` P3–P5 in `AB-04` (is this a lab/tutorial/merged lecture)? (c) `Weekly`, `Technical Paper Writing`, `Soft Skills`, `Sports`, `Counselling`? |
| `OQ-03` | `DEP-006`, `DEP-007` | ECAP Admin / Webpros | What installed ECAP version is used? Does our college SLA permit an HTTP/staging-DB attendance integration interface or official CSV batch import? Can a non-production ECAP sandbox be provided? |
| `OQ-04` | `DEP-001`, `DEP-002` | College IT / Maintenance | What camera models (IP/analog, resolution, FPS) and NVR/DVR exist in the III B.Tech lecture room, `AB-05`, and `AB-04`? Can a read-only RTSP sub-stream VLAN account be provisioned? |
| `OQ-05` | `DEP-003` | Management / IT | What existing campus server/PC hardware is available to host the pilot Docker Compose stack and 1 classroom edge mini-PC? |
| `OQ-06` | `DEP-004` | Principal & HOD | Which non-biometric individual verification mechanism is approved for MVP (RFID/NFC card tap, ID-QR podium scan, or supervised professor confirmation alongside anonymous room headcount)? |
| `OQ-07` | `DEP-005` | Principal & Legal | Are all students in 2023-batch III B.Tech `>= 18` years old? What retention period (e.g., 5 yrs post-graduation) and privacy notice wording does college legal counsel approve under IT Act 43A / DPDP Rules 2025? |
| `OQ-08` | `DEP-009` | Principal & HOD | Confirm exact policy thresholds: `15 min` trigger offset, late-arrival grace minutes (e.g., `15 min` vs `16 min`), professor self-correction window (e.g., `7 days`), and shortage threshold (`75%`). |
| `OQ-09` | `DEP-011` | Registrar / Department Office / ECAP Admin | Provide and approve a current student roster and identifier crosswalk, with effective current enrollment, admission pathway and readmission events. Which source is authoritative for each field, and how should any conflict with the timetable's stated 2023 batch be resolved? The internship-submission PDF is not an attendance or enrollment source. |

## 3. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 | Actionable stakeholder questionnaire covering all 10 unresolved dependencies |
