---
name: outbound-text-check
description: >-
  Check text for secrets, personal details and internal infrastructure before it leaves the machine (messages, issues, PRs, public docs). Use before sending or publishing text to another person or system.
---

# Outbound Text Check

Second line of defense before text leaves: a stricter check than plain secret masking. If any rule hits, do not send; report only the rule id, never the matched text or its position.

## Rules
- **Secrets**: everything in the `redact-secrets` plugin, plus 32+ hex chars (a 40-char git SHA is allowed), 32+ char base64-alphabet runs with 4+ digits, 4+ letters and 3+ letter/digit switches, any 21+ char random-looking (high-entropy) base64-alphabet run, `whsec_...`, values just typed into a browser form, and phrases like "the password is ..." or `비번=...`.
- **Phone numbers**: Korean mobile (01x-xxxx-xxxx in any separator style), +82 forms, E.164 (`+` and 8-15 digits), 4-4 digit pairs split by a space, dot or dash (pairs that both look like years are skipped), and landline forms.
- **E-mail addresses.**
- **Local paths**: the macOS users directory plus a name, `/home/<name>`, `~/`, `/Volumes/<name>`, `C:\Users\`.
- **Internal hosts**: `*.ts.net`, `*.local`, `*.internal`, `*.lan`, `*.corp`, `*.intranet`, `*.home.arpa`, your own ssh aliases and user name (keep them in a private deny-list file, never in the repo).
- **Private addresses**: dotted private IPv4, loopback, CGNAT 100.64.0.0/10, documentation/benchmark ranges, 240.0.0.0/4, `::ffff:` mapped forms, an IPv4 written as one decimal/hex number, IPv6 unique-local and link-local, MAC addresses.
- **Links**: only plain public `https://` URLs without `?`, `#` or `user@` credentials. Code fences are always refused; no attachments if the channel is plain text.
- **Hidden characters**: refuse control, format, invisible, combining, variation-selector and odd-space characters.

## Steps
1. Run every rule on the raw text and on its NFKC-normalized and de-obfuscated forms (`10[.]0[.]0[.]1`, `name(at)host`), and on title plus body joined. Run only the split-key, hex and personal-detail rules also on the compact form (spaces, dashes and line breaks removed); running the other rules on glued text causes false blocks.
2. Any hit: block. Tell the user which rule ids fired and ask them to rewrite generically.
3. A check you cannot complete counts as a block.

## Notes
- With FloaTerm installed, the real check is `mem secret-check`: stdin `{"texts": [...], "secrets": [...]}` → `{ok, blocked, rule}`, and it fails closed. Prefer it over checking by hand.
- This is the logic of the peer messenger's two checks. Inside FloaTerm the same checks run automatically on peer messages (see the `peer-request` plugin).
