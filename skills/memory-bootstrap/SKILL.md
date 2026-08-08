---
name: memory-bootstrap
description: Seed a project's memory/ directory from scratch using a scan-propose-approve-write pipeline. Use when starting work on a new or unfamiliar repo, when memory/ is empty, or when the user asks to initialize agent memory.
---

# Memory Bootstrap

Takes a project the agent has never worked on and produces a populated `memory/` directory with the four canonical types: **user, project, feedback, reference**.

The failure mode this prevents: agents that only write memory reactively (after a correction) end up with sparse, incident-driven memory. Bootstrap front-loads the durable signal that already exists in the codebase, the docs, and recent commit messages.

If `memory/MEMORY.md` already exists, stop and use `memory-hygiene` instead — bootstrap overwrites.

## Architecture

```
Phase 1: SCAN → Phase 2: PROPOSE → Phase 3: APPROVE → Phase 4: WRITE
```

## Phase 1 — Scan

Do not write anything. Report findings only.

Read in this order:

1. `README.md`, `CONTRIBUTING.md`, `ARCHITECTURE.md` (any top-level docs)
2. `package.json` / `pyproject.toml` / `Cargo.toml` — declared scripts, deps, version
3. `CLAUDE.md` / `AGENTS.md` / `.cursorrules` — existing agent instructions
4. Last 20 commit messages — recurring keywords, contributors, themes
5. Top-level directory structure, three levels deep, file counts per dir

Output four sections:

- **USER SIGNAL** — what does the codebase imply about the user/team's expertise, role, and priorities?
- **PROJECT SIGNAL** — what is being built, for whom, by when, with what constraints?
- **WORKFLOW SIGNAL** — how do they build, test, deploy, review?
- **REFERENCE SIGNAL** — what external systems, dashboards, or services are referenced?

## Phase 2 — Propose

Propose memory entries typed as:

- `user` — role, expertise, preferences, knowledge gaps
- `project` — what's being built, why, deadlines, stakeholders
- `feedback` — coding/review patterns observed (only if implied by docs/commits, never invented)
- `reference` — external systems and where to look for information

Apply this filter:

- Would this change how I respond to a future prompt in this project? (must be yes)
- Is it inferrable from the code/git/docs alone? (if yes, don't save — re-derive at use time)
- Is it durable for weeks, not days? (if no, don't save)

Output per candidate:

```
[TYPE] | [PROPOSED FILENAME] | [ONE-LINE DESCRIPTION] | [BODY 2-5 LINES]
```

Aim for 3–6 entries total. Sparse is correct.

## Phase 3 — Approval Gate

The user reviews each candidate. Reject any that:

- Restate code that can be re-read ("uses React + TypeScript" is not memory-worthy)
- Are specific to a single in-flight task (belongs in a task list, not memory)
- Speculate beyond what the scan actually showed

## Phase 4 — Write

For each APPROVED candidate only:

1. Create `memory/<filename>.md`:

```markdown
---
name: <memory name>
description: <one-line description>
type: <user|project|feedback|reference>
---

<body — for feedback/project, structure as: rule/fact, then **Why:** and **How to apply:** lines>
```

2. Append one line to `memory/MEMORY.md` under the matching `##` section:

```
- [Title](filename.md) — short hook under 150 chars
```

3. Output a confirmation table: `FILE | TYPE | LINES | INDEX UPDATED?`

Write nothing beyond what was approved.

## Skeleton Fallback

If the scan returns nothing usable (truly empty repo), still create:

```
memory/
  MEMORY.md            # index, four ## sections, empty
  user_profile.md      # "No user profile captured yet"
  project_overview.md  # "Bootstrap incomplete — re-run after first work session"
```

A skeleton beats an empty directory because it tells future-you the system is initialized.

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| Scan-then-propose | Most agents over-write at bootstrap; the split forces filter discipline |
| Cap at 3–6 entries | Sparse memory has higher signal-to-noise; hygiene handles growth |
| Human gate before write | One bad entry persists across every future session — cost asymmetry justifies friction |

## Known Gaps

1. **Multi-language repos** — Phase 1 reads top-level only; polyglot repos hide signal in subdir docs.
2. **Private context** — cannot read Slack, Linear, or internal wikis. Seed those manually as `reference`.
3. **No re-bootstrap guard beyond the MEMORY.md check** — verify before running on an active project.

## See Also

- `memory-hygiene` — maintenance after bootstrap
- `claude-md-bootstrap` — instruction file, same philosophy
