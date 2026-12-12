# Individual Presence Verification Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-PRES-001` |
| **Version** | 1.0 |
| **Status** | PROPOSED — institutional method and policy approval required |
| **Owner** | Attendance Domain and Security Engineering |
| **Purpose** | Define evidence needed to propose an individual attendance record while preserving human accountability. |
| **Scope** | Authorized non-biometric credential or professor-confirmed verification, evidence quality, review, correction and audit. |
| **Dependencies** | Institution-approved accessible method, policy thresholds, ECAP rules, authorized identity mapping. |
| **Last Updated** | 2026-12-12 |

## 1. Evidence and decision boundary

An anonymous occupancy estimate is aggregate room evidence only. It cannot establish who attended. Individual attendance must be based on an approved individual verification event or explicit professor confirmation against an authorized roster. The system creates a draft/proposed decision and requires the defined staff review and approval before local officialization or ECAP synchronization.

Candidate mechanisms are supervised professor confirmation, institution-issued RFID/NFC credential tap, or a short-lived signed QR presented at a supervised terminal. The college must select the method, define accessibility alternatives and failure handling, and approve notice/retention before implementation. No facial identification, face embedding, voiceprint, passive CCTV person tracking, or unapproved biometric enrollment is permitted.

## 2. Evidence event contract

Each event records an opaque event ID, local student UUID, session ID, method enum, capture time, device/terminal, outcome, verification-rule version, nonce/idempotency key, actor where supervised, and audit reference. Store no raw credential, QR token, video frame, face image, or unnecessary location detail. RFID/QR tokens are short-lived, replay-protected, scoped to session and device, and mapped only through an authorized credential service. Hashing predictable IDs alone is not an adequate anonymization control.

Events must distinguish `VALID`, `DUPLICATE`, `OUT_OF_WINDOW`, `UNKNOWN_CREDENTIAL`, `DEVICE_UNTRUSTED`, `REPLAYED`, `MANUAL_CONFIRMED`, and `REJECTED`. Repeated taps do not increase attendance weight. Missing or invalid evidence yields `PENDING_REVIEW`/manual resolution, never automatic absence.

## 3. Decision workflow

1. Generate an immutable point-in-time roster from verified, effective enrollment for the session.
2. Accept only evidence from a session-scoped trusted source inside the institution-approved time window.
3. Link valid evidence to one roster member through an authorized identifier mapping; unresolved mappings enter a restricted reconciliation queue.
4. Create a draft record with evidence references and rule version. Occupancy count may be shown as a separate aggregate quality signal only.
5. Professor reviews exceptions and approves/rejects according to role scope; separate approval may be required for corrections or policy-specific cases.
6. Commit attendance, history, audit, and ECAP outbox intent in one database transaction. Sync only approved and fully mapped records.
7. Permit corrections with reason, actor, optimistic version, approval and version history. Never rewrite prior approved versions.

## 4. Accessibility and fairness

Provide an equally valid alternative when a student lacks, cannot use, or declines a credential method, when a device fails, or when disability, religious practice, injury, late enrollment, readmission, transfer, or legitimate exception makes the default method unsuitable. The approved alternative is professor-confirmed or otherwise institutionally designated and must not create a punitive delay or duplicate record. Do not infer attendance from a disability or behavior profile.

## 5. Security and retention

Apply least privilege to roster and event access, device mutual authentication, signed requests, anti-replay nonce and timestamp checks, rate limiting, scoped enrollment lookups, append-only audit, key rotation, encryption in transit/at rest, and data minimization. Keep credential secrets separate from attendance records. Define retention with institutional authority; there is no universal retention duration asserted here.

## 6. Failure handling

| Condition | Result |
| :--- | :--- |
| Camera/occupancy model unavailable | No change to individual verification. |
| Reader/terminal outage | Staff manual confirmation and incident record. |
| Unknown mapping | Hold for authorized reconciliation; do not fabricate ECAP ID. |
| Duplicate/replayed credential | Ignore duplicate; audit suspicious replay without exposing token. |
| Student absent from session snapshot | Reject event as out of scope and create review task. |
| Late or policy-exception case | Follow signed institutional policy; human review required. |
| Backend offline | Terminal retains only bounded encrypted signed event with expiry, or uses paper/manual fallback if secure buffering is not approved. |

## 7. Acceptance criteria

- Individual decisions can be traced to an approved evidence method and policy version.
- Aggregate computer vision cannot set or overwrite an individual attendance decision.
- No biometric template, image or persistent tracking identifier is created.
- Accessible fallback and device-failure workflows are documented and exercised before pilot.
- Unknown/unverified roster and ECAP identities remain unresolved and cannot sync.
- Corrections are versioned, approved, auditable and safe under concurrent edits.

## 8. Revision history

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-12 | Established approved individual evidence boundary and review workflow. |
