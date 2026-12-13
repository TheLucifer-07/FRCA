# Architecture and technology direction

## System shape

Use one modular Rust application for core domain/API and a small number of independent workers where process isolation or scheduling justifies them. Clients share a versioned API. PostgreSQL is the durable authority. Optional Redis is an expendable cache behind a narrow adapter. An optional independently owned AI/ML subsystem is an edge/internal integration with strict aggregate-only outputs. ECAP integration is disabled until authorized.

```mermaid
flowchart LR
  M[React Native faculty app] -->|versioned API| API[Rust / Axum modular monolith]
  W[React faculty web app] -->|same versioned API| API
  API --> PG[(PostgreSQL authoritative store)]
  API -. optional cache-aside .-> R[(Redis disposable cache)]
  PG --> JOB[Independent Rust workers]
  JOB --> PG
  JOB -. authorized connector only .-> E[ECAP]
  ML[Separate AI/ML subsystem] -. approved aggregate contract only .-> API
```

## Directed stack

| Layer | Direction | Guardrail |
|---|---|---|
| Mobile | React Native with JavaScript/JSX; evaluate Expo and native build constraints | Android-first only after real device/distribution review; iOS support gated by hardware, signing and support capacity |
| Navigation | Choose one: Expo Router is preferred for file-based navigation if supported by chosen SDK; otherwise React Navigation, not both as parallel routing authorities | Recheck SDK compatibility at implementation time; no package lock currently exists |
| Mobile state/forms | TanStack Query for server state; Zustand only for demonstrated cross-screen client state; React Hook Form + Zod; Expo SecureStore for sensitive session material | Do not cache authorization decisions offline; minimize local personal data |
| Web | React + JavaScript/JSX + Vite, Tailwind, shadcn/ui, React Router, TanStack Query, React Hook Form, Zod, Recharts | No TypeScript/TSX or Next.js without an explicit scope decision |
| Backend | Stable Rust Edition 2024, Axum, Tokio, Tower/Tower HTTP, SQLx, Serde, Utoipa, Reqwest, Argon2id, tracing; Cargo workspace | Pin compatible versions in implementation after reproducible build/CI review |
| Persistence | PostgreSQL, SQLx migrations | Only authority for durable business state; no generated SQL/migration in this docs baseline |
| Cache | Redis behind a Rust cache adapter using maintained `redis-rs` crate and Tokio feature | Optional, cache-aside, bounded, outage-tolerant; approve server version/license/hosting first |
| Testing | Mobile: Jest + React Native Testing Library; device E2E: Maestro candidate. Web: Vitest + Playwright. Rust: unit/integration/contract tests | Final tool selection follows platform compatibility and CI/device constraints |

## Compatibility observations (checked 2026-12-13)

- Rust Forge lists stable Rust 1.100; Edition 2024 has been stable since Rust 1.85. Use current stable with `edition = "2024"`, then pin the actual toolchain in a future workspace after CI validation. [Rust release table](https://forge.rust-lang.org/) · [Edition announcement](https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/)
- Expo's official SDK table lists SDK 58 aligned to React Native 0.88, React 19.3, and minimum Node 22.13; Expo Router docs recommend `~58.1.0`. This is a dated compatibility observation, not an installed or validated dependency set. [Expo SDK versions](https://docs.expo.dev/versions/) · [Expo Router](https://docs.expo.dev/versions/latest/sdk/router/)
- Expo SecureStore is supported as a key/value facility but has platform size/authentication limitations. Use it only for small secrets/tokens, define refresh/revocation behavior, and test native builds; it is not a database. [SecureStore docs](https://docs.expo.dev/versions/latest/sdk/securestore/)
- PostgreSQL 19 is listed as supported, released 19 Nov 2026, with PostgreSQL 18, 17, 16, and 15 also supported. Choose a supported major only after campus package/backup/hosting compatibility review. [PostgreSQL version policy](https://www.postgresql.org/support/versioning/)
- SQLx's current official crate documentation describes Tokio runtime selection and a PostgreSQL driver; `utoipa-axum` documents direct route/OpenAPI integration. This validates the intended ecosystem shape only, not a built combination or final crate versions. [SQLx runtime and drivers](https://docs.rs/sqlx/latest/sqlx/) · [Utoipa Axum integration](https://docs.rs/utoipa-axum/latest/utoipa_axum/)
- Redis server licensing changes by major: Redis 8+ offers RSALv2, SSPLv1, or AGPLv3; Redis 7.2 and earlier are BSD-3-Clause, while 7.4–7.8 use RSALv2/SSPLv1. Legal/IT must approve the selected distribution. [Redis licensing](https://redis.io/legal/licenses/)
- The maintained Rust `redis` crate documents Tokio async support and a connection manager; connection recovery can still return a failed command. Design fallback and retries accordingly. [redis-rs crate docs](https://docs.rs/redis/latest/redis/) · [connection manager behavior](https://docs.rs/redis/latest/redis/aio/struct.ConnectionManager.html)
- React Native's testing overview documents Jest and React Native Testing Library, while current Jest docs note the `react-test-renderer` dependency is deprecated. Recheck peer dependencies and supported renderer before pinning. Maestro documents Android, iOS, React Native support, but its platform page distinguishes Android emulators/physical devices from iOS simulators; confirm this matches the institution's target. [React Native testing](https://reactnative.dev/docs/testing-overview) · [Jest React Native testing](https://jestjs.io/docs/tutorial-react-native) · [Maestro supported platforms](https://docs.maestro.dev/get-started/supported-platform)

No dependency compatibility build, install, performance benchmark, or license review was run. Exact package versions remain unpinned. Redis remains a design option, not an adopted runtime.

## Decision status and supersession

The user's v6.1 direction supersedes archived `ADR-003` (Python/FastAPI), `ADR-005` (SQLAlchemy/Alembic), prior web-first assumption, and five-member ownership plan. PostgreSQL and modular-monolith ideas remain, but are not implementation approval. ADR-001's React JavaScript web decision remains compatible for the secondary client; mobile is an added first client. Old Celery/Redis queue comparisons do not authorize Redis jobs. The implementation team must write new ADRs for Rust/SQLx, mobile foundation, Redis adoption/no-adoption, API versioning, and deployment after verification.
