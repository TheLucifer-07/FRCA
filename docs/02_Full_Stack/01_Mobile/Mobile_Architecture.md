# Faculty mobile architecture

## Purpose and supported users

The first client is for faculty and expressly authorized institutional staff. There is no student login, self-service app, or offline authority to approve attendance. Android is the first platform to evaluate; final Android/iOS support depends on the college's actual devices, OS versions, build/signing hardware, distribution, accessibility needs and support budget.

## Proposed structure

- React Native, JavaScript/JSX; evaluate Expo SDK and native build requirements before choosing Expo-managed/prebuild/native workflow.
- Choose Expo Router if the selected Expo SDK supports the required navigation; otherwise choose React Navigation. Maintain one navigation authority.
- TanStack Query for server state; Zustand only when a demonstrated client-only cross-screen state requires it; React Hook Form and Zod for forms/validation.
- Use Expo SecureStore only for small sensitive tokens/keys. Define token lifetime, rotation, revocation and logout clearing. Do not store student rosters or authoritative attendance decisions locally by default.
- Jest and React Native Testing Library for UI/domain behavior; Maestro is a candidate for device journeys, subject to supported CI hardware and licensing/maintenance review.

## Faculty journeys

1. Sign in; retrieve server-authorized assignments and timetable.
2. Select today's class/session; review schedule/location, evidence completeness and status.
3. Review each evidence state, handle inconclusive/missing data as review-required, and use the institution-approved manual pathway where required.
4. Save a draft/review decision; submit explicit faculty approval; show durable server-confirmed result and audit reference.
5. Request or perform an authorized correction with reason, previous value, new value and policy-required second approval.
6. View scoped summaries and sync state; surface conflicts and connectivity errors without implying official ECAP success.

## UX, offline and security behavior

- Display identity/scope and session date/subject clearly before mutation. Confirm destructive or consequential changes with a concise reasoned review step.
- Accessibility: screen-reader labels, scalable text, sufficient contrast, touch target review, keyboard/focus behavior where applicable, and accessible non-biometric workflows.
- Network loss: allow safe read-only cached shell only if minimized and time-bounded; mark stale content visibly. Queue no approval/correction offline. Retry only idempotent operations and show server-confirmed status.
- Handle expired/revoked sessions by clearing secrets and requiring authentication. Avoid secrets in logs, clipboard, notifications, crash reports and analytics.
- No direct database, ECAP, Redis or camera access from the client. Enforce scope and business rules at API.

## Release gates

Confirm actual devices, minimum OS, account provisioning, app signing, store/private distribution, build hardware, mobile penetration test scope, accessibility review, data minimization, crash-reporting policy and rollback route. Exact Expo/RN/library pins and build pipeline are not yet validated; see [compatibility observations](../../01_Main/04_Architecture_and_Decisions.md).
