# GitHub Copilot Instructions

The canonical agent instructions live in [AGENTS.md](../AGENTS.md). Follow them.

`AGENTS.md` imports its always-on rules with `@` lines, which Copilot does not resolve.
Also read these rule files — they apply to every task:

- [.claude/rules/code-style.md](../.claude/rules/code-style.md)
- [.claude/rules/naming.md](../.claude/rules/naming.md)
- [.claude/rules/git-workflow.md](../.claude/rules/git-workflow.md)
- [.claude/rules/scope.md](../.claude/rules/scope.md)
- [.claude/rules/verification.md](../.claude/rules/verification.md)
- [.claude/rules/dependencies.md](../.claude/rules/dependencies.md)
- [.claude/rules/no-guessing.md](../.claude/rules/no-guessing.md)
- [.claude/rules/config-and-env.md](../.claude/rules/config-and-env.md)
- [.claude/rules/comments.md](../.claude/rules/comments.md)

Read these too when working on the files they cover:

- [.claude/rules/ui-and-styling.md](../.claude/rules/ui-and-styling.md) — `frontend/**`
- [.claude/rules/typescript.md](../.claude/rules/typescript.md) — `*.ts`, `*.tsx`

This file exists only so GitHub Copilot auto-discovers the shared rules; do not
duplicate rule content here. When a convention changes, edit `AGENTS.md` (or the
relevant file under `.claude/rules` and `.doc/`), never this pointer — but keep the
list above in step when a rule file is added or removed.
