# Faculty web architecture

The web client is the second client and shares the mobile app's API, domain statuses and authorization semantics. It is for faculty and authorized staff, not students.

## Proposed stack

React with JavaScript/JSX and Vite; Tailwind CSS; shadcn/ui components; React Router; TanStack Query for server state; React Hook Form and Zod for forms; Recharts for approved analytics; Vitest for unit/component tests; Playwright for browser journeys. No TypeScript/TSX or Next.js without an explicit project scope change.

## Workflow and controls

Use the same flows as mobile: assigned timetable, session review, evidence status, explicit approval, correction with reason, audit history, and authorized reporting. Enforce scope at the API even when a route/menu is hidden. Show stale/offline state and never imply an uncommitted approval or ECAP sync succeeded. Use accessible semantic controls, keyboard navigation, focus management, scalable text and validated contrast.

## Security

Use secure session cookies or another reviewed token transport appropriate to the deployment; define CSRF/XSS protections, CSP, origin policy, session lifetime and logout/revocation. Avoid local storage for long-lived credentials where possible. Validate/render untrusted text safely, redact telemetry, prevent sensitive data in URLs, and limit exports. Actual deployment origin and auth method remain open until campus IT review.

## Delivery

Share API contract and error model, not mobile-specific UI state. Build with locked/reviewed dependencies, static/security checks and Playwright against a controlled test environment. Browser support targets and hosting headers remain to be selected after real faculty device/browser inventory.
