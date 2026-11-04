# db/

Postgres schema. Tables: `operators`, `sessions` (four token buckets + elapsed & active ms +
cost), `subagent_calls`, `skill_calls`, `tool_calls`, `transcript_lines`. `seq`-guarded upserts,
append-only events (idempotent replay). Postgres everywhere — local via `docker compose`,
server via managed PG.

_Not implemented yet — see [`../docs/specs/2026-11-04-lantern-design.md`](../docs/specs/2026-11-04-lantern-design.md) §8._
