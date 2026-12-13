# API and integration contracts

## Shared client contract

React Native and React web use the same versioned HTTPS API. Maintain a stable prefix such as `/api/v1`; document request/response schemas, authorization scopes, validation, state transitions, idempotency, pagination, timestamps/time zone, error envelope and deprecation policy in one canonical API specification. Utoipa may generate OpenAPI from Rust after implementation; generated files are not created in this documentation baseline.

Every handler checks authentication, role, organization/object scope and current state on the server. Return consistent `401` for unauthenticated, `403` for disallowed scope, `404` where existence disclosure is inappropriate, `409` for state/version conflict, `422` for invalid domain input, and retryable service errors only when a safe retry exists. Include a request/correlation ID. Avoid PII in errors.

## Contract groups

- Session/authentication and token lifecycle.
- Authorized assignments, timetable, calendar and scoped session context.
- Attendance evidence/review, explicit approval, correction request/approval, version history and audit references.
- Scoped reports and exports with approved field minimization.
- Health/readiness for operators only, with no sensitive details.
- ECAP mapping/status/reconciliation operations restricted to designated integration administrators and institution-approved interfaces.

Historical v5 API design recorded 38 routes / 41 operation rows in Markdown. It is archived and must be reviewed against these groups and role boundaries before reuse; it is not a working OpenAPI contract.

## ECAP boundary

ECAP remains official. Do not connect without written institution and system-owner authorization, approved credentials, interface contract, permitted environment, test account, rate limits, reconciliation owner and rollback/disable mechanism. After explicit faculty approval, PostgreSQL transaction records decision, audit and durable outbox intent atomically. A worker delivers idempotently, stores response/reconciliation facts in PostgreSQL, retries bounded transient failures and surfaces permanent conflicts to an authorized human. Never claim success on timeout; never overwrite an ECAP conflict silently.

## AI/ML boundary

The optional separate subsystem may return only approved, anonymous aggregate room-level signals over a documented, versioned internal contract. No identifiers, face embeddings, named detections, or individual present/absent classifications enter the attendance API. Missing or low-quality aggregate evidence is an explicit unavailable/uncertain state. The signal cannot approve or sync attendance. Detailed ML interface and controls are owned in the separate team’s internal documentation after privacy authorization.
