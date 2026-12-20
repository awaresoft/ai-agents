---
name: dox-code-review
description: "Overlay on Claude Code's built-in /code-review: runs the built-in review first, then adds the dox checklist (severity levels, microservices, DDD, event-driven). Use when the user types /dox-code-review or names this skill. Never rename this skill to code-review: a user skill with that name shadows the built-in."
argument-hint: "[low|medium|high|xhigh] [target] [built-in flags]"
---

# dox Code Review (overlay on /code-review)

Arguments: `$ARGUMENTS`

## Step 1: built-in review

Call the `Skill` tool with `skill: "code-review"` and `args: "$ARGUMENTS"` (empty args: `high`).
Follow the built-in instructions to the end, including its own output format.
It covers correctness bugs and CLAUDE.md / REVIEW.md rules. Do not repeat that work.

No built-in `code-review` on this platform (Codex, OpenCode)? Skip to Step 2 and run the Fallback workflow first.

## Step 2: dox checklist

Re-read the same diff. Apply only the checklists below whose trigger the diff hits.
Report only what Step 1 did not already report. Same issue, same location = duplicate, drop it.

Output, after the built-in result, one section:

```
## dox checklist
<severity> path:line: problem. fix.
```

Nothing new: write `## dox checklist: no extra findings` plus which checklists applied.

## Severity

- **Blocker**: incorrect behavior, security issue, data loss, broken build.
- **High**: likely regression, major correctness gap, missing critical tests.
- **Medium**: edge case, performance risk, unclear behavior, maintainability risk.
- **Low**: minor cleanup, style, optional improvement.

## Noise policy

Report only findings you would defend in person. Max 3 Low; drop the rest.
One Blocker buried under 20 nitpicks is a failed review.

## Microservices checklist

Apply ONLY if the diff touches service boundaries.

- **Service boundaries**: no cross-domain leakage; owns its data and rules.
- **Contracts**: API/event schemas versioned and backward compatible.
- **Resilience**: retries with jitter, circuit breakers, timeouts, bulkheads.
- **Data ownership**: no direct DB access across services.
- **Operational**: health checks, graceful shutdown, config via env.

## DDD checklist

Apply ONLY if the diff touches the domain model.

- **Ubiquitous language**: names match domain terms.
- **Aggregates**: invariants enforced inside aggregate boundaries.
- **Domain events**: emitted from domain layer, not adapters.
- **Application layer**: orchestrates use cases; no domain leakage to controllers.
- **Anti-corruption**: external models mapped, not reused directly.

## Event-driven checklist

Apply ONLY if the diff touches message handlers.

- **Idempotency**: handlers safe to retry; dedupe strategy exists.
- **Ordering**: explicit handling for out-of-order events.
- **Delivery**: at-least-once assumed; no reliance on exactly-once.
- **Schema**: event versioning and evolution plan.
- **Failure paths**: dead-letter strategy and observability for poison events.

## Fallback workflow (no built-in)

1. Read the change scope; mark risk hotspots (auth, payments, data writes, public APIs).
2. Review logic paths and error handling before style.
3. Validate API contracts and backward compatibility.
4. Inspect data integrity, migrations, transaction boundaries.
5. Check tests: edge cases, negative paths, integrations.
6. Findings first by severity with file refs, then open questions, then a short change summary.
