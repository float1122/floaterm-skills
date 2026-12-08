---
name: session-presets
description: >-
  Save the current Claude session as a launch preset and reopen presets later. Use to keep a session resumable or to open a prepared pane.
---

# Session Presets

Requires a running FloaTerm and a Claude Code session inside one of its panes (the `floatterm-browser` MCP server only exposes tools there).

## Steps
- Save (any pane): `preset_save_session` stores a resume command (`claude --resume <id>`, keeping existing launch flags), the folder (relative to `~`), and the login profile from the live status line. Supports optional `name` (uniquified with ` 2`, ` 3`) and `update_current` mode; fails if no session ID is captured yet.
- Reopen (controller): `presets_list`, then `preset_launch(preset, target?)` where `preset` is an id or exact name (duplicate names are refused) and `target` is `tab` (default), `window`, `split_right`, or `split_down`. Check `panes_list` first: the app does not block opening a session already running in another pane.
- Create / reload (controller): `preset_create` requires `profileID` and allows only `claude` with allowlisted arguments. `presets_reload` reloads `presets.json` from disk.

## Rules
- Never write or edit `presets.json` yourself; call `presets_reload` only after the owner edited it. `presets_reload` loads commands from `presets.json` without `preset_create`'s allowlist check, and `preset_launch` types the command into a login shell with the account token prefix.
- Pass the owner's chosen `profileID` to `preset_create` rather than picking one yourself. If a saved session switches accounts, FloaTerm automatically re-points that preset's `profileID`.

Tools: `preset_save_session`, `presets_list`, `preset_launch`, `preset_create`, `presets_reload`.
