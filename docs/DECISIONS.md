# Decision record

One line per decision: date — decision — why. Do not re-litigate without a new reason.

- 2026-11-28 — The repo is the single source of truth for Claude Code context (CLAUDE.md, settings, skills, logs). — Cloud sessions start fresh, so anything outside the repo doesn't carry over between devices.
- 2026-11-28 — Secrets are never committed; cloud sessions use environment settings, and desktop uses a local `.env`. — Security; the repo may be shared.
