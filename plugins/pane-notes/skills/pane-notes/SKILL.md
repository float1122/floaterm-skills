---
name: pane-notes
description: >-
  Keep working notes across compaction and restarts (task per pane, carry per memory scope). Use when you receive a decision, promise or remaining steps you must not forget, or finish a job.
---

# Pane Notes

Working memory across turns and compaction. `task` notes belong to the pane; `carry` notes follow the pane's memory scope across restarts and account changes.

Requires a running FloaTerm and a Claude Code session inside one of its panes (the `floatterm-browser` MCP server only exposes tools there).

## Slots
- `task`: must be remembered until this job is done (decisions, promises, remaining steps, why blocked). Keyed to this pane's ID, so it may not follow the pane after an app relaunch. Untouched for 48 hours it drops out of the session-start render; untouched for 72 hours it is archived into memory search (not deleted).
- `carry`: facts the next session in the same memory scope needs (not the `pane_set_role` role). Facts, not instructions. Fails if the pane has no memory scope assigned.

## Steps
1. On receiving a decision or promise: `note_set(slot: "task", key, value, source?)` immediately.
2. Same key overwrites (keys are whitespace-normalized). Limits: `key` up to 60 chars, `value` up to 500, `source` cut to 80 chars, 50 non-archived notes per owner (per pane for `task`, per scope for `carry`).
3. Job done: `note_delete(slot: "task", key)` right after reporting.
4. Wrong or obsolete carry: `note_delete`. `note_list` shows your notes; `notes_all` is controller-only.

## Rules
- Never store secrets (keys, tokens, passwords). The app scans `key`, `value`, and `source` and refuses key-shaped patterns, credentials, card numbers, 32+ char mixed-case blobs, and browser-filled secrets (6+ chars) on a best-effort basis; bare passwords or lowercase-hex keys can still pass, so do not rely on it.
- At session start (and after compaction), up to 3 recent lines per slot (cut to 120 chars each, 2000-char budget total; rest shown as `+N more`) are re-shown automatically; use `note_list` for the rest.

Tools: `note_set`, `note_delete`, `note_list`, `notes_all`.
