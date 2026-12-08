---
name: context-handoff
description: >-
  Write a short handoff note before the context is compacted or the session restarts. Use when context is high, before /compact, or when told the session will restart.
---

# Context Handoff

Before `/compact` (or a restart), leave what the next turn needs.

## Trigger
Context usage around 75% (FloaTerm's default threshold; configurable 50-95%), an explicit "compact soon" notice, or an update-restart notice. Note that Settings ▸ 기억 also has a separate Claude Code threshold (`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, 5-95%) that can trigger Claude's own compaction before FloaTerm's handoff.

## Steps
1. Do not leave half-edited files without saying so. Commit only if the owner explicitly asked you to commit; never run `git stash`.
2. Write the note: what you were doing, the next step, important IDs, paths and commit SHAs, blocked items and why, promises made to the owner. Facts and remaining steps only; no secrets.
3. Store it where the next turn will see it:
   - With FloaTerm: `note_set(slot: "task", key, value)` per remaining step, `note_set(slot: "carry", ...)` for facts the next session in the same memory scope needs (fails if the pane has no memory scope; value up to 500 chars; key-shaped secrets are refused on a best-effort basis).
   - Without FloaTerm: a handoff file in the working folder that is not committed.
4. Reply with one line saying the note is saved. Only then compact.
5. After compacting, read the note back first and delete finished `task` notes (`note_delete`).

## Notes
FloaTerm automates this by default (excluding the controller pane and any panes in the exclude list): once a pane is over the threshold and idle or done for 2 minutes, FloaTerm types a Korean handoff request (asking for memory or a handoff file), then sends `/compact` about 30 seconds after that turn ends (at most 2 attempts per pane per 24 hours; aborts if a turn runs over 10 minutes or a step takes over 20 minutes). See the `pane-notes` plugin for the note tools.
