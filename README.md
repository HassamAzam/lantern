# Lantern

**Every skill, every subagent, every tool call in Claude Code — with exactly how long it ran
and how many tokens (and dollars) it burned.** Per session and in aggregate. An open-source
Claude Code telemetry plugin + self-hostable dashboard.

> Everyone can tell you what a Claude Code session *cost*. Nobody tells you, out of the box,
> how much **time** each skill and each subagent cost you — or packages tokens + time + $ across
> both, de-anonymized, as a one-command plugin. Lantern does.

## Status

🚧 **Design complete, implementation pending.** This repo currently holds the design spec and
project skeleton. See [`docs/specs/2026-11-04-lantern-design.md`](docs/specs/2026-11-04-lantern-design.md).
Nothing under `plugin/`, `collector/`, `web/`, or `db/` is built yet.

## Why it exists

Claude Code's own telemetry can tell you tokens per skill — but only as a percentage of your
rate limit, with no history, no dollars, and **no time**, and it redacts your own custom
subagents to `"custom"` unless you know a secret env flag. Every other tool (ccusage, the
statuslines, Langfuse, LangSmith, Phoenix…) stops at session/day totals or makes you stand up
Prometheus + Grafana. **Nobody attributes wall-clock time to an individual skill and an
individual subagent.** Lantern reads the transcripts Claude Code already writes — always
present, never anonymized, timestamped — and gives you the full picture with zero
infrastructure.

Proven feasible: a spike over a real 789-session / 4,260-subagent corpus computed per-subagent
wall-time that matched ground truth **to within 0.1 s**.

## Planned shape

```
lantern/
├── plugin/      one-command Claude Code plugin — installs the hooks, bundles the collector
├── collector/   zero-dep Node — reads ~/.claude/projects, the attribution engine, ships to the board
├── web/         Next.js dashboard — skill/subagent leaderboards, trace waterfall, cost, compare
├── db/          Postgres schema
├── config/      model-prices.json ($/token reference)
└── docs/specs/  the design
```

- **Install:** `/plugin install lantern --marketplace <owner>/lantern` — one ingest token, one `.env`.
- **Run it anywhere:** `docker compose up` locally, or deploy the same artifact to a server with managed Postgres.

## License

MIT — see [`LICENSE`](LICENSE).
