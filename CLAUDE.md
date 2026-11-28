# yourstory_bot — Claude Code instructions

> Loaded automatically at the start of every Claude Code session (desktop, Remote Control, mobile/web cloud).
> Keep this file SHORT (rules + commands). History goes in `docs/PROGRESS.md`.

## Project
**Your Story BOT** turns YourStory (YS) customers into raving fans. Owner: SuperFastStory.
- Status: early scaffold — no code yet.
- Target platform: _TBD (e.g. Telegram)_
- Stack: _TBD (e.g. Python 3.12 + aiogram)_

## Session protocol (every device, every session)
1. **Start:** read `docs/PROGRESS.md` (the "Next up" section) and `docs/DECISIONS.md`, then give a 3-line summary of where we left off. Shortcut: `/resume`.
2. **During:** commit in small, working steps with clear messages.
3. **End:** update `docs/PROGRESS.md` (done / decisions / next up / blockers), commit, and **push**. Shortcut: `/wrap-up`.
   Unpushed work is lost when a cloud session ends.

## Rules
- Never commit secrets (bot tokens, API keys). Use env vars; list names in `.env.example` only.
  - Cloud sessions: secrets live in the claude.ai environment settings.
  - Desktop: secrets live in a local `.env` (gitignored).
- Record any product or architecture decision in `docs/DECISIONS.md` (one line of why).
- Prefer simple, readable code over clever code. Ask before adding a major dependency.
- Default docs format: Markdown.

## Commands
_Fill in once code exists:_
- Install: `TBD`
- Run locally: `TBD`
- Test: `TBD`
- Lint: `TBD`

## Repo map
- `CLAUDE.md` — these instructions
- `docs/PROGRESS.md` — running session log (newest first)
- `docs/DECISIONS.md` — decision record
- `docs/DEVICE_SETUP.md` — how to keep desktop / mobile / Remote Control in sync
- `.claude/settings.json` — shared permissions (same on every device)
- `.claude/skills/` — `/resume` and `/wrap-up`
