---
name: backoffice-ux
description: Design the UX of operational software (back offices, admin consoles, staff and counter tools, review and approval flows, settings, dashboards) beyond plain tables and add-modals, and produce a spec complete enough for another agent to build the backend from it correctly. Covers design principles, interaction patterns, user journeys with failure branches, screen specs with every state, domain model and state machines, and the backend contract each screen implies. Use when designing or reviewing such a UI, writing user journeys or screen specs, turning a UI reference into requirements, or preparing a UI-to-backend handoff.
---

# Backoffice UX

A UI decision is not finished until it names the data and behaviour it needs from the backend. "An Approve button" is incomplete. "Approve moves `pending_review → approved`, is allowed only for role X while the latest check is not `duplicate`, is a compare-and-set that returns 409 with the current state to the loser, takes an idempotency key, writes ledger + audit in one transaction, and marks the related notification handled" is complete.

## Workflow

1. **Frame.** List actors (human roles and system actors), the jobs each does, and the objects they act on. Use the frame table in `references/journeys.md`.
2. **Journeys.** Write every key job as a journey with decision points and failure branches. Run the branch probes in `references/journeys.md` against each one.
3. **Expand.** The brief is a floor, not a ceiling. Build the coverage matrix and run the implied capabilities checklist in `references/scope-expansion.md`. List every addition separately with its reason.
4. **Shape.** For each step, pick the interaction pattern from `references/patterns.md`. Check the result against `references/principles.md`.
5. **Spec screens.** Fill the template in `references/screen-spec.md` for every screen, including the full state matrix.
6. **Model.** Derive entities, enums, state machines and invariants from steps 2 to 5 with `references/domain-and-states.md`.
7. **Contract.** Map every action to its operation, guard, permission, idempotency, concurrency rule, events and audit entry with `references/backend-contract.md`.
8. **Hand off.** Assemble the document with `references/handoff-template.md`.
9. **Review.** Run `references/review.md`. Fix every failed item before handing off.

Small tasks may skip steps. A single screen needs steps 4, 5 and 7. Say which steps you skipped.

## Rules

- Tag every claim. **[Observed]** means seen in a reference or the existing system. **[Decided]** means the user decided it. **[Proposed]** means your default, which needs confirmation. Never present a Proposed rule as Decided.
- When a rule affects money, permissions, data loss, or what the end user sees, and nobody has decided it, list it under open questions with your recommended default. Do not guess silently and do not bury it in prose.
- When studying a reference product, extract patterns and principles only. Do not carry its features, domain vocabulary, entity names or visual style into the target. Cite the reference only as evidence.
- This skill decides structure and behaviour, not looks. Take visual style from the project's design system.
- Write for the agent that builds next. Prefer tables, enums, state diagrams and typed error codes over adjectives.

## References

| File | Read when |
|---|---|
| `references/principles.md` | Shaping or reviewing any screen. 14 principles, each with its backend consequence. |
| `references/patterns.md` | Choosing how a step should look and behave. Catalogue of patterns with anatomy, required states and backend needs. |
| `references/journeys.md` | Framing actors and writing journeys. Notation, template, branch probes. |
| `references/scope-expansion.md` | After the journeys. Coverage matrix and the capabilities a brief usually forgets. |
| `references/screen-spec.md` | Specifying a screen. Field, action and state tables. |
| `references/domain-and-states.md` | Turning specs into entities, state machines, ledgers, versioned config and invariants. |
| `references/backend-contract.md` | Writing the cross-cutting API contract: lists, permissions per row, idempotency, conflicts, errors, realtime, audit. |
| `references/handoff-template.md` | Producing the final document for the backend agent. |
| `references/review.md` | Before handoff. Checklist and anti-patterns. |
