<p align="center">
  <img src="https://ormus.solutions/mascot/pixellab_liquid_to_star.gif" alt="Token Optimization Skills" width="128" style="image-rendering: pixelated;" />
</p>

<h1 align="center">Token Optimization Skills</h1>

<p align="center">
  <em>A CLAUDE.md for Claude Code token optimization — CLAUDE_AUTOCOMPACT_PCT_OVERRIDE, MAX_THINKING_TOKENS, and other env vars that control cost and context behavior.</em>
</p>

<p align="center">
  <a href="https://github.com/HermeticOrmus/token-optimization-skills/stargazers"><img src="https://img.shields.io/github/stars/HermeticOrmus/token-optimization-skills?style=flat-square&color=aa8142" alt="Stars" /></a>
  <a href="https://github.com/HermeticOrmus/token-optimization-skills/blob/main/LICENSE"><img src="https://img.shields.io/github/license/HermeticOrmus/token-optimization-skills?style=flat-square&color=aa8142" alt="License" /></a>
  <a href="https://github.com/HermeticOrmus/token-optimization-skills/commits"><img src="https://img.shields.io/github/last-commit/HermeticOrmus/token-optimization-skills?style=flat-square&color=aa8142" alt="Last Commit" /></a>
  <img src="https://img.shields.io/badge/Claude_Code-aa8142?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />
</p>

---

> **A single `CLAUDE.md` for Claude Code token optimization. Environment variables and behavioral patterns that control cost, context, and thinking depth.**

Install it with one line: see [Install](#install).

## The two vars that matter most

```bash
export CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=70  # compact at 70% context
export MAX_THINKING_TOKENS=16000           # halve the thinking budget for routine work
```

Setting these alone can cut a Claude Code workflow's cost by 30-60% for routine work, with negligible quality impact when chosen correctly.

## What this covers

| Layer | Variable / pattern |
|---|---|
| Context | `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`, manual `/compact` at phase transitions |
| Thinking depth | `MAX_THINKING_TOKENS` — when to raise, when to lower |
| File reading | `Read` with offset/limit, `Grep` before `Read` |
| Cache | 5-minute TTL, don't leave half-finished prompts cold |
| Session shape | Separate sessions for routine vs. complex work |

Full content: [`CLAUDE.md`](CLAUDE.md).

## Install

One line, as a Claude Code plugin (Claude Code 2.1.292 or later):

```bash
claude plugin install token-optimization-skills --marketplace HermeticOrmus/token-optimization-skills
```

This adds the repository as a marketplace and installs its plugin, which provides the skill `token-optimization`. To check it:

```bash
claude plugin details token-optimization-skills@token-optimization-skills
```

The same in two steps:

```bash
claude plugin marketplace add HermeticOrmus/token-optimization-skills
claude plugin install token-optimization-skills@token-optimization-skills
```

One line, with the [`skills`](https://skills.sh/docs) CLI. It writes the skill to `.agents/skills` in the current project and links it into `.claude/skills` for Claude Code:

```bash
npx skills add HermeticOrmus/token-optimization-skills
```

### Manual copy

The `CLAUDE.md` alone, into the current directory:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/HermeticOrmus/token-optimization-skills/main/CLAUDE.md
```

The skill, by hand:

```bash
git clone https://github.com/HermeticOrmus/token-optimization-skills.git
mkdir -p ~/.claude/skills
cp -r token-optimization-skills/skills/token-optimization ~/.claude/skills/
```

Or copy the [Cursor rule](.cursor/rules/token-optimization.mdc) into your project.

## When this matters

- Multi-day projects with Claude Code
- Recurring automated sessions
- Cost-sensitive deployments
- Sessions where context limits are a real constraint

If you only use Claude Code for occasional one-off questions, the discipline isn't needed.

## See also

- [`vibe-engineer-skills`](https://github.com/HermeticOrmus/vibe-engineer-skills) — directing AI codegen well
- [`riper-workflow-skills`](https://github.com/HermeticOrmus/riper-workflow-skills) — phase discipline that pairs with context management
- Claude Code documentation: https://docs.anthropic.com/en/docs/claude-code
- Anthropic prompt caching: https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching

## License

MIT.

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
- [auto-docs-skills](https://github.com/HermeticOrmus/auto-docs-skills) — Generate and maintain project documentation
- [learning-skills](https://github.com/HermeticOrmus/learning-skills) — Learn any technology: roadmaps, explanations, practice, cheatsheets, comparisons
- [linux-sysadmin-skills](https://github.com/HermeticOrmus/linux-sysadmin-skills) — Linux system administration: security, performance, diagnostics, monitoring, maintenance

### Template source

- [andrej-karpathy-skills](https://github.com/HermeticOrmus/andrej-karpathy-skills) — the canonical single-file CLAUDE.md pattern (fork of jiayuan_jy's original)

Star the family, not just one — that's how the suite stays coherent.
