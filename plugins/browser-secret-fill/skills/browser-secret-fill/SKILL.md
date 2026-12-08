---
name: browser-secret-fill
description: >-
  Fill a password or secret field without the value passing through the model, using a 0600 file or Keychain item bound to one origin. Use for logins in the pane browser.
---

# Browser Secret Fill

The app reads the secret itself and types it into the field. The result says only `filled N chars`.

Requires a running FloaTerm and a Claude Code session inside one of its panes (the `floatterm-browser` MCP server only exposes tools there).

## Secret sources (exactly one)
- File under `~/.config/` (symlinks resolved, must stay under `~/.config/`), a regular file owned by you, mode 0600 or stricter, at most 64 KB. Either a `KEY=value` line plus a `KEY_ORIGIN=https://host` line in the same file (blank and `#` lines skipped, an `export ` prefix and one pair of matching quotes are accepted), or a whole-file value with a sidecar `<file>.origin` holding `https://host`; the sidecar must pass the same private-file rules.
- Login Keychain generic password (`keychain_service` + `keychain_account`, both required) whose label is the origin, e.g. `security add-generic-password -s <service> -a <account> -l https://<host> -w`.
- The origin must be `https://host` with no path, query or credentials (`http` only for localhost / 127.0.0.1).

## Steps
1. `browser_snapshot` to find the field (input password/text/email/date/tel/number or textarea).
2. `browser_fill_secret(selector or ref, file, key)` or with the keychain source. An email input only takes a file secret read with key `ACCOUNT` or `EMAIL`.
3. Click the submit button. Check the result with a snapshot or a click only, and remember the page after login may show account data.

## Rules
- The secret is refused on any origin other than its own. This origin binding is the main protection; output scrubbing is a second line.
- The human creates and edits the secret files; never print or `cat` them.
- Fill and `browser_eval` block each other per origin: fill is refused where eval ever ran, eval is refused where a secret was filled (from any pane) or a filled field is on the page. Both last until FloaTerm restarts, and both are refused while the page is loading. So never run `browser_eval` on a site you will log in to.
- Screenshots and `ask-owner` are refused while a filled non-password field (text/email/date/tel/number/textarea) is still on the page, even scrolled out of view.
- A navigation whose URL query or fragment carries a filled value is cancelled (values of 8+ chars match anywhere, 2-7 chars only as a whole parameter value).
- Tool output is scrubbed of filled values in plain, percent-, form- and JSON-encoded forms, and URL queries are dropped from output while any secret is known. Other encodings (base64 and the like) are not caught, and values under 4 chars are not masked in text.
- 2FA codes and CAPTCHAs: use the `ask-owner` plugin.

Tool: `browser_fill_secret`.
