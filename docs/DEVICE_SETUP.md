# Keeping desktop, mobile and Remote Control in sync

## The three ways you'll work

| Mode | Where it runs | What it sees |
|---|---|---|
| **Desktop** (Claude app / CLI) | Your computer | Your local clone + `~/.claude` user settings + local `.env` |
| **Remote Control** (phone steers desktop) | Your computer | Exactly the same as desktop — it *is* the desktop session |
| **Cloud** (mobile / web, claude.ai/code) | Fresh container per session | Only what's in GitHub + the cloud environment's settings |

**Rule:** if it matters, put it in the repo. Then all three behave the same.

## What lives where

| Thing | Put it in | Shared everywhere? |
|---|---|---|
| Project instructions | `CLAUDE.md` | Yes |
| Permissions / allowed commands | `.claude/settings.json` | Yes |
| Slash-command skills | `.claude/skills/` | Yes |
| Session history and next steps | `docs/PROGRESS.md` | Yes |
| Personal-only tweaks | `.claude/settings.local.json` (gitignored) | No (that machine only) |
| User-wide prefs (`~/.claude/CLAUDE.md`) | Your computer | **No:** cloud doesn't see it. Copy anything important into the repo's CLAUDE.md |
| Secrets (bot token, API keys) | Desktop: `.env` · Cloud: claude.ai environment settings | Set both separately |
| Connectors (Gmail, Drive, etc.) | claude.ai account | Yes, account-wide |

## One-time setup

**Desktop**
1. `git clone` the repo and open the folder in the Claude app (or run `claude` in it).
2. Create `.env` from `.env.example` once it exists.

**Remote Control (phone → desktop)**
1. On the computer: Claude desktop app → Settings → Claude Code → Remote Control, and add the repo folder.
   (Or run `claude remote-control` in the repo folder in a terminal.)
2. Keep the computer awake and the app running; the session then shows up in the Claude app on your phone.

**Cloud (mobile / web)**
1. Start a session on `btsuperfaststory/yourstory_bot`.
2. Add secrets and any needed network hosts in the cloud environment's settings (environment menu → Edit).

## Every session, on any device
1. `git pull` (desktop) / automatic (cloud).
2. `/resume`, then work, then `/wrap-up` (updates the log, commits, pushes).
3. Merge `claude/*` branches into `master` via PR so the next session starts from current code.

## Common mismatch causes
- Work left on a branch that wasn't merged: the next session starts from `master` and "forgets."
- Forgot to push: cloud work is gone when the container ends.
- An instruction exists only in `~/.claude/CLAUDE.md` on desktop: cloud never sees it.
