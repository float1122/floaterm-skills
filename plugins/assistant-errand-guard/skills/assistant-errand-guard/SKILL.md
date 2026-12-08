---
name: assistant-errand-guard
description: >-
  Run errands (login, signup, purchase, send, post, call, delete) in an assistant pane with a human confirmation before each guarded action. Use in assistant panes.
---

# Assistant Errand Guard

Requires a running FloaTerm and a Claude Code session inside one of its panes (the `floatterm-browser` MCP server only exposes tools there). Applies to panes whose role is `assistant` or `assistant` followed by `-`, `_` or `.` (for example `assistant-2`, `assistant_mail`). Open one from the menu Presets ▸ Open assistant pane.

## Kinds and defaults (`~/.config/floaterm/assistant`, one `kind = ask|auto|off` per line)
login auto, signup ask, purchase ask, send ask, post ask, organize auto (read, label, archive only), call ask, delete ask.
- The file must be your own private file (regular file, owned by you, not group/other-writable); otherwise the defaults apply. Settings are read at Claude start and on every click.
- `login = auto` means logging in to any site needs no confirmation.

## Steps
1. Before any action of an `ask` kind: `assistant_confirm(kind, summary)`. `summary` is required: what, to whom and how much. It is also shown on the owner's notification channel, so never put a secret in it. Waits up to 2 minutes (5 s to 10 min); a yes grants a one-time approval for that pane and kind, valid 5 minutes, consumed only by the next guarded action that is allowed.
2. `off` kinds are handed to the human, not done; even an approval does not unlock them.
3. A yes that arrives over the notification channel is confirmed again in the app for purchase, delete and call. The in-app window defaults to Deny; Allow becomes pressable 1 s after it appears.
4. Passwords only via `browser-secret-fill`; 2FA and CAPTCHA via `ask-owner`.

## What the guard checks (and what it does not)
- Checked tools: `browser_click`, `browser_click_at`, `browser_drag`, `browser_select`, an accepted `browser_dialog`, and `browser_type` only when it submits (`submit: true` or a newline). Pressing keys, `browser_navigate` and `browser_upload_file` are **not** checked: opening a checkout URL directly or uploading a file needs your own confirmation.
- It classifies a target by a fixed keyword list in **Korean and English only** (pay/buy/checkout/결제/구매, send/보내기, post/publish/게시, sign up/register/가입, call/dial/tel:/전화, delete/삭제, organize words), reading body text, aria-label, value, title, placeholder and tel: links. English words match whole words only. Buttons in other languages, icon-only buttons or wording like "Confirm", "Done", "Continue" are **not** classified. Do not rely on the guard as the only barrier: call `assistant_confirm` yourself whenever an action is one of the kinds above.
- Unreadable targets and iframe targets fail closed (click iframe content via the snapshot frame/ref). `browser_eval` is always refused in assistant panes.

## Rules
- Never store or type card numbers; use the payment method saved on the site or hand over.
- Phone: no built-in calling; an optional executable `~/.config/floaterm/assistant-call <number> <message>` runs after confirmation. It must be a regular executable owned by you and not group/other-writable.

Tools: `assistant_confirm` plus the browser tools.
