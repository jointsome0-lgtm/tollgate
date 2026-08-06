# tollgate — agent instructions

Refinement-stage project in the Track B learning lane; the primary artifact is `SDD.md` (single file while small; splits into `spec/` one-file-per-§ when it grows — atlas/exp2res precedent).

## Current stage

Tollgate is in **Refinement / Track B learning lane**. The owner writes the Go gateway core hands-on; agents may tutor, set assignments, critique, and improve core code with the owner, but may implement only peripheral work allowed below. Owner-written core and agent-written peripheral work must remain separate changes. Current refinement work is tracked in [#1](https://github.com/jointsome0-lgtm/tollgate/issues/1) and [#2](https://github.com/jointsome0-lgtm/tollgate/issues/2); neither issue's closure changes readiness automatically. The next implementation-ready milestone requires an explicit owner decision recorded in Tollgate canon.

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

Shared skills install from the `selfos-skills` Agent Skills catalog: `npx skills add jointsome0-lgtm/selfos-skills --skill grill-sdd slice sdd-conventions --agent claude-code --global --yes` (`/grill-sdd` to grill the spec; full catalog: `--skill '*'`).

Git worktrees: create them only in `.worktrees/<name>` inside the repo (globally gitignored via `~/.config/git/ignore`), never as sibling directories. Any work that will open a PR branches and builds in such a worktree, never in the primary checkout — the primary checkout stays on a clean `main` so parallel sessions don't fight for its index. Trivial read-only work and single-file doc edits on a clean main need no worktree. Remove the worktree and delete its local branch once its PR merges.

## Style

- Avoid code comments unless explicitly asked to add comments.
- Deliver what was asked, at the scope asked — no extra features,
  refactoring, or abstractions beyond the task.
- In prose (PR text, docs, summaries): lead with the outcome, cut
  anything that doesn't change what the reader does next.
