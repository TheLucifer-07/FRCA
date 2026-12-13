# Authorized Student Data Ingestion Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-INGEST-001` |
| **Version** | 1.0 |
| **Status** | PROPOSED — authorization and source schema required |
| **Owner** | Registry and Data Engineering |
| **Purpose** | Define a reviewable, repeatable and privacy-preserving import workflow for official roster data. |
| **Scope** | CSV/XLSX roster intake into a staging area, validation, approval, transactional import and audit. |
| **Dependencies** | Written institutional authorization, approved roster schema, identity crosswalk, current enrollment confirmation and retention policy. |
| **Last Updated** | 2026-12-12 |

## 1. Data contract and non-goals

Accepted input must be an institution-approved CSV or XLSX export delivered through an access-controlled local channel. Required logical fields are official roll number, registered name, institution/dept/section, admission cohort, current enrollment effective date, and source record reference. ECAP ID and admission pathway may be absent or unresolved; absence must be represented as unresolved and never synthesized. Field names and workbook sheet names are configured by an authorized import profile, not guessed from arbitrary files.

The internship-submission PDF is not a roster source: its report/certificate flags are unrelated to attendance and are excluded. No student fixture data is maintained in this repository.

## 2. Workflow and transaction boundaries

```mermaid
flowchart TD
    A[Authorized source received] --> B[Record custody metadata]
    B --> C[Validate file type, size, encoding, sheets]
    C -->|unsafe or malformed| X[Reject and audit reason]
    C --> D[Parse to restricted staging area]
    D --> E[Normalize whitespace and Unicode; preserve source values]
    E --> F[Validate required fields, duplicates, references, intervals]
    F --> G[Generate dry-run report with opaque row references]
    G --> H{Authorized approver accepts preview?}
    H -->|No| R[Discard staging copy per retention rule]
    H -->|Yes| I[Transactional idempotent import]
    I --> J[Audit import manifest and counts]
```

1. Authenticate an authorized importer and capture the source, delivery time, checksum, approved purpose, and retention deadline. Do not put the file or checksum in a public repository.
2. Check extension **and** content signature, enforce configurable size/row/column limits, reject macros and external links, and parse in an isolated process. Never execute workbook formulas or macros.
3. Use a configured column map. Normalize Unicode to NFC and trim outer whitespace while preserving the untouched source value in restricted staging for review. Do not transliterate or rewrite names, roll numbers, or case unless the approved identifier rule explicitly permits it.
4. Validate required values, row-level types, duplicates within file and against the institution, date ranges, section/subject references, and admission event relationships. Return an opaque row number and error code, not names, in routine logs.
5. Reconcile ECAP mappings and admission pathway only against authorized authoritative sources. Keep unknown values explicitly unresolved.
6. Produce a dry-run preview with totals, categorized errors, duplicate groups, unresolved mappings, and change deltas. Display PII only to the authorized reviewer in the protected UI.
7. Require a separate authorized approver. The importer cannot approve their own real-data import unless the institution explicitly approves a documented break-glass exception.
8. Apply accepted rows in one transaction (or resumable, idempotent batch with a durable import manifest and per-row state); enforce uniqueness and temporal constraints at the database boundary. On unexpected failure, roll back the transaction and retain a sanitized failure report.
9. Write audit event, source reference, importer, approver, import profile/version, checksum, counts, and outcome. Delete staged raw files at the approved deadline and record deletion outcome.

## 3. Idempotency and error behavior

Idempotency key = `(institution_id, source_system, source_record_key, source_version)` where the source provides stable values. If no stable key exists, compute a keyed digest over normalized identity fields in the restricted environment; do not use a plain hash of predictable roll numbers. Reimporting an identical source produces `NO_CHANGE`; a changed row becomes a proposed update requiring preview and approval. Never silently overwrite manual corrections or verified identity links.

| Condition | Behavior |
| :--- | :--- |
| Invalid file signature, unsupported workbook feature, or size limit exceeded | Reject before parsing; record generic error code. |
| Missing required identity or enrollment field | Row-level validation error; do not import that row. |
| Duplicate official ID / roll in file | Mark all conflicting rows; do not select a winner. |
| Existing identity differs from source | Conflict requiring explicit reviewer resolution; no auto-merge. |
| Unknown ECAP mapping or admission pathway | Preserve unresolved status; import only if policy permits non-synced local identity. |
| One transactional integrity failure | Roll back that transaction and report opaque failing row reference. |
| Retry after timeout | Read import manifest and row keys; return prior outcome or safely continue idempotently. |

## 4. Security and privacy controls

- Least-privilege importer and independent approver roles scoped to institution/department.
- TLS for transfer; encrypted storage at rest using institution-managed keys; temporary staging in a private directory with restrictive permissions.
- Malware and content scanning before parsing; parser resource limits and no macro evaluation.
- No roster files in source control, public issues, screenshots, ordinary logs, model datasets, analytics exports, or test fixtures.
- Record access and export actions in append-only audit history; do not log raw rows or personally identifying error messages.
- Apply approved retention and secure deletion to source workbooks, preview copies, and temporary storage.
- All staging and error artifacts are classified as restricted academic PII.

## 5. Import report and API shape

The import preview returns `import_id`, source profile/version, row counts (`accepted`, `unchanged`, `conflict`, `invalid`, `unresolved`), safe error codes, and a protected reviewer-only change view. The commit endpoint requires `If-Match` on preview version, approver identity, and idempotency key; a stale preview returns `409 IMPORT_PREVIEW_STALE`. Do not return raw names or roll numbers in general-purpose API error bodies.

## 6. Acceptance criteria

- Dry-run is non-mutating and can be repeated with the same result.
- Every row has a deterministic disposition and safe error code.
- Unknown identifiers remain unresolved; no fictional values are generated.
- Re-importing an identical approved file creates no duplicate students, enrollments, or events.
- A failed commit is fully rolled back or safely resumable from a durable manifest.
- Only authorized importers and approvers can inspect raw records, and all actions are auditable.
- Retention and deletion are enforceable and leave no raw personal data in logs or Git.

## 7. Test cases and limits

Proposed non-personal test scenarios include malformed workbook, duplicate roll, duplicate ECAP mapping, Unicode normalization, empty required field, conflicting section interval, unknown ECAP ID, repeated import, stale preview, mid-transaction failure, oversized input, macro/external-link rejection, and permission-scope denial. These are test specifications only; do not retain generated identity datasets, and do not report them as executed.

The actual institution workbook/schema and approved identifier rules are not available in this workspace, so no claim is made that real data has been imported or reconciled.

## 8. Related design and revision history

See [Student Enrollment and Readmission Model](./Student_Enrollment_and_Readmission.md), [Database Design](./Database_Design.md), [Data Protection and Access Protocol](../05_Security/Privacy_and_Data_Governance.md), and [human-readable API specification](./API_Specification.md).

| Version | Date | Summary |
| :--- | :--- | :--- |
| 1.0 | 2026-12-12 | Defined authorized, auditable, idempotent roster ingestion. |
