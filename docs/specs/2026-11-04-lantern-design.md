# Lantern — design

**Every skill, every subagent, every tool call — with exactly how long it ran and how many
tokens (and dollars) it burned.** Per session and in aggregate. An open-source Claude Code
telemetry plugin + self-hostable dashboard.

Status: **design complete, implementation pending the plan.** This document is the approved
design brief. Nothing in `plugin/`, `collector/`, `web/`, or `db/` is implemented yet.

Lantern generalizes [`oneshot-board`](https://github.com/HassamAzam/oneshot-board) (the
Oneshot-specific telemetry board) into a tool anyone can point at their own Claude Code.

## 1. Brief and intent

Make `oneshot-board` into a **generic, open-source Claude Code telemetry dashboard**, cut
loose from Oneshot / GitLab / tickets, packaged as a **one-command Claude Code plugin**
(marketplace-listable), that anyone can run **locally or on a server** with one ingest token
and one `.env`.

Track, for every session: which **skills** fire, which **subagents** run, every tool call,
and — the headline — **how long each skill and each subagent ran and how many tokens / dollars
each cost.** Compare transcripts. See cost & time at scale.

**Success looks like:** `clone → one env → one token`, or `/plugin install lantern
--marketplace <owner>/lantern`; open the board and immediately see *"`design-agent` subagent:
18.4 s, 45 k tokens, $0.22; `frontend-checklist` skill: 4.2 s, 1.2 k tokens, $0.03"* with no
OpenTelemetry stack to stand up and no environment variables to discover.

## 2. Why this exists (the confirmed gap)

Research across Langfuse, LangSmith, Helicone, OpenLLMetry, Phoenix, Braintrust, `ccusage`,
`claude-code-otel`, the native `/usage` view, and Claude Code's own OpenTelemetry export
established:

- **Tokens/$ per skill is partly solved already** — native OTel tags `skill.name`/`agent.name`
  on its token+cost metrics, `/usage` shows a per-skill breakdown (but only as % of rate-limit,
  no history, no $, no time), and a few nascent tools do partial tokens-per-skill. So Lantern
  does **not** claim to be first at that.
- **Time per skill and per subagent — nobody does it.** That is the clean, unoccupied gap.
- **Two bonus edges:** (1) native telemetry redacts your *own* custom subagents to `"custom"`
  unless you know to set `OTEL_LOG_TOOL_DETAILS=1` — Lantern reads transcripts, which are never
  anonymized; (2) nobody unifies **tokens + time + $ × skill + subagent**, with history, as a
  **zero-config installable plugin** — everyone else makes you run Prometheus + Grafana.

**One-line thesis:** *Everyone can tell you what a Claude Code session cost. Nobody tells you,
out of the box, how much **time** each skill and each subagent cost you — or packages tokens +
time + $ across both, de-anonymized, as a one-command plugin.*

## 3. Feasibility — proven by spike (2026-10-14)

A throwaway probe over the real `~/.claude/projects` corpus (789 sessions + 4,260 subagents,
50 projects) confirmed the engine:

- **Per-subagent wall-time computed from transcript timestamps matched the harness's own
  `duration_ms` ground truth to within 0.1 s** across four subagents. This is the differentiator
  and it is exact.
- Per-subagent/per-skill **tokens** compute cleanly (dedup streamed usage by `message.id`, sum
  the four buckets); **$** from a model-price table.
- The existing `oneshot-board` collector already does ~60–70% of the parsing.

Two measurement nuances the spike surfaced, now baked into this design (§5):

1. **Token totals are dominated by cache-reads** (~89% in one real session). Lead with **cost**
   and **fresh tokens**; show cache-reads as a separate bar. A raw token sum misleads.
2. **Session/skill *elapsed* time ≠ *active* time.** A subagent runs continuously so file-span =
   true time (hence the 0.1 s match); a whole session spans idle/human-wait gaps. Compute
   **active** time for sessions/skills (capped inter-turn deltas) and use the plugin's
   `Pre/PostToolUse` hook timestamps for precise per-skill active timing.

## 4. Architecture — Approach A: plugin + collector + board

Monorepo; reuses the proven `oneshot-board` shape (`collector → POST /api/ingest → Postgres →
Next.js board`) with the Oneshot/GitLab coupling removed.

```
Claude Code session  (~/.claude/projects/**/*.jsonl, timestamped)
   ├─ Skill|Task Pre/PostToolUse hook ─▶ timer  ─▶ ${CLAUDE_PLUGIN_DATA}/timings.ndjson (precise ms)
   ├─ SessionStart + Pre/Post hook     ─▶ live   ─▶ POST /api/live (what's running now)
   └─ SessionEnd hook                  ─▶ ship   ─▶ DETACHED collector run
                                                     reads transcript (tokens, time, skills,
                                                     subagents, tools) + merges timings + prices
                                                     ▼
                                           POST /api/ingest (Bearer INGEST_TOKEN)
                                                     ▼
                                           Postgres ──▶ Next.js board (local docker OR server)
```

Three parts:

1. **The plugin** (`plugin/`, marketplace-listable): captures the ingest token + board URL on
   install via `userConfig` (`sensitive:true` → OS keychain, never in the repo); installs the
   `Skill|Task` `Pre/PostToolUse` timing hooks + `SubagentStart/Stop`; a `SessionEnd` hook that
   fires a **detached** collector run (respecting the ~1.5 s budget); and `SessionStart`/`Pre`/
   `Post` live-state posts. One-command install.
2. **The collector** (`plugin/collector/`, zero-dep Node, also runnable standalone/daemon):
   reads `~/.claude/projects`, runs the attribution engine, POSTs to the board. Backfills all
   history on first run; crashes that skip `SessionEnd` are caught by a backfill scan
   (idempotent).
3. **The board** (`web/` + `db/`): Next.js + Postgres, the v1 views in §7.

**Data source** = transcripts (always present, never anonymized, timestamped). **Hooks** = a
precision + liveness layer. **Native OTel** = a weaker, opt-in, name-redacting fallback Lantern
does not depend on.

## 5. The attribution engine (the core IP)

For every session, compute **per skill** and **per subagent**: elapsed **time** (active +
elapsed), the four **token** buckets (fresh in/out, cache-write, cache-read — stored
separately), and **$**.

- **Subagent time** = `max(ts) − min(ts)` over the subagent's own transcript file (exact).
  **Subagent tokens** = dedup usage by `message.id`, sum buckets (separate files → no
  double-count).
- **Linking a subagent to its `Task`/`Agent` call:** clean join via
  `subagents/agent-*.meta.json` → `toolUseId`; content-match fallback for older flat
  `agent-*.jsonl` layouts, with **warmup-pool agents filtered out**; each link carries a
  confidence flag.
- **Skill time** = `tool_result.ts − tool_use.ts`; refined by the hook's precise `Pre/Post`
  timestamps when present. **Skill tokens** = a documented **windowing convention** (turns
  between the Skill call and the turn consuming its result; label it "windowed").
- **$** from `config/model-prices.json`, pricing each bucket at that model's own rate
  (cache-read is **not** a flat 0.1× on the newest models), nearest-generation fallback flagged
  "estimated".

**Real-world layout note (from the spike):** the desktop app stores a session's subagents at
`~/.claude/projects/<proj>/<session-id>/subagents/agent-*.jsonl` with sibling `*.meta.json`
(the `tasks/*.output` files are symlinks to these). The collector must handle this per-session
`subagents/` dir in addition to the classic flat `agent-*.jsonl` and `subagents/workflows/**`.

## 6. Packaging — local-first, server-optional

**Postgres everywhere** (the 25 analytical board queries are Postgres-dialect-heavy; SQLite
would mean maintaining two dialects forever). Local = `docker compose up` (bundled PG, auto
schema, seeded dev token) *or* point `DATABASE_URL` at Postgres.app / embedded PG for no-Docker.
Server = the same artifact + managed PG. One `.env`, one token, laptop → server unchanged.

**Auth (two layers, from `oneshot-board`):** write-only, append-only **Bearer `INGEST_TOKEN`**
for machines (constant-time compare, optional comma-separated list for per-desk revocation);
reads **open locally, cookie-gated when `SESSION_SECRET` is set**. A **privacy toggle**
(`REDACT_PROMPTS`) stores only metadata (names, tokens, timing, $), and `RETENTION_DAYS` prunes
transcript bodies.

## 7. The dashboard (v1 views)

Dark-mode-first. Fleet overview (sessions, active-now, tokens/$/time today, deltas,
sparklines); **session detail with a trace waterfall** (the `parent_tool_use_id` tree is already
a trace); **per-skill leaderboard** and **per-subagent leaderboard** (name · count · time ·
tokens · $) — *the views nobody else has*; cost tiles & trends; a **live "now running"** panel;
**transcript compare/diff** (two sessions side by side).

## 8. Data model (generalized from oneshot-board)

`operators` (identity) · `sessions` (id, operator, project/cwd, branch, model, status, started/
ended, **elapsed + active ms**, **four token buckets**, cost_usd, seq) · `subagent_calls`
(id, session, parent, subagent_type, description, time, tokens, cost, turns, result, spawn_depth,
link_confidence) · `skill_calls` (id, session, agent?, skill, args, time, windowed tokens, cost,
ok) · `tool_calls` · `transcript_lines` (for compare/diff + retention). Drop everything
Oneshot-specific (`runs`, tickets, MRs, branches, phases, laps). `seq`-guarded upserts +
append-only events (idempotent replay).

## 9. Testing

TDD on the attribution engine with checked-in **redacted fixture transcripts** (per-session
`subagents/` layout, classic flat layout) + golden assertions ("skill X → N ms, M tokens, $Z");
collector unit tests (dedup, cross-file resolver, windowing, warmup filter); ingest idempotency
(replay → no double-count, seq guard); web query smoke tests + a couple of Playwright e2e on the
leaderboards and waterfall; `claude plugin validate --strict` + hook dry-runs against fixture
payloads.

## 10. Scope / non-goals

**v1 in:** the plugin (hooks + detached ship + live), the collector + attribution engine,
ingest API + Postgres + the §7 views, local docker + server deploy, model-price $, privacy
toggle, backfill.

**Deferred (non-goals for v1):** session replay scrubber, native-OTel ingestion bridge, budget
alerts, Slack/CI integrations, team RBAC/SSO, anomaly detection.

## 11. Open items to confirm at spec review

1. **Repo home & publishing:** local `~/Documents/lantern` now; GitHub repo under which account
   (`HassamAzam`?), and **public or private** at creation.
2. **License:** MIT assumed (see `LICENSE`).
3. **Name collision:** confirm `lantern` is free on the plugin marketplace / npm before locking
   the plugin name.
