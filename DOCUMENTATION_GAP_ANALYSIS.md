# Documentation gap analysis — v6.1

| Gap / risk | Status in this refactor | Next action |
|---|---|---|
| Competing old specifications | Addressed structurally | v5 preserved and marked historical; maintain one canonical source per domain |
| Mobile-first client architecture | Documented; not implemented | Verify actual devices, signing/distribution, OS targets, accessibility and Expo/native workflow |
| Rust-first backend direction | Documented; versions unpinned | Clean toolchain/dependency build spike; create implementation ADRs |
| PostgreSQL-authoritative model | Direction reaffirmed; old 47-entity conceptual design not reconciled | Review model, access scopes, retention, migrations and transactions with current requirements |
| Redis safety | Detailed cache-only policy documented | Benchmark PostgreSQL-only first; only adopt after security/license/ops approval and failure tests |
| Current institutional policies | Blocked | Resolve timetable/effective date, roster, attendance/correction rules, roles and ECAP authority |
| Six-person delivery ownership | Provisional matrix documented | Assign actual names/skills; establish cross-review and capacity |
| AI/ML team separation | Boundary/README documented | Team authors internal materials after privacy authorization |
| CI/CD and campus deployment | Design only | Confirm repository platform, runner/trust model, hosting, secrets, backup and campus network route |
| Agent continuity | State/plan and five walkthroughs added | Require each implementation task to include exact file scope and acceptance evidence |
| Requirement traceability | Historical IDs preserved and key invariants restated | Reconcile full archived RTM against active v6.1 scope before coding |
| Automated documentation checks | Not yet claimed | Run link and Mermaid validation when tooling is available; report exact scope |

See [`PROJECT_STATE.md`](./PROJECT_STATE.md) and [`PLANS.md`](./PLANS.md) for blockers and sequenced work.
