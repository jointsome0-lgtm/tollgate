# tollgate

Local LLM gateway with a spend dashboard. Shared infrastructure of [selfos](https://github.com/jointsome0-lgtm/selfos), not a subsystem.

One OpenAI-compatible endpoint on localhost in front of every provider the pipelines use. It does three things and refuses to do more:

- **transport** — proxy `/v1/chat/completions` (incl. SSE streaming) to the configured provider;
- **metering** — record per-request token usage and cost into a local ledger;
- **quota-aware routing** — track free daily allowances (OpenAI data-sharing buckets, free provider tiers) and switch providers before a request would spill into paid overage.

A TypeScript web dashboard visualizes the ledger: today's buckets, spend by model and pipeline, monthly rollups.

**Status:** refinement / Track B learning lane; the SDD is draft and no core implementation exists yet. The owner writes the Go core hands-on; agents may implement permitted peripheral work in separate changes. Moving to the next implementation-ready milestone requires an explicit owner decision.

**Learning lane:** the Go core is built hands-on by the owner — agents explain the concepts, critique, and improve it together with him; peripheral tooling is unrestricted. See `AGENTS.md`.
