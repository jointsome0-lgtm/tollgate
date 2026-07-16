# tollgate — System Design Document

**Version:** 0.1
**Status:** Draft / refinement — pre-grill; Track B learning lane; no delegated Go core implementation authorized; single file while small (splits into `spec/` per-§ on growth)
**Project:** tollgate — local LLM gateway with a spend dashboard
**Primary goal:** One OpenAI-compatible endpoint on localhost that meters every direct-API LLM call the selfos pipelines make and routes each request to the cheapest sanctioned provider without breaching free daily quotas.
**Secondary goal:** The owner's Go (+ TypeScript) learning project — core code is written by the owner in pair-learning mode.
**Primary user:** The developer, giving his pipelines a metered, quota-safe LLM path while learning Go on the core.

---

## § Index

Section numbers are stable: issues and the Decision Log cite them as `§N`. Never renumber; new sections take the next free number. Retired numbers are never reused.

- §1 Purpose and Framing
- §2 Goals and Non-Goals
- §3 Position in selfos
- §4 Architecture
- §5 Providers and Quota Model
- §6 Metering Ledger
- §7 Dashboard (TypeScript)
- §8 Milestones — the learning ladder
- §9 Open Questions

## §1 Purpose and Framing

The selfos pipelines (exp2res §13/§15 stages, future atlas roles) will make LLM calls over plain provider APIs — the direct-API path. Money is the constraint; the path is viable because free daily allowances and near-free official providers exist (OpenAI's data-sharing complimentary tokens; DeepSeek/GLM pricing), but those allowances have sharp edges: fixed daily buckets, UTC resets, and a whole-request-billed-at-standard-rates rule when a request spills over. Unmanaged, this is a silent-cost machine.

tollgate makes the path observable and safe: one endpoint, one ledger, quota-aware routing.

Honest framing: as a product this reinvents a slice of LiteLLM proxy. It exists anyway because (a) free-bucket-aware routing with pre-flight overflow checks is not an off-the-shelf feature, and (b) the learning value of building it is a stated goal, not a cost.

## §2 Goals and Non-Goals

Goals (V1):

1. OpenAI-compatible `POST /v1/chat/completions` on localhost — non-streaming and SSE, transparent passthrough of request and response bodies.
2. Per-request metering into a local append-only ledger (§6), priced from a config-owned price table.
3. Daily free-bucket accounting with pre-flight overflow checks and fallback routing (§5).
4. `GET /stats` — read-only aggregates for the dashboard and the statusline.
5. TS dashboard over `/stats` (§7).

Non-goals (hard; cite this list on scope creep):

- LLM contracts, schema validation, semantic retries — consumers own semantics (exp2res §15 owns its contracts).
- Response caching, prompt transformation, provider-protocol reimplementation, OAuth — the gateway forwards bytes.
- Auth and multi-tenancy — localhost, single owner.
- Metering subscription-auth agent traffic (Codex, Claude Code) — separate auth models, out of reach by design; see §3.

## §3 Position in selfos

Shared infrastructure, not a subsystem: it answers no question about the self and holds no domain data. Mutual blindness is preserved in both directions — consumers see a generic OpenAI-compatible endpoint; tollgate knows nothing of subsystem semantics. Ledger attribution uses one generic mechanism: an optional `X-Tollgate-Tag` request header recorded verbatim (e.g. `exp2res/stage-4`).

Runtime split (selfos decision 2026-07-10 stands): pipeline-stage agents running as Codex sessions / `codex exec` under the ChatGPT subscription stay outside tollgate. tollgate serves whatever runs over API keys. Choosing the runtime per stage remains an explicit user decision (atlas §24 rule); tollgate is not a hand-rolled subscription client and never will be.

## §4 Architecture

- Single Go binary, stdlib-first: `net/http`, `net/http/httputil` (ReverseProxy), no framework.
- Config file maps model names and routing policies to providers: `base_url`, key env-var name, price table, optional quota buckets. Format — §9.
- Ledger: JSONL append-only in V0; revisit for SQLite when rollups hurt — §9.
- `web/` — the TS dashboard app (§7), talking only to `/stats`; it never writes.
- Statusline hook (M5+): the existing statusline polls `/stats` for today's buckets and spend.

## §5 Providers and Quota Model

A provider = named upstream with `base_url`, key env var, per-model price table, and zero or more quota buckets. A bucket = {model set, daily token cap, reset at 00:00 UTC, input+output counted together}.

Initial concrete config — OpenAI data-sharing complimentary buckets (verified in org settings 2026-07-11; lists drift, keep synced with the org settings page):

- **Large, 250K tokens/day across:** gpt-5.4, gpt-5.2, gpt-5.1, gpt-5.1-codex, gpt-5, gpt-5-codex, gpt-5-chat-latest, gpt-4.1, gpt-4o, o1, o3.
- **Mini, 2.5M tokens/day across:** gpt-5.4-mini, gpt-5.4-nano, gpt-5.1-codex-mini, gpt-5-mini, gpt-5-nano, gpt-4.1-mini, gpt-4.1-nano, gpt-4o-mini, o1-mini, o3-mini, o4-mini, codex-mini-latest.
- Usage beyond the buckets, and any other model, bills at standard rates. **Whole-request rule:** a request that would push the daily total past the cap is billed at standard rates entirely, not partially — hence the pre-flight check.
- Reasoning tokens count as output. Complimentary usage requires data sharing ON for the project and a positive account balance; the balance is kept small deliberately (bounds overage damage).

Pre-flight check: `estimate_in + max_tokens ≤ remaining − margin`, where `estimate_in` starts as a bytes/4 heuristic (tokenizer — §9) and `max_tokens` must be present on bucket-routed requests (reject vs default-inject vs route-to-fallback — §9). On failure, route by policy to fallbacks: DeepSeek V4 Flash (paid, ~$0.14/$0.28 per 1M as of 2026-07) or GLM-4.7-Flash (free tier), per config.

Bucket counters persist across restarts (ledger replay or snapshot — §9) and reset at 00:00 UTC.

## §6 Metering Ledger

One record per request: timestamp, tag (§3), requested model, routed provider and model, tokens (input, output, reasoning, cached), computed cost, bucket remaining after, latency, HTTP status, `estimated` flag.

Source of truth is the provider `usage` object; for SSE, request `stream_options: {"include_usage": true}` and read the final chunk. If a provider omits usage, meter from the estimate and set `estimated: true` — never silently.

Rollups (day/month, by model/provider/tag) are derived from the ledger, never stored authoritatively.

## §7 Dashboard (TypeScript)

Single-page TS app in `web/`, reading `/stats` only. V1 views: today's buckets as progress toward 250K/2.5M; spend by day, model, tag; monthly rollup. No writes, no config editing, no auth (localhost).

Build mode: peripheral by default (may be agent-built outright); promoted to learning material only if the owner opts to learn TS on it. Stack — §9.

## §8 Milestones — the learning ladder

Each milestone runs the same loop: concept session first (agent explains the Go machinery involved), the agent sets a concrete assignment, the owner implements, critique pass, improve together. One milestone = one PR; the usual bot-review cycle applies.

The learning process itself is selfos material: once atlas's intake matures, these milestone sessions are expected to surface there as knowledge-domain evidence through the normal ephemeris → atlas paths — never through any tollgate↔atlas coupling (§3 blindness stands).

- **M1** — transparent single-provider proxy; usage from JSON responses appended to JSONL. (net/http, ReverseProxy, JSON decoding, error idioms.)
- **M2** — SSE streaming passthrough with usage capture from the final chunk. (bufio, io.TeeReader, flushing, context cancellation.)
- **M3** — config-driven multi-provider routing; provider as an interface. (interfaces, config parsing, env handling.)
- **M4** — quota engine: buckets, UTC reset, persistence, pre-flight + fallback. (mutex/atomic, time handling, durability.)
- **M5** — `/stats` + rollups + statusline hook. (aggregation, small read API.)
- **M6** — TS dashboard over `/stats` (mode per §7).

## §9 Open Questions

1. Config format: TOML (ecosystem precedent: exp2res `.exp2res/config.toml`) vs YAML.
2. Ledger store: JSONL forever vs SQLite (pure-Go `modernc.org/sqlite` vs CGO `mattn`) — decide when rollups hurt.
3. Input-token estimation: bytes/4 heuristic vs tiktoken-go; margin size.
4. `max_tokens` absent on a bucket-routed request: reject, default-inject, or route to fallback?
5. Dashboard stack: vanilla TS + chart lib vs framework.
6. Price-table upkeep: manual config vs fetched; staleness alarm?
7. Counter persistence: replay ledger on boot vs periodic snapshot.
