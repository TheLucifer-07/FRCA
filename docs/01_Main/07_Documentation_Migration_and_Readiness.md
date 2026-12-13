# Documentation migration and agent-readiness assessment

**Baseline date:** 13 December 2026 (Asia/Kolkata). **Scope:** documentation-only refactor. No application implementation, dependency installation, synthetic data, deployment, or institutional approval was created.

## Migration summary

The former active v5 tree is preserved at `docs/archive/v5.0/` with an archive notice. Current sources are consolidated into `docs/01_Main/`, the ten full-stack domains under `docs/02_Full_Stack/`, the single AI/ML onboarding document at `docs/03_AI_ML_CV/README.md`, root state/agent/plan files, and the index. The original source archive and provenance index remain in `docs/references/`.

| v5 material | v6.1 destination/disposition |
|---|---|
| Charter, scope, project idea and stakeholder needs | `01_Main/01` and `02`; full text retained in archive and source references |
| Functional, nonfunctional, academic and role requirements | `01_Main/02`, `03`, `05`, `06`; original IDs/tables retained in archive pending review |
| HLD, LLD, backend/frontend, data, API, scheduling, attendance, ECAP, failure specifications | Corresponding `02_Full_Stack` documents; old designs archived and explicitly non-normative |
| Research and compatibility reports | Current dated upstream observations in `01_Main/04`; original research retained in archive |
| CV/ML research and MLOps documents | Archive only. Active area now contains onboarding/handoff README only; ML team supplies its own internal docs later |
| Security, testing, operations, readiness and planning | Current baseline docs in `02_Full_Stack/06..10` and `PLANS.md`; v5 source material retained |
| Python/FastAPI, SQLAlchemy, five-person team, web-first or management role choices | Superseded by explicit v6.1 direction; old ADRs and matrices remain in archive for provenance |

## Agent-readiness walkthroughs

These are documentation-only tabletop walkthroughs against the new canonical docs, not code tasks or execution evidence.

| Scenario | Expected agent entry points | Readiness finding |
|---|---|---|
| Rust backend foundation | `AGENTS.md` → `PROJECT_STATE.md` → `PLANS.md` FS02/FS03 → `02_Rust_Backend` → data/API/security docs | **Ready to plan; blocked to implement** by FS00 policy, auth, roster and deployment decisions. Boundaries and owner/reviewer are identifiable. |
| Faculty timetable mobile screen | `AGENTS.md` → `PROJECT_STATE.md` → FS01/FS05 → Academic Domain → Mobile Architecture → API contract | **Ready to design; blocked to implement** until timetable, devices/platform support and session/role rules are confirmed. Source slots and 15-minute trigger are findable. |
| Attendance approval | Scope requirements BR-001/005/008 → role matrix → Rust backend/API → database authority → security/test acceptance | **Ready to specify; blocked to implement or sync** until institutional approval/correction policy and ECAP authorization are documented. Non-detection cannot cause absence. |
| Agent interrupted and resumed | `PROJECT_STATE.md` then `PLANS.md` task/status/evidence, index and canonical domain | **Ready to resume** without relying on chat history; statuses and explicit blockers are available. A work item must add exact file list and acceptance evidence before implementation. |
| Redis unavailable during a faculty request | Data/cache spec → API/backend fallback → operations alerts → cache failure acceptance | **Ready to design/test**: fail-open to PostgreSQL for cache reads/writes, bounded timeout, no cache-only state. Adoption still blocked pending comparative benchmark and IT/legal approval. |

## Limits and next work

The agent-readiness assessment verifies findability, boundary clarity and planning information only. It does not validate implementation, build compatibility, full requirement completeness, Mermaid rendering, or runtime behavior. Before coding, complete FS00-01..03; reconcile the archived RTM and data dictionary; write implementation ADRs; confirm device/build constraints; select specific versions via clean build/CI; and perform the checks listed in the validation report. The active architecture deliberately leaves version pins and deployment provider open.
