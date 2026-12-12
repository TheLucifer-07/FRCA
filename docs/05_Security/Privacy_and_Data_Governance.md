# Privacy and Data Governance Policy Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `SEC-PRIV-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (Requires Institutional & Legal Counsel Review — `DEP-005`) |
| **Document Owner** | Member 5 (Security) & Institutional Authorities |
| **Intended Audience** | Principal, Management, Legal Reviewers, Engineering Team |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose & Legal Disclaimer

Defines data minimization, purpose limitation, retention, erasure, and consent governance for student and staff data. **Engineering note:** This document translates verified regulatory timelines (`REF-028`) into technical controls; it does **not** constitute formal legal advice. Institutional legal review (`DEP-005`) is mandatory prior to processing any real student records.

---

## 2. Indian Regulatory Context (`REF-028` — Verified `2026-12-12`)

1. **Digital Personal Data Protection Act, 2023 & DPDP Rules, 2025:** the official November 2025 notifications use a phased commencement schedule. Specified institutional/Board provisions began on publication; another set of provisions began after one year (November 2026); and sections 3–17, 27–34, 36–37, section 44(2), and Rules 3–16, 22–23 are scheduled after eighteen months (May 2027). It is inaccurate to describe May 2027 as the single start date for all obligations. The Gazette is authoritative; counsel must map each planned processing activity to the operative provision and rule. ([Act commencement notification](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf), [Rules commencement and text](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf)).
2. **Breach notification:** Rule 7(2) provides for intimation to the Board without delay and updated/detailed information within seventy-two hours; its effective date follows the Rules' phased commencement. Do not treat this as a blanket statutory deadline for every notification recipient or incident without counsel review.
3. **Transitional regime:** the Act's section 44(2) repeal provision is scheduled at eighteen months. Until then, the interaction with Information Technology Act section 43A and the SPDI Rules must be assessed by institutional counsel; this document does not assert a legal exemption or a complete interim framework.
4. **Institutional role and minors:** identify the actual Data Fiduciary, processors, and lawful basis with counsel. The Rules' child-consent provisions are in the later commencement tranche. Determine age and applicable duties through authorized institutional processes before any real-data collection; do not infer age from admission cohort. No CCTV biometrics or behavioral tracking is authorized by this document.

---

## 3. Technical Privacy Principles & Controls

| Principle | Mandatory Platform Implementation |
| :--- | :--- |
| **Data Minimization** | Collect only the approved institutional and ECAP identifiers, roll number, registered name, verified admission cohort, and necessary academic enrollment. Leave unresolved identifiers explicitly NULL. Never store phone numbers, home addresses, Aadhaar, religion, or grades unless specifically authorized. |
| **Zero Passive Biometric Surveillance** | MVP stores **zero facial images, zero video clips, and zero biometric templates**. Edge CV emits only anonymous room headcounts (`observed_person_count`). |
| **Purpose Limitation** | Telemetry and attendance records are used strictly for academic attendance administration and institutional compliance — never for student profiling, punitive surveillance, or model training without separate consent. |
| **Access Restriction & Scoped Exports** | `MANAGEMENT` receives strictly aggregate KPIs (`0` individual student PII). All CSV/PDF exports embed exporter watermark metadata (`staff_id`, `timestamp_utc`) and are logged in `audit_logs`. |
| **Retention & Post-Graduation Deletion** | Configurable retention job (`retention_years = 5` post-graduation/discontinuation, subject to `DEP-005`): anonymizes `students.full_name` -> `'REDACTED_<hash>'`, nullifies linkable identifiers while preserving aggregate departmental percentages and immutable audit integrity per statutory rules. |
| **Student Correction Process** | Students raise disputes through existing college faculty/HOD channels; professors/HODs execute audited corrections (`FR-015`..`FR-018`) which propagate back to ECAP. |

## 4. Pre-Pilot Institutional Privacy Checklist (`DEP-005`)
- [ ] Principal & Legal Counsel approve institutional Privacy Notice displayed/distributed to students & parents.
- [ ] Age verification check confirms whether any pilot/campus cohort includes `<18` students requiring verifiable parental consent.
- [ ] Retention duration (`N` years post-graduation) signed off in institutional policy.
- [ ] Zero real student PII, photos, or NVR credentials exist in GitHub or developer laptops.

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 5 | DPDP Act 2023 / Rules 2025 governance controls and retention rules |
