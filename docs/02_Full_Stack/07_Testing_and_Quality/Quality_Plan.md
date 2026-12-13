# Quality and validation plan

This is a proposed plan; no application test suite or runtime test was run for this documentation baseline.

## Test layers

- **Rust:** unit tests for domain transitions/policies; PostgreSQL integration tests for constraints, transaction/outbox, authorization and migrations; API/contract tests from OpenAPI; worker retry, lease recovery and idempotency tests.
- **Mobile:** Jest + React Native Testing Library for status/error/accessibility behavior; device E2E candidate Maestro for sign-in, timetable, review/approval, correction and offline interruption.
- **Web:** Vitest component/unit tests; Playwright role-scoped workflows, keyboard/accessibility, session expiry, stale/offline and conflict paths.
- **System:** approved environment tests for backup/restore, security controls, load under representative campus workload, incident response and ECAP reconciliation only when authorized.

## Required high-risk acceptance scenarios

1. Missing camera/ML/manual evidence stays review-required and never creates official absence.
2. Unassigned professor cannot view or mutate another section by changing IDs; API returns scoped denial without leaking data.
3. Approval and audit plus eligible outbox entry commit atomically; rollback leaves none of them partially applied.
4. Duplicate approval/retry creates one result; concurrent correction/version conflict is explicit and auditable.
5. Timetable date mismatch, holiday, break, delayed start, room substitution and merged period follow the approved source policy.
6. ECAP timeout/replay/conflict does not show success or discard the reconciliation case.
7. Redis outage, flush, corrupt payload, stale race, eviction and stampede preserve PostgreSQL correctness and database capacity.
8. Revoked/expired mobile session clears secret material; stale UI cannot submit without current server authorization.
9. Technical admin cannot approve attendance; no student account or route exists.
10. Backup restore recovers authoritative state and durable work without relying on Redis.

## Performance and accessibility

Define representative request volumes after actual roster, timetable and device facts are confirmed. Compare PostgreSQL-only and optional cache for identical correctness and workload. Agree latency/error objectives with campus IT before load testing; do not reuse v5 scale or SLO numbers as measured facts. Include screen-reader, keyboard, text scaling and non-biometric alternatives in acceptance.

## Evidence reporting

Each run records exact commit, environment, test command/suite, data source and whether data is synthetic or approved, result, failures, reviewer and limitations. Mark a test as planned until run. Do not report a passing design walkthrough as a passing implementation test.
