---
name: claude-md-bootstrap
description: Generate or rewrite a project's CLAUDE.md instruction file. Use when a project has no CLAUDE.md, when the existing one has drifted from the codebase, or when the user asks to bootstrap agent instructions for a repo.
---

# CLAUDE.md Bootstrap

CLAUDE.md is auto-loaded into every session in the project — every byte costs context tokens forever, but every byte that prevents a wrong path saves 100x more. Optimize for that ratio.

Three rules govern the file:

1. **Specific over general.** "Use ruff for linting" beats "follow Python best practices."
2. **Constraints over aspirations.** "Do not add type annotations to unchanged code" beats "write clean code."
3. **Pointers over content.** Link to the style guide; don't inline 500 lines of it.

## Procedure

1. Read README, `package.json` / `pyproject.toml` / `Cargo.toml`, and the top-level directory.
2. Fill the template below. Leave placeholders only where the codebase genuinely has no signal.
3. For **Conventions** — extract real rules from existing code (import style, test patterns, naming). Do not invent.
4. For **Applied Learning** — start empty unless commit history reveals a recurring fix pattern (3+ commits fixing the same bug class).
5. Output the filled CLAUDE.md and wait for approval before writing to disk.

## Template

```markdown
# Claude Instructions — <Project Name>

<One sentence: what this project is, who it serves, what state it's in.>

## Confidence Gate

Do not make changes until you have 95% confidence in the requirement. Ask follow-up questions until you reach it. Wrong paths cost more than clarifying questions.

## Tech Stack

- **<Language + version>** — <package manager, e.g. "Node 24 ES modules, no bundler">
- **<Test runner>** — <invocation, e.g. "node --test">
- **<Lint/format>** — <invocation>
- **<Platform notes>** — <e.g. "Windows 11 / Git Bash, forward slashes">

## Conventions

### <Language A>
- <Specific rule, e.g. "ES modules with explicit .js extensions in imports">
- <Test pattern, e.g. "Node built-in test runner — no jest/vitest">
- <Type policy, e.g. "No TypeScript unless project already uses it">

### General
- No unnecessary abstractions — three similar lines beats premature helper.
- No added comments, docstrings, or type annotations to unchanged code.
- Lean PRs — do what was asked, nothing more.

## Build Commands

| Task    | <Lang A>     | <Lang B>      |
|---------|--------------|---------------|
| Test    | `<cmd>`      | `<cmd>`       |
| Lint    | `<cmd>`      | `<cmd>`       |
| Format  | `<cmd>`      | `<cmd>`       |
| Types   | `<cmd>`      | `<cmd>`       |
| Start   | `<cmd>`      | —             |

## Context Rules

- Use sub-agents for any 3+ file exploration. Return summarized insights only.
- Compact at 60% context — preserve task state, then /clear.
- Pipe long outputs through `head`/`tail`. Limit before running.
- Cite `file:line` when referencing code, never paste the file.
- Batch independent tool calls into one message.

## Key Patterns

- <Domain pattern 1>
- <Domain pattern 2>

## Applied Learning

<Append-only log of incidents and the durable rule extracted. Each entry under 15 words.>

- <Example: "Google Slides autofit crashes batch update. Set font sizes explicitly.">
- <Example: "Windows Developer Mode required for symlinks.">
- On repeated failure or workaround: auto-add a one-line bullet (<15 words) here.
```

## Anti-Patterns

| Pattern | Why it fails |
|---------|--------------|
| Inline 200-line style guide | Burns context every session. Use a pointer: "See STYLE.md." |
| "Write clean, idiomatic code" | Aspirational, not actionable. Replace with specific constraints. |
| Listing every dependency | The agent can read package.json. List only non-obvious ones (custom forks, version pins). |
| Forbidding things the agent never does | Wastes tokens on impossible scenarios. |
| Updating CLAUDE.md after every session | High churn rots the file. Update on a cadence via `memory-hygiene`. |

## Known Gaps

1. **No multi-root support** — monorepos with per-package conventions need a CLAUDE.md per root.
2. **No drift detection** — nothing flags when CLAUDE.md says "use ruff" but `pyproject.toml` dropped it. Run `memory-hygiene` monthly.
3. **No size budget** — soft cap 200 lines. Past that, factor into pointers.

## See Also

- `memory-bootstrap` — sister procedure for the `memory/` directory
- `memory-hygiene` — maintenance cadence for this file
