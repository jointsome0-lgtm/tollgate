# tollgate — agent instructions

Design-stage project: no code yet; the primary artifact is `SDD.md` (single file while small; splits into `spec/` one-file-per-§ when it grows — atlas/exp2res precedent).

## Learning lane (Track B, pair variant)

This repo exists twice over: as infrastructure and as the owner's Go (+ TS) learning project. Decided 2026-07-11:

- **Core is learning material** — the gateway Go code: proxy, streaming, routing, quota engine, metering. The owner writes it hands-on; agents tutor and spar: explain the concepts behind a milestone before code is written, set concrete assignments, critique the written code, improve it together. No wholesale agent implementation of core and no delegating core to Codex — a ready-made module teaches nothing.
- **Peripheral is unrestricted** — CI, Makefile, scaffolding, demo fixtures, and (by default) the TS dashboard. Agents may write these outright. The dashboard is promoted to learning material only if the owner opts in.
- **Never mix the lanes in one change** (ecosystem rule): agent-written peripheral and owner-written core don't share a PR.

## SDD rules

Same conventions as exp2res/atlas: § numbers are stable and citable; a decision = an SDD edit + a `DECISION-LOG.md` line + the rationale in the commit message; review findings → GitHub issues, never report files.

## Boundaries (summary; normative text in `SDD.md`)

Gateway = dumb transport + metering + quota-aware routing on localhost. Contracts, schema validation, semantic retries, caching, auth, multi-tenancy — out of scope: they live in the consuming apps or nowhere.

## Public data boundary

This repository is public. Never commit real spend ledgers, API keys, `.env`, provider account details, or dashboard screenshots with real data. Invented demo data only.

## Skills

Shared skills ship as the `sdd` plugin from the `selfos-skills` marketplace: `/plugin marketplace add jointsome0-lgtm/selfos-skills`, then `/plugin install sdd@selfos` (`/sdd:grill-sdd` to grill the spec).
