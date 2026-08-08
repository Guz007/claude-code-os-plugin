# Claude Code OS

Context engineering discipline for Claude Code, packaged as a plugin. Built and used daily on Windows 11 + Git Bash — the platform most agentic-coding content ignores.

Free wedge: 6 skills + 3 commands.

## The problem

Claude Code gets worse the longer you use it, and the reason is boring: the
files it reads every session grow monotonically. A `CLAUDE.md` written in month
one still asserts things that stopped being true in month two. `memory/`
accumulates entries that contradict each other and nothing ever deletes one.
Build output floods the context window until the actual task is a rounding
error.

None of that is a model problem. It's a maintenance problem, and it has the same
shape as any other codebase rot: additive by default, destructive only on
purpose.

This plugin is the maintenance pass, automated.

## What changes

- Instruction and memory files get **pruned before they get appended to** — every
  hygiene run deletes stale and contradictory entries first.
- New repos get a `CLAUDE.md` derived from what the code actually does, not from
  what you meant to build.
- Reviews produce findings with working exploit narratives, or produce nothing.
- Build/test/git loops stop eating 60–90% of your context window.

## Install

```
/plugin marketplace add Guz007/claude-code-os-plugin
/plugin install claude-code-os@claude-code-os
```

Or clone and point at the local path:

```bash
git clone https://github.com/Guz007/claude-code-os-plugin
```

```
/plugin marketplace add ./claude-code-os-plugin
```

## Skills (model-invoked)

Claude loads these automatically when the situation matches.

| Skill | Triggers when |
|-------|---------------|
| `claude-md-bootstrap` | A repo has no CLAUDE.md, or the existing one has drifted from the code |
| `memory-bootstrap` | Starting on an unfamiliar repo; `memory/` is empty |
| `memory-hygiene` | End of session, weekly cadence, or memory files have gone stale and contradictory |
| `adversarial-review` | A plan needs breaking before reality breaks it |
| `rtk-discipline` | Build/test/git loops are flooding context with noise |
| `skill-authoring` | A repeated prompt should become a real skill |

## Commands (user-invoked)

| Command | Does |
|---------|------|
| `/security-review <path or PR#>` | Adversarial audit — attack surface, taint trace, exploit narratives. Findings without a working narrative get dropped. |
| `/pr-review <PR#> [--verbose]` | First-pass PR review against *your* conventions, not generic best practices. Never posts without approval. |
| `/feynman <topic> [mode]` | Seven learning drills: explain, first-principles, recall, schedule, compress, plan, weakness. |

## Design Principles

1. **Destructive before additive.** Memory and instruction files rot by accumulation. Every maintenance pass prunes before it appends.
2. **Approval gates on anything persistent.** One bad auto-written memory entry becomes a permanent behavioral constraint.
3. **Specificity or drop it.** A security finding with no exploit narrative is noise. A convention with no example is aspiration.
4. **Pointers over content.** Files loaded every session must stay lean.

## Full Library

This plugin is the free subset. The complete Claude Code OS:

- [Starter Kit — $29](https://guzmancer0.gumroad.com/l/claude-code-os) — the full framework and prompt library
- [Wiki + Prompts — $79](https://guzmancer0.gumroad.com/l/cco-wiki-prompts) — Karpathy-pattern knowledge wiki plus 50+ prompts
- [Setup Audit — $297](https://guzmancer0.gumroad.com/l/cco-audit) — 60 minutes on your actual repo and CLAUDE.md
- [Install — $1,497](https://guzmancer0.gumroad.com/l/cco-install) — one week, async, your stack

## License

MIT
