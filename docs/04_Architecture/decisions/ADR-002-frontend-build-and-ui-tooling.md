# ADR-002: Vite, Tailwind CSS v4, shadcn/ui (JS), and TanStack Query for Frontend Tooling

- **ADR Identifier:** `ADR-002`
- **Title:** Select Vite 8, Tailwind CSS v4, shadcn/ui (`tsx: false`), and TanStack Query v5
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
A staff SPA serving 36 screens across 5 workspaces needs fast local builds, accessible data tables/dialogs, and reliable server-state caching without heavy boilerplate or Redux complexity.

## Requirements
`NFR-005` (Fast UI), `NFR-009` (Accessibility), `NFR-010`, `NFR-011` (<30s review workflow).

## Alternatives Considered
1. **Vite + Tailwind + shadcn/ui (JS) + TanStack Query**
2. Create React App (deprecated) / Webpack custom config + Material UI + Redux Toolkit
3. Next.js (App Router)

## Evaluation Criteria
Build speed, bundle size, WCAG keyboard accessibility, JS compatibility (`tsx: false`), absence of unnecessary Node SSR servers.

## Decision
Adopt **Vite `8.4.x`**, **Tailwind CSS `4.3.x`**, **shadcn/ui** (`"tsx": false` generating `.jsx`), **React Router `8.5.x`**, **TanStack Query `5.108.x`**, **React Hook Form + Zod**, and **Recharts `3.11.x`**. Reject Redux/Zustand and Next.js.

## Justification
Static Vite output deploys as plain files served by Nginx with zero Node runtime server needed in production, while TanStack Query eliminates manual fetch/cache bugs.

## Consequences
- **Positive:** Sub-second HMR; WCAG-compliant Radix primitives; tiny static artifact.
- **Negative:** Requires maintaining `jsconfig.json` and verifying Tailwind v4 compatibility with shadcn components.
- **Security Implications:** Vite `server.fs.strict` enabled in dev; production serves static immutable hashed assets via Nginx.
- **Operational Implications:** Zero Node.js container required in production Docker Compose.
- **Cost Implications:** `$0` (all MIT).

## Risks & Reconsideration
- **Risk:** Global UI state complexity grows. *Reconsideration:* Introduce Zustand only if multi-widget cross-route client state outgrows React Context.

## References
- `REF-004` (`Vite`), `REF-005` (`TanStack Query`), `REF-006` (`React Router`), `REF-007` (`shadcn/ui`), `REF-008` (`Tailwind CSS`).
