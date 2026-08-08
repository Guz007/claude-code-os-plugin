---
description: Adversarial security audit of a codebase or PR, with mandatory exploit narratives
argument-hint: [repo path or PR number]
allowed-tools: Read, Grep, Glob, Bash(git *), Bash(gh pr view *), Bash(gh pr diff *)
---

Perform a security review of: $1

Operate in adversarial mode:

- Think like an attacker, not a reviewer.
- Assume the attacker has read the source.
- Prefer chains over single bugs (auth bypass + IDOR beats "missing CSRF token").
- Every finding must include an exploit narrative. If you cannot write one, drop the finding.
- Out of scope: code style, performance, naming. Security only.

**Scope disclaimer to include in the report:** this is a developer-grade review, not a SOC 2 audit, penetration test, or substitute for a security firm. Output is a triage list, not a certification.

## Phase 1 — Attack Surface Enumeration

List every entry point an external actor can reach:

- HTTP routes (handlers, middleware order, auth requirements per route)
- WebSocket / SSE endpoints
- Message queue consumers
- File upload paths, deserialization points
- CLI flags exposed via setuid/sudo wrappers
- Webhook receivers (is the signature verified?)
- Public object stores
- OAuth callback URLs

Output a numbered list with `file:line` references.

## Phase 2 — Taint Analysis

For each entry point, trace user-controlled input: where it lands, where it flows (db query, shell exec, file path, eval, deserialize, HTML render, redirect target), whether it is validated/sanitized/escaped at each sink, and whether failed validation fails closed or open.

Output a table: `[ENTRY POINT] → [SINK] → [SANITIZATION] → [VERDICT: SAFE | SUSPECT | EXPLOITABLE]`

## Phase 3 — Exploit Narratives

For each EXPLOITABLE row, write 3–5 steps:

1. Attacker sends `<specific payload>` to `<endpoint>`
2. Code path: `file:line` → `file:line` → `file:line`
3. Result: concrete impact (RCE, data exfil, privilege escalation, account takeover)
4. Severity: CRITICAL | HIGH | MEDIUM | LOW
5. Fix: a specific code change, not "validate input"

## Phase 4 — Secondary Checks

Scan for, even outside the entry-point trace: hardcoded secrets; weak crypto (MD5, SHA1, ECB, custom crypto); auth state in client-controlled data without server verification; missing rate limits on auth/password-reset/MFA; IDOR in URL params and API IDs; ORM mass-assignment (whitelist vs blacklist); SSRF (server-side fetch of a user-supplied URL without an allow-list).

## Phase 5 — Report

```
# Security Review — <date>
Target: <repo>, commit <sha>

## Summary
- <N> CRITICAL, <N> HIGH, <N> MEDIUM, <N> LOW
- Highest-risk path: <one line>

## Findings
### [SEV] <one-line title>
Location: <file:line>
Exploit narrative: <3-5 steps>
Recommended fix: <specific>
Verification: <how to confirm the fix works>

## Out of Scope but Worth Noting
<flagged items with no writable narrative — logged, not actionable>
```

Do not propose architectural rewrites. Recommend the minimal change that closes the exploit path.

## Suppress These False Positives

| Pattern | Why not a finding |
|---------|-------------------|
| `eval` in build/test scripts | Build-time, not user-reachable |
| `dangerouslySetInnerHTML` of a compile-time constant | No user input |
| Open redirect to a whitelisted internal path | Not phishing-exploitable |
| Missing CSRF on a JSON-only API with proper SameSite cookies | Mitigated; flag only if cookies are weak |
| "Hardcoded secret" that is a public key | Public keys are public. Flag private keys and signing secrets only. |

Surface these only if the user asks for low-confidence findings.

**Known limits, state them in the report:** static only (misses timing races, runtime type confusion); no dependency CVE scan (pair with `npm audit` / `pip-audit`); no infrastructure review (IAM, buckets, RBAC); no business-logic abuse (coupon races, double-spend). Exploit narratives can be confidently wrong — triage before treating as truth.
