---
name: redact-secrets
description: >-
  Scan or mask secret-shaped values in text before storing, logging, pasting or sending it. Use when handling text that may contain API keys, tokens, passwords, private keys or card numbers.
---

# Redact Secrets

Conservative masking pass to run before text is stored, logged, committed or shared. Replace each match with `[REDACTED]`. Never print the original value in your answer.

## Patterns (specific formats first, generic key=value last)
| Name | Shape |
|---|---|
| private_key | `-----BEGIN ... PRIVATE KEY-----` through its END line (or end of text) |
| jwt | `eyJ...` three base64url segments, each 8+ chars |
| anthropic / openai | `sk-ant-` + 16+ chars; `sk-` (optionally `proj-`/`live-`/`test-`) + 20+ chars |
| payment_live_key | `live_`/`test_` + `sk`/`ck`/`gck`/`gsk` + 10+ chars |
| stripe | `sk_`/`rk_`/`pk_` + `live`/`test` + 10+ chars |
| aws_key_id | `AKIA` or `ASIA` + 16 uppercase alphanumerics |
| github | `ghp_`, `gho_`, `ghu_`, `ghs_`, `ghr_` + 20+ chars; `github_pat_` + 20+ chars |
| slack | `xox[abeprs]-` or `xapp-` + 10+ chars of letters, digits, `-` |
| google | `AIza` + 30+ chars |
| telegram_bot | `<8-10 digits>:<30-40 chars>`, also when glued to `bot` in a URL |
| bearer / basic | case-insensitive `Bearer <16+ chars of A-Z a-z 0-9 . _ ~ + / = ->`, `Basic <12+ base64 chars>` |
| env_secret | UPPERCASE name of `[A-Z0-9_]` containing `SECRET`, `TOKEN`, `PASSWORD`, `PASSWD`, `_KEY` (underscore required) or `APIKEY`, then `=` and a 4+ char value without whitespace or quotes: mask the value (`KEY=x`, `MYKEY=x` do not match this row) |
| url_credentials | `scheme://user:pass@host`: mask `user:pass` |
| kv_secret | case-insensitive `api_key`/`apikey`/`api-key`, `secret`, `secret_key`, `client_secret`, `token`, `access_token`, `refresh_token`, `auth_token`, `password`, `passwd`, `pwd`, `private_key`, Korean `비밀번호`/`비번`/`패스워드`/`시크릿`/`보안키`/`api키`, followed by `:` or `=` (Korean names also by a particle or a space, e.g. `비밀번호는 x`) and a 5+ char value that stops at whitespace, quotes, comma or semicolon: mask the value |
| card number | 13-19 digits (spaces/dashes allowed) that pass the Luhn check and are not all one digit |

## Steps
0. Prefer a local tool (a script or regex run in the shell, or FloaTerm's memory CLI) over reading the text yourself: once a raw secret is in your context it is also in the session transcript, and masking it in chat does not remove it from there.
1. Scan the text with every row above; keep the key name for key/value matches, mask only the value.
2. Replace matches, report only counts per pattern name and line numbers.
3. If the text must stay unmasked (the user owns it and says so), still do not echo it back.
4. Unsure whether something is a secret: mask it and say so.

## Notes
- If the memory CLI of FloaTerm is installed, this rule set masks memory rows automatically before they are stored (see the `memory-search` plugin). Pane notes refuse instead of masking, and also refuse a 32+ char mixed-case alphanumeric run and any value the app typed into the browser.
- Masking is a safety net, not a vault. Real secrets belong in a Keychain or a 0600 file, typed by the human.
