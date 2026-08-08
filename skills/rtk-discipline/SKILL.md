---
name: rtk-discipline
description: Token-saving terminal command discipline using rtk (Rust Token Killer) to filter noisy build, test, git, and CLI output. Use when the user has rtk installed, asks to reduce token burn from command output, or is running heavy build/test/git loops that flood context.
---

# RTK Discipline — Token-Killer Command Workflow

Wraps high-noise commands (`git`, `cargo`, `pnpm`, `gh`, `docker`, `kubectl`, `tsc`) with `rtk` to strip ANSI noise, deduplicate logs, and group output by file. Typical reduction: **60–90% fewer tokens per command**.

Requires `rtk` on PATH. If it is not installed, say so rather than silently emitting commands that will fail.

## The Golden Rule

**Prefix every terminal command with `rtk`.** If RTK has a dedicated filter, it uses it. If not, it passes through unchanged. Wrapping is always safe; skipping is the only way to lose.

In command chains, prefix every segment — `&&` runs each command in its own process, so only the first inherits the wrapper otherwise:

```bash
# Wrong — only the first command is filtered
rtk git add . && git commit -m "msg" && git push

# Right
rtk git add . && rtk git commit -m "msg" && rtk git push
```

## When to Apply

| Situation | Action |
|-----------|--------|
| Any build, test, lint, or typecheck | `rtk` wrap mandatory |
| Any git command | `rtk` wrap mandatory |
| Any GitHub CLI (`gh`) | `rtk` wrap mandatory |
| Reading part of a file >200 lines | `rtk read <file>` |
| Searching across files | `rtk grep <pattern>` |
| Debugging unknown command output | `rtk err <cmd>` — errors only |
| Need raw output for debugging | `rtk proxy <cmd>` — bypasses the filter |

## Useful Subcommands

```bash
rtk err <cmd>       # errors only from any command
rtk log <file>      # deduplicated logs with counts
rtk json <file>     # JSON structure without values
rtk summary <cmd>   # smart summary of output
rtk gain            # savings stats (--history for per-command)
rtk discover -a     # find missed RTK usage
```

## Anti-Patterns

| Pattern | Why it fails |
|---------|--------------|
| `git status \| head -30` | RTK already trims to signal; `head` loses semantic grouping |
| `cargo test 2>&1 \| grep FAIL` | `rtk cargo test` already does failures-only with file context |
| Running raw "to see what happens" | Burns 2k–10k tokens before you decide to filter |
| Wrapping interactive commands (`git rebase -i`, login flows) | RTK filters output, not input. Run TTY-bound commands raw. |
| Aliasing `git` → `rtk git` globally | Breaks tools that shell out to git expecting raw output. Apply as a prompt rule, not a system alias. |

## Token-Cost Math

A single `tsc` run on a medium TypeScript repo: ~12k tokens raw, ~2k through `rtk tsc`. Across a session of 30 builds, 50 git commands, and 20 test runs, the difference is roughly **150k–250k tokens** — one full context window per workday.

This is not a micro-optimization. It is the difference between "out of context, must compact" and "40% headroom left for the next task."

## Known Gaps

1. **TTY-interactive commands** — RTK cannot filter what has not been printed. `rebase -i`, `add -i`, and login flows must run raw.
2. **Stdin pipelines** — `cat foo | rtk cmd` defeats RTK; it filters its own command's output, not piped input.
3. **Hook-based auto-filtering is Unix-only.** On Windows, `rtk init -g` falls back to legacy mode — prefixing is manual, and this rule is the only mechanism.
