---
name: skill-authoring
description: Package a repeatable workflow into a reusable Claude Code skill, end to end, including a mandatory smoke test. Use when the user wants to create a new skill, convert a repeated prompt into a slash command, or asks how to structure SKILL.md.
---

# Skill Authoring

Converts a one-off "ask the agent to do X" pattern into a stable interface callable by name. The bar: a working skill directory, a passing smoke test, and an index entry. No half-built skills, no "left as an exercise."

## First — Should This Be a Skill?

| Build a skill | Just ask |
|---------------|----------|
| You'll repeat this workflow 5+ times | One-off |
| The workflow has 3+ ordered steps | Single-step |
| Parameters vary per call | No parameters |
| Other people should invoke it | Solo use only |
| Structured output matters | Conversational output is fine |

If the answer is "just ask," stop. Premature skill-creation adds maintenance burden without payoff.

## Layout

```
skills/<skill-name>/
  SKILL.md         # frontmatter (name, description) + the workflow body
  examples/        # optional invocation examples
  validation.md    # what "worked" means, and how to test it
```

The `description` field is what the model matches against to decide whether to load the skill. Write it as trigger conditions, not a summary — "Use when the user asks to X, Y, or Z" beats "A skill for doing X."

## Walkthrough

**Step 1 — Collect inputs.** Skill name (kebab-case), one-line description, parameters (name + type + required?), and the trigger condition.

**Step 2 — Stub SKILL.md.**

```markdown
---
name: <name>
description: <what it does + when to use it>
---

# <name>

<One paragraph: what this does, when it applies.>

## Inputs
<each parameter with an example>

## Steps
1. <first step>
2. <second step>

## Output
<exact format the user receives>

## Failure Modes
<known failures and recovery>
```

**Step 3 — Fill in the steps.** Ask the user: "Walk me through this workflow as if you were doing it manually. List the actual commands or actions, in order." Capture verbatim. Do not paraphrase — exact commands matter.

**Step 4 — Define output.** Ask: "What should the user see at the end? Paste an ideal output, or describe the format."

**Step 5 — Identify failure modes.** Ask: "What are 2–3 ways this typically fails when you do it manually?" Capture each with its recovery action.

**Step 6 — Write validation.md.**

```markdown
# Validation for <name>

## Smoke test
Invoke: /<name> <minimal example args>
Expected: <one-line success description>

## Edge case 1
Invoke: /<name> <edge case args>
Expected: <handled gracefully, or a specific error>
```

**Step 7 — Run the smoke test.** If it fails, return to Step 3 and refine before claiming completion. This step is not optional.

**Step 8 — Index it.** Append to the skill index: `- [<name>](<name>/SKILL.md) — <one-line description>`

**Step 9 — Confirm.**

```
SKILL CREATED: <name>
LOCATION: skills/<name>/
SMOKE TEST: PASSED
INVOKE WITH: /<name> <args>
```

If the smoke test failed, report `SKILL DRAFT` with the failing step and reason instead. Never report a skill as created on an unrun or failing test.

## Common Patterns

| Pattern | Example |
|---------|---------|
| Repeatable terminal workflow | `/git-cleanup`, `/release-checklist` |
| File-template generator | `/new-mcp-server`, `/scaffold-route` |
| Audit / report | `/security-review`, `/dependency-freshness` |
| Multi-step orchestration | `/ingest-repo` |
| Personal idiom | `/eod-summary`, `/standup-notes` |

## Anti-Patterns

| Pattern | Why it fails |
|---------|--------------|
| Building on the first run of a workflow | You don't know its shape yet. Build at iteration 5+. |
| Parameters that just pass through to a command | Teach the command instead; the skill adds nothing. |
| SKILL.md over 200 lines | Probably two or three skills. |
| Skipping validation.md | The skill rots silently; no one notices until they need it. |
| Indexing without a description | Future-you searches by description, not name. |

## Known Gaps

1. **No version migration path** — renaming a parameter has no canonical update story; users copy-paste-edit.
2. **No cross-skill composition** — a skill cannot cleanly invoke another; the workaround is embedding the body.
3. **Discovery at scale** — past ~30 skills, a flat index is hard to scan. Group categorically.
