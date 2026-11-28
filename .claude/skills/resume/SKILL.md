---
name: resume
description: Start-of-session catch-up for yourstory_bot. Reads the progress log and decisions, checks git state, and summarizes where we left off. Use at the start of any session, or when the user says "where were we", "catch me up", or "resume".
---

# Resume

1. Run `git status`, `git branch --show-current` and `git log --oneline -5`. If other `claude/*` or feature branches have commits not in `master`, mention them (unmerged work).
2. Read `docs/PROGRESS.md` (latest entry, especially **Next up** and **Blockers**) and `docs/DECISIONS.md`.
3. Reply with:
   - **Last session:** 1–2 lines
   - **Next up:** the top 1–3 items
   - **Blockers:** if any
   - **Suggested first step** for today
4. Keep it under ~10 lines. Don't start work until the user confirms the focus.
