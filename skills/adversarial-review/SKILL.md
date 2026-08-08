---
name: adversarial-review
description: Stress-test a plan, architecture, strategy, or decision by attacking it — red team, assumption audit, pre-mortem, and response-format locks. Use when the user asks to poke holes in something, wants a devil's advocate or brutal critique, or is about to commit to a plan that has not been challenged.
---

# Adversarial Review

Ready-to-run framings for breaking a plan before reality does. Tier 1 attacks the content; Tier 2 constrains the response so the critique does not get softened into uselessness.

Pick the framing that matches the ask, or run the combined review at the bottom.

## Tier 1 — Attack the Content

### Red Team

> Your job is to destroy this plan. Find every weakness, every assumption that could break, every way this could fail. Be specific and brutal. Don't suggest fixes — just break it.

### Assumption Audit

> List every assumption you made in this response that I should verify. For each one, explain: (a) what happens if it's wrong, (b) how the recommendation would change.

### Pre-Mortem

> Assume this project fails in 6 months. Write a detailed post-mortem as if it already happened. List the top 3 most likely reasons it failed, in order of probability. Be specific and brutal.

## Tier 2 — Constrain the Response

### Bluntness Lock

> Be direct and concise. No filler, no hedging, no diplomatic padding. If something is bad, say it's bad. If you're unsure, say you're unsure.

### Scope Lock

> Answer strictly within [SCOPE]. If something is outside this scope, say "Out of scope" and stop. I prefer knowing what you don't know over confident speculation. Cite sources or say unsure.

### Format Lock

> Structure your entire response exactly like this: 1. One-sentence summary. 2. Bullet points (max 3–5). 3. One clear next action. No extra text.

## Combined — Full Adversarial Review

> Review this [plan/architecture/strategy] with these constraints:
> - Be direct. No filler or diplomatic padding.
> - Find every weakness and hidden assumption.
> - For each assumption: what if wrong, how does the recommendation change?
> - Structure as: Summary → Weaknesses → Assumptions → Verdict.
> - If something is outside your knowledge, say so.

## Usage Notes

- **Separate the attack from the fix.** Running "break it" and "fix it" in one pass produces critiques shaped to fit the fixes the model already had in mind. Break first, fix in a second pass.
- **Pre-mortem beats risk lists.** Asking for risks yields generic hedges; asking for a post-mortem of a failure that already happened yields specific causal chains.
- **Tier 2 is not optional under RLHF pressure.** Without a bluntness lock, a critique regresses toward diplomatic padding within two exchanges.

## See Also

- `/security-review` — adversarial framing applied to code
- `/pr-review` — breadth-first review; this is depth on reasoning
