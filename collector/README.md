# collector/

Zero-dependency Node. Reads `~/.claude/projects/**/*.jsonl`, runs the attribution engine
(per-skill / per-subagent time + tokens + $), and POSTs to the board's `/api/ingest`. Runs
on-demand from the plugin's `SessionEnd` hook, backfills history on first run, and can run
standalone as a daemon. ~60–70% reusable from the `oneshot-board` collector.

_Not implemented yet — see [`../docs/specs/2026-11-04-lantern-design.md`](../docs/specs/2026-11-04-lantern-design.md) §5._
