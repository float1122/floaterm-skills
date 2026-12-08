---
name: writing-commit-messages
description: >-
  Write a Git commit message in subsystem-prefix style. Use when the user asks to write, draft or fix a commit message.
---

# Writing Commit Messages

Follow the project's commit style. If the repo has its own CONTRIBUTING or commit rules, those win over this default.

## Format
```
<subsystem>: <summary>

<references to issues/PRs, own lines, only if any>

<long form description>
```

## Subject line
- Subsystem prefix: short lowercase identifier for the area changed, taken from the diff's file paths (`terminal`, `config`, `font`, `macos`, `build`). Nest with `/` only when helpful and exclusive (`terminal/osc`).
- Summary: lowercase start, imperative mood, no trailing period, whole subject ideally under 60 characters.

## References
List issue/PR/discussion numbers on their own lines after the subject, separated by a blank line (`#1234`). No references: omit the section, no blank line.

## Long description
- Say what changed, what the previous behavior was, and how the new behavior works.
- Plain prose, no bullets, wrap near 72 columns. Focus on why and how, not a restatement of the diff.
- Direct and technical, no filler. A handful of paragraphs at most.

## Workflow
1. If a `.jj` directory exists use `jj` instead of `git`.
2. Diff since the last commit; identify the subsystem and any referenced issues (also from the branch name).
3. Draft the message, apply the commit.
4. Do not push.
