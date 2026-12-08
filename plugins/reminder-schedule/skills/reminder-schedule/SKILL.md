---
name: reminder-schedule
description: >-
  Schedule a one-shot or repeating reminder (survives restarts and account changes when the pane has a role). Use for 'check this in 30 minutes' or daily checks.
---

# Reminder Schedule

Requires a running FloaTerm and a Claude Code session inside one of its panes (the `floatterm-browser` MCP server only exposes tools there).

## Steps
```text
schedule_add(text: "check deploy log, report if abnormal", inMinutes: 30)
schedule_add(text: "morning check", at: "09:00", everyMinutes: 1440)
schedule_list
schedule_cancel(id)   # at least 8 characters of the id
```
When due, FloaTerm types a Korean header line `[Floaterm 예약 · id=...] <text>` (with `· <N>분마다` for repeating and `· 늦음 N분` if late) into the pane once Claude is idle (at most one line per pane per 20 s tick). Missed recurring slots are skipped (no burst); a missed one-shot is delivered late.

## Rules
- `text`: one plain line, at most 300 chars, no control characters. Write it as a self-contained instruction; the future you has no context.
- Pass exactly one of `at` (`HH:mm` for today, or tomorrow if already past; an ISO timestamp already past is refused) or `inMinutes` (`1..10080`). Optional `everyMinutes` is `5..10080`.
- Capacity: at most 30 reminders per target and 200 in total.
- Survives app restart and account switch when the pane has a role (`pane_set_role`). Without a role it is tied to the pane ID, which can change on relaunch and leave the reminder undelivered.
- Non-controllers may pass `target` only for their own pane or role, and `schedule_list` shows only their own reminders. Targeting another pane and listing all reminders are controller-only.

Tools: `schedule_add`, `schedule_list`, `schedule_cancel`.
