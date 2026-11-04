# plugin/

The one-command Claude Code plugin (marketplace-listable). On install it captures the ingest
token + board URL via `userConfig` (token → OS keychain), and registers hooks: `Skill|Task`
`Pre/PostToolUse` timing + `SubagentStart/Stop`, a `SessionEnd` detached collector run, and
`SessionStart`/`Pre`/`Post` live-state posts. Bundles the zero-dep collector.

_Not implemented yet — see [`../docs/specs/2026-11-04-lantern-design.md`](../docs/specs/2026-11-04-lantern-design.md) §4._
