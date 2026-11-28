---
name: wrap-up
description: End-of-session wrap-up for yourstory_bot. Updates docs/PROGRESS.md (and DECISIONS.md if needed), commits and pushes so the next session on any device can continue. Use when the user says "wrap up", "end session", "save progress", or "we're done".
---

# Wrap-up

1. Review what changed this session (`git status`, `git diff --stat`, conversation).
2. Add a **new entry at the top** of `docs/PROGRESS.md` (below the header), using this format:
   ```
   ## YYYY-MM-DD — <short title>
   **Done**
   - ...
   **Decisions**
   - ... (also add to docs/DECISIONS.md with a one-line why)
   **Next up**
   - [ ] ...
   **Blockers / open questions**
   - ...
   ```
   Carry unfinished "Next up" items forward from the previous entry.
3. If commands, stack or rules changed, update `CLAUDE.md` (keep it short).
4. Make sure no secrets are staged. Then commit with a clear message and `git push -u origin <current-branch>`.
5. Confirm to the user: the branch, the commit, the push result, and whether a PR to `master` is needed for the next session to see this work.
