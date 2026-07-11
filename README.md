# tollgate

Local LLM gateway with a spend dashboard. Shared infrastructure of [selfos](https://github.com/jointsome0-lgtm/selfos), not a subsystem.

One OpenAI-compatible endpoint on localhost in front of every provider the pipelines use. It does three things and refuses to do more:

- **transport** — proxy `/v1/chat/completions` (incl. SSE streaming) to the configured provider;
- **metering** — record per-request token usage and cost into a local ledger;
- **quota-aware routing** — track free daily allowances (OpenAI data-sharing buckets, free provider tiers) and switch providers before a request would spill into paid overage.

A TypeScript web dashboard visualizes the ledger: today's buckets, spend by model and pipeline, monthly rollups.

**Status:** design (SDD draft), no code yet.

**Learning lane:** the Go core is built hands-on by the owner — agents explain the concepts, critique, and improve it together with him; peripheral tooling is unrestricted. See `AGENTS.md`.
