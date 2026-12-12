# Student Verification & Privacy-Preserving Presence Research

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-VER-001` |
| **Version** | 2.0 |
| **Status** | RESEARCHED (Final Mechanism Pending Institutional Approval — `DEP-004`, `DEP-005`) |
| **Document Owner** | Member 2 (CV Lead) & Member 5 (Security Lead) |
| **Intended Audience** | Project Team, Principal, HOD, Legal Counsel |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Distinguishes the original facial recognition proposal from technically researched, accessible, and legally compliant individual verification mechanisms, while preserving an explicit abstraction boundary in the architecture.

## 2. Five-Stage Distinction Framework

1. **Original Product Proposal (`SRC-001` §3):** One-time student facial enrollment + passive CCTV facial matching.
2. **Technically Researched Reality (`REF-023`, `REF-028`):** Passive CCTV facial ID degrades sharply under ceiling angles, backlighting, back-row distance, and masks/glasses; under India's DPDP Act 2023 & Rules 2025, biometric templates carry severe breach/consent obligations (including verifiable parental consent for any student under 18).
3. **Recommended Operational MVP:** Anonymous CCTV occupancy observation (`observed_headcount`) + **independently authorized individual verification evidence** (non-biometric preferred initially) + **explicit professor confirmation**.
4. **Institution-Approved Deployment Decisions:** Must be signed by Principal/Management/Legal before Stage 1 Pilot (`DEP-004`, `DEP-005`).
5. **Features Requiring Further Validation:** Any optional opt-in biometric capability remains **out of MVP scope** until dedicated legal, accessibility, and physical accuracy gates pass.

## 3. Evaluation of Individual Verification Alternatives

Remember: **Students do NOT have a login or student portal in our platform.** Any individual verification mechanism must therefore operate via institutional credentials or classroom hardware/kiosks without creating a student-facing dashboard.

| Alternative | How It Works (No Student Portal) | Privacy / DPDP Burden | Accessibility (Glasses/Masks/Disability) | Proxy Risk & Mitigation | MVP Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Option A: Institutional RFID / NFC College ID Card Tap** | Existing or low-cost USB/PoE NFC/RFID reader at classroom podium/door maps physical card UID -> `ecap_student_id` during active session window. | **Low** (Non-biometric; uses standard ID credential) | **High** (Zero visual/facial barriers; works with masks/glasses/wheelchairs) | Medium (buddy-punching) -> Mitigated by pairing tap count against anonymous CCTV headcount + professor visual review! | **RECOMMENDED CANDIDATE** |
| **Option B: Supervised Professor Verification + Anonymous Room Count** | System loads 70-student roster at `start + 15 min` with anonymous room headcount (`e.g., 66 detected`); professor marks exceptions or clicks confirm. | **Minimal** (Zero student tracking/tokens) | **100% Accessible** | Minimal (professor is physically present) | **MANDATORY FALLBACK & BASELINE** |
| **Option C: Podium / Classroom Kiosk QR-Badge Scan** | Student scans physical college ID barcode/QR at classroom entry terminal (no student account/login needed). | **Low** | **High** | Medium -> Mitigated by anonymous headcount cross-check | **VIABLE ALTERNATIVE** |
| **Option D: Passive CCTV 1-to-N Facial Recognition** | Match all 70 faces in classroom CCTV against centralized biometric embedding store. | **Extreme** (Biometric PII, DPDP Rules 2025, consent, bias) | **Poor** (Masks, glasses, back row, lighting) | Low proxy, high false-non-match | **EXCLUDED FROM MVP** |

## 4. Pluggable Verification Abstraction (`VerificationProvider`)

To avoid blocking engineering while `DEP-004` is finalized, the Attendance Engine consumes a generic `ApprovedPresenceEvidence` contract:
- `evidence_source`: `PROFESSOR_MANUAL | RFID_TAP | ID_QR_KIOSK | APPROVED_BIOMETRIC_FUTURE`
- `confidence_tier`: `AUTHORITATIVE` (professor confirmation) or `PROPOSED` (device/credential event requiring review)
- Every student without `APPROVED` evidence defaults to **`PENDING_REVIEW` — NEVER automatic `ABSENT`**.

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 2 & Member 5 | Evaluated verification options, accessibility, and DPDP compliance |
