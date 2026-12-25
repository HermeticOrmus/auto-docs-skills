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

Install it with one line: see [Install](#install).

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

### One line, as a Claude Code plugin

This repo is a plugin marketplace with one plugin, `auto-docs`. Run this in a shell:

```bash
claude plugin install auto-docs --marketplace HermeticOrmus/auto-docs-skills
```

It adds the marketplace and installs the plugin in one step (Claude Code 2.1.292 or later). The skill then runs as `/auto-docs:auto-docs` in any project.

On an older Claude Code, the same install in two steps:

```bash
claude plugin marketplace add HermeticOrmus/auto-docs-skills
claude plugin install auto-docs@auto-docs-skills
```

### One line, with the `skills` CLI

The [`skills`](https://skills.sh/docs) CLI of the open agent skills ecosystem reads the same `skills/` directory. Run this in the project that should get the skill:

```bash
npx skills add HermeticOrmus/auto-docs-skills
```

It copies the skill to `.agents/skills/auto-docs` in that project and links it for Claude Code under `.claude/skills/`. To see what it would install first:

```bash
npx skills add HermeticOrmus/auto-docs-skills --list
```

### Manual: as a project CLAUDE.md

Drop [`CLAUDE.md`](CLAUDE.md) at the root of your repository. Claude Code picks it up automatically. Merge with existing project instructions if any.

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/HermeticOrmus/auto-docs-skills/main/CLAUDE.md
```

### Manual: as a Claude Code skill

The same protocol is packaged as a skill under [`skills/auto-docs/`](skills/auto-docs/). Copy or symlink it into `~/.claude/skills/`:

```bash
git clone https://github.com/HermeticOrmus/auto-docs-skills
mkdir -p ~/.claude/skills
ln -s "$PWD/auto-docs-skills/skills/auto-docs" ~/.claude/skills/auto-docs
```

### Manual: as a `/auto-docs` slash command

Copy the protocol into your Claude Code commands directory to invoke it as `/auto-docs`:

```bash
mkdir -p ~/.claude/commands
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

---

## Part of the Libre Open-Source Stack for Claude Code

This repository is part of a growing family of open-source toolkits for Claude Code.

### Libre suite — comprehensive plugin bundles

- [LibreUIUX-Claude-Code](https://github.com/HermeticOrmus/LibreUIUX-Claude-Code) — UI/UX development (152 agents, 70 plugins, 76 commands, 74 skills)
- [LibreArch-Claude-Code](https://github.com/HermeticOrmus/LibreArch-Claude-Code) — Software architecture and system design
- [LibreCopy-Claude-Code](https://github.com/HermeticOrmus/LibreCopy-Claude-Code) — Technical writing and documentation engineering
- [LibreDevOps-Claude-Code](https://github.com/HermeticOrmus/LibreDevOps-Claude-Code) — DevOps engineering and infrastructure automation
- [LibreEmbed-Claude-Code](https://github.com/HermeticOrmus/LibreEmbed-Claude-Code) — Embedded systems, firmware, and IoT development
- [LibreFinTech-Claude-Code](https://github.com/HermeticOrmus/LibreFinTech-Claude-Code) — Financial technology development
- [LibreGEO-Claude-Code](https://github.com/HermeticOrmus/LibreGEO-Claude-Code) — AI-search optimization (ChatGPT, Perplexity, Gemini, Google AI Overviews)
- [LibreGameDev-Claude-Code](https://github.com/HermeticOrmus/LibreGameDev-Claude-Code) — Game development across Godot, Unity, Unreal
- [LibreMLOps-Claude-Code](https://github.com/HermeticOrmus/LibreMLOps-Claude-Code) — ML engineering and AI operations
- [LibreMobileDev-Claude-Code](https://github.com/HermeticOrmus/LibreMobileDev-Claude-Code) — Mobile app development (Flutter, React Native, native iOS, native Android)
- [LibreSecOps-Claude-Code](https://github.com/HermeticOrmus/LibreSecOps-Claude-Code) — Security operations
- [LibreSessionFlow-Claude-Code](https://github.com/HermeticOrmus/LibreSessionFlow-Claude-Code) — Session lifecycle: handoff, pickup, absorb, explore, close

### Skills mini-repos — single CLAUDE.md drop-ins

- [vibe-engineer-skills](https://github.com/HermeticOrmus/vibe-engineer-skills) — Direct AI codegen well: hypothesis before help, scoped prompts, validate before accepting
- [markdown-discipline-skills](https://github.com/HermeticOrmus/markdown-discipline-skills) — Strip AI-slop from markdown (no em dashes, no marketing fluff)
- [shell-safety-skills](https://github.com/HermeticOrmus/shell-safety-skills) — `set -euo pipefail` discipline plus 15 failure-mode examples
- [commit-standard-skills](https://github.com/HermeticOrmus/commit-standard-skills) — Ormus Commit Standard v1.0 plus commit-msg hook and commitlint
- [unwoke-skills](https://github.com/HermeticOrmus/unwoke-skills) — Strip AI theater (ten sins to eliminate, symmetric engagement)
- [python-conventions-skills](https://github.com/HermeticOrmus/python-conventions-skills) — Modern Python 3.11+ (types, pathlib, async, ruff, mypy, uv)
- [typescript-conventions-skills](https://github.com/HermeticOrmus/typescript-conventions-skills) — TypeScript strict mode, discriminated unions, Result types
- [hermetic-laws-skills](https://github.com/HermeticOrmus/hermetic-laws-skills) — Seven Hermetic Principles applied to engineering
- [riper-workflow-skills](https://github.com/HermeticOrmus/riper-workflow-skills) — Research / Innovate / Plan / Execute / Review systematic dev
- [six-day-cycle-skills](https://github.com/HermeticOrmus/six-day-cycle-skills) — Sustainable shipping cadence with mandatory rest
- [token-optimization-skills](https://github.com/HermeticOrmus/token-optimization-skills) — Claude Code token and context optimization
- [osint-skills](https://github.com/HermeticOrmus/osint-skills) — OSINT research methodology (multi-wave investigative spiral)
- [calcinate-skills](https://github.com/HermeticOrmus/calcinate-skills) — Stage 1 of the Magnum Opus (burn project bloat)
- [claude-md-overhaul-skills](https://github.com/HermeticOrmus/claude-md-overhaul-skills) — Audit CLAUDE.md and MEMORY.md against caps
- [session-handoff-skills](https://github.com/HermeticOrmus/session-handoff-skills) — Session handoff and pickup discipline
- [naming-skills](https://github.com/HermeticOrmus/naming-skills) — Product naming methodology (mine the brand's vocabulary)
- [magnum-opus-skills](https://github.com/HermeticOrmus/magnum-opus-skills) — Seven-stage alchemy applied to project transformation
- [mem-search-skills](https://github.com/HermeticOrmus/mem-search-skills) — Search claude-mem cross-session memory: search, filter, fetch
- [hypothesis-debugging-skills](https://github.com/HermeticOrmus/hypothesis-debugging-skills) — Hypothesis-driven debugging: reproduce, isolate, test, fix
- [vibe-proof-skills](https://github.com/HermeticOrmus/vibe-proof-skills) — Security hardening for vibe-coded full-stack apps
- [tdd-skills](https://github.com/HermeticOrmus/tdd-skills) — Test-driven development (Red-Green-Refactor) for JS/TS and Python
- [mars-skills](https://github.com/HermeticOrmus/mars-skills) — Production-readiness audit: the five mortal sins of vibe-coded MVPs
- [git-workflow-skills](https://github.com/HermeticOrmus/git-workflow-skills) — Clean git workflow: branch, atomic commits, reviewable PRs
- [code-review-skills](https://github.com/HermeticOrmus/code-review-skills) — Domain-aware code review: classify the code, then focus
- [code-comprehension-skills](https://github.com/HermeticOrmus/code-comprehension-skills) — Understand an unfamiliar codebase fast
- [dx-audit-skills](https://github.com/HermeticOrmus/dx-audit-skills) — Audit developer experience: docs, onboarding, tooling friction
- [setup-env-skills](https://github.com/HermeticOrmus/setup-env-skills) — Set up a project's development environment
- [automate-skills](https://github.com/HermeticOrmus/automate-skills) — Turn repetitive tasks into reliable automation scripts
- [quick-fix-skills](https://github.com/HermeticOrmus/quick-fix-skills) — Fast troubleshooting for common issues
- [prime-context-skills](https://github.com/HermeticOrmus/prime-context-skills) — Prime project context at the start of a session
- [learning-skills](https://github.com/HermeticOrmus/learning-skills) — Learn any technology: roadmaps, explanations, practice, cheatsheets, comparisons
- [linux-sysadmin-skills](https://github.com/HermeticOrmus/linux-sysadmin-skills) — Linux system administration: security, performance, diagnostics, monitoring, maintenance

### Template source

- [andrej-karpathy-skills](https://github.com/HermeticOrmus/andrej-karpathy-skills) — the canonical single-file CLAUDE.md pattern (fork of jiayuan_jy's original)

Star the family, not just one — that's how the suite stays coherent.
