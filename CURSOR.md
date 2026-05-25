# Using this repo with Cursor

This project includes a Cursor project rule so the auto-docs protocol is available when you work here.

## In this repository

1. Open the folder in Cursor.
2. The rule [`.cursor/rules/auto-docs.mdc`](.cursor/rules/auto-docs.mdc) is committed with `alwaysApply: false`, so it loads on demand rather than on every turn.
3. Invoke it by reference when you want docs generated or refreshed: ask Cursor to apply the auto-docs rule, or paste the contents of [`CLAUDE.md`](CLAUDE.md) into the chat.

The rule is set to `alwaysApply: false` on purpose. Documentation generation is an action you run when docs are missing or stale, not a constraint that should shape every edit.

## Use the same protocol in another project

**Cursor (recommended)**: Copy `.cursor/rules/auto-docs.mdc` into that project's `.cursor/rules/` directory (create the folders if needed). Merge with existing rules as you like.

**Other AI coding tools**: If a stack only supports a root instruction file, copy [`CLAUDE.md`](CLAUDE.md) into that project instead, or merge its contents into your existing instructions. Most modern AI coding tools (Claude Code, Continue, Cline, Windsurf, Aider) read a root-level instruction file.

## Optional: personal Agent Skills

If you want the same protocol as a reusable skill under `~/.cursor/skills`, use [`skills/auto-docs/SKILL.md`](skills/auto-docs/SKILL.md). Copy or symlink it into your personal skills directory.
