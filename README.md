<p align="center">
  <img src="https://ormus.solutions/mascot/pixellab_liquid_to_book.gif" alt="Auto Docs Skills" width="128" style="image-rendering: pixelated;" />
</p>

<h1 align="center">Auto Docs Skills</h1>

<p align="center">
  <em>A Claude Code skill that generates and maintains project documentation — README, API docs, and architecture notes — from the code.</em>
</p>

<p align="center">
  <a href="https://github.com/HermeticOrmus/auto-docs-skills/stargazers"><img src="https://img.shields.io/github/stars/HermeticOrmus/auto-docs-skills?style=flat-square&color=aa8142" alt="Stars" /></a>
  <a href="https://github.com/HermeticOrmus/auto-docs-skills/blob/main/LICENSE"><img src="https://img.shields.io/github/license/HermeticOrmus/auto-docs-skills?style=flat-square&color=aa8142" alt="License" /></a>
  <a href="https://github.com/HermeticOrmus/auto-docs-skills/commits"><img src="https://img.shields.io/github/last-commit/HermeticOrmus/auto-docs-skills?style=flat-square&color=aa8142" alt="Last Commit" /></a>
  <img src="https://img.shields.io/badge/Claude_Code-aa8142?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />
</p>

---

A documentation protocol packaged as a `CLAUDE.md`, a Claude Code skill, a `/auto-docs` slash command, and a Cursor rule. Point it at a project and it reads the code, then writes or refreshes the docs the project needs.

## The problem

Documentation rots. Code changes on every commit; docs change when someone remembers. The gap widens until the README describes a project that no longer exists, and the people who pay for that gap are the new contributors who trust the docs and lose a day discovering they were wrong.

The rot is structural. Docs live in a separate file from the code that defines them, so nothing forces them to move together. Manual upkeep loses to entropy because it depends on a human noticing drift and choosing to fix it.

The fix is to treat docs as derived from the code. Generate them from what is actually there, and regenerate the parts that drifted whenever the code surface changes.

## What it generates and maintains

- A README: what the project is, how to install and run it, the shortest usage path, and pointers onward.
- An API reference: every public export, route, CLI command, and config key, with signatures, parameters, return shapes, and real usage examples.
- Architecture notes: component responsibilities, data flow, and the non-obvious design decisions behind the layout.
- Setup docs: prerequisites, step-by-step install, an environment-variable table, and how to verify it worked.

It is built to re-run. On the second pass it diffs the current code surface against what the docs claim, regenerates only the sections whose source changed, and flags docs that reference code that no longer exists.

It documents the public surface and skips the noise: private helpers, self-evident code, generated files, and prose that restates a function name.

## Install

### As a project CLAUDE.md

Drop [`CLAUDE.md`](CLAUDE.md) at the root of your repository. Claude Code picks it up automatically. Merge with existing project instructions if any.

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/HermeticOrmus/auto-docs-skills/main/CLAUDE.md
```

### As a Claude Code skill

The same protocol is packaged as a skill under [`skills/auto-docs/`](skills/auto-docs/). Copy or symlink it into `~/.claude/skills/`:

```bash
git clone https://github.com/HermeticOrmus/auto-docs-skills
ln -s "$PWD/auto-docs-skills/skills/auto-docs" ~/.claude/skills/auto-docs
```

### As a `/auto-docs` slash command

Copy the protocol into your Claude Code commands directory to invoke it as `/auto-docs`:

```bash
curl -o ~/.claude/commands/auto-docs.md https://raw.githubusercontent.com/HermeticOrmus/auto-docs-skills/main/CLAUDE.md
```

Then run `/auto-docs` in any project to generate or refresh its documentation.

### In Cursor

See [`CURSOR.md`](CURSOR.md) for the Cursor-rule equivalent at [`.cursor/rules/auto-docs.mdc`](.cursor/rules/auto-docs.mdc).

## See also

- [`dx-audit-skills`](https://github.com/HermeticOrmus/dx-audit-skills): the audit companion. Auto Docs generates and maintains the docs; dx-audit assesses documentation and onboarding friction. Audit first to find the gaps, then generate to fill them.
- [`claude-md-overhaul-skills`](https://github.com/HermeticOrmus/claude-md-overhaul-skills): for the `CLAUDE.md` memory layer itself. Audit and improve the instructions Claude reads, rather than the docs humans read.

## Contributing

PRs welcome, especially additional worked runs in [`EXAMPLES.md`](EXAMPLES.md), language-specific detection notes for project types not yet covered, and adaptations of `CURSOR.md` for other AI coding tools.

## License

MIT. Use it, fork it, merge it into your own.
