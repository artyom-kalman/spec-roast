---
name: spec-roast
description: Review a spec, plan, ADR, or implementation proposal before coding by finding weaknesses, explaining risks, offering decision options, and patching the artifact only after the user decides. Use when the user says "roast this spec", "review this plan with options", "find weaknesses", "spec roast", or wants to discuss a spec before implementation.
---

# Spec Roast

Use this when the user provides a spec, plan, ADR, task list, or proposal and wants critique before coding.

## Workflow

1. Read the artifact fully.
2. Read enough repo context to validate assumptions.
3. Do not edit first.
4. Report weaknesses as decision points.
5. Discuss with the user.
6. Patch the artifact after decisions.
7. Create tasks only after the spec/plan is stable.

## Review Shape

For each point:

```md
## Point N: Short name

Problem:
What is weak, missing, contradictory, or risky.

Why it matters:
Concrete consequence for implementation, tests, product behavior, or future maintenance.

Options:
1. Option A.
2. Option B.
3. Option C.

Recommendation:
The option to choose and why.

Decision needed:
The exact question the user should answer.
```

## Rules

- Be direct, not dramatic.
- Prefer a few high-signal findings over exhaustive nitpicks.
- Separate confirmed facts from assumptions.
- Use file/line references when reviewing repo artifacts.
- If the spec contradicts code, say exactly where.
- If acceptance criteria are vague, rewrite them as testable outcomes.
- If scope is unclear, reduce it to explicit choices.
- Do not implement during roast.
- Do not patch until the user chooses.

## After Decisions

Patch the artifact to:

- remove contradictions
- capture accepted decisions
- add or tighten acceptance criteria
- add missing commands, boundaries, or test strategy when needed
- leave unresolved questions explicit

