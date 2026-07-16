# Decision Log

Dated one-line decisions; rejected alternatives in parentheses. Rationale expands in commit messages.

- 2026-07-11 — Repo created as the learning lane, pair variant: core Go code owner-written with agent tutoring and critique; peripheral (CI, fixtures, TS dashboard by default) unrestricted. (Rejected: strict reviewer-only Track B — owner chose pair-learning; default agent-implementation flow — defeats the purpose.)
- 2026-07-11 — Monorepo: Go gateway core + `web/` TS dashboard, coupled only via `/stats`. (Rejected: separate dashboard repo — overhead with a single consumer.)
- 2026-07-11 — Scope: transport + metering + quota-aware routing, nothing else; contracts/retries/caching/auth are consumers' or nobody's. (Rejected: kitchen-sink gateway.)
- 2026-07-11 — Serves the direct-API path only; the codex-exec subscription runtime (selfos 2026-07-10) stays outside. (Rejected: metering subscription agent traffic — different auth model, unsanctioned.)
- 2026-07-11 — Name: tollgate. (Also considered: tally, sluice; rename is free until `go.mod` exists.)
- 2026-07-16 — Readiness remains Refinement / Track B; the 2026-07-11 pair-learning decision stands, and the next implementation-ready milestone requires an explicit owner decision recorded in Tollgate canon. (Rejected: automatic promotion when a design/tooling issue closes; wholesale agent core implementation — defeats the learning purpose.)
