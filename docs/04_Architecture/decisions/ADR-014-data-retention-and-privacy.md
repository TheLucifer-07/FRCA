# ADR-014: Data Minimization, RAM-Only Video & Retention Policy

- **ADR Identifier:** `ADR-014`
- **Title:** Enforce Zero Video Persistence and Configurable Academic Data Retention/Anonymization
- **Status:** PROPOSED (Pending Legal Sign-Off — `DEP-005`)
- **Date:** 2026-12-12

## Context
India's DPDP Act 2023 and DPDP Rules 2025 (Phase 3 effective May 13, 2027) require strict purpose limitation, data minimization, and erasure/retention lifecycles for student records.

## Requirements
`SEC-008`, `SEC-010`, `DATA-006`, `NFR-008`.

## Alternatives Considered
1. **RAM-only <=10s frame lifecycle + configurable post-graduation anonymization**
2. Store 30-day classroom frame snapshots for dispute verification
3. Retain all raw student PII indefinitely

## Evaluation Criteria
DPDP legal risk, storage cost, audit integrity, dispute resolution needs.

## Decision
Prohibit writing/transmitting video frames or student photos in the platform; store only signed JSON occupancy telemetry and authorized attendance versions; support post-graduation PII anonymization while preserving aggregate institutional statistics.

## Justification
Minimizes breach blast radius (no biometric/image cache to leak) while retaining verifiable attendance audit history for accreditation windows.

## Consequences
- **Positive:** Near-zero media storage; dramatically reduced DPDP compliance exposure.
- **Negative:** Cannot visually replay historical classroom video inside our app (security NVR remains separate under college policy).

## Risks & Reconsideration
- **Reconsideration:** Retention period lengths (e.g., 5 years post-graduation) adjusted immediately upon Principal/Legal Counsel directive (`DEP-005`).

## References
- `REF-028` (`DPDP Act 2023 / Rules 2025`), `Privacy_and_Data_Governance.md`.
