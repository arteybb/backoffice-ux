# backoffice-ux

A Claude Code skill for designing operational software (back offices, admin consoles, staff and counter tools, review and approval flows, settings, dashboards) beyond plain tables and add-modals. It produces a spec complete enough for another agent to build the backend correctly: principles, interaction patterns, user journeys with failure branches, screen specs with every state, domain model and state machines, and the backend contract.

## Install

```sh
git clone https://github.com/arteybb/backoffice-ux ~/.claude/skills/backoffice-ux
```

Claude Code then loads it when a task matches, or run `/backoffice-ux`.

## Layout

- `SKILL.md`: workflow and rules.
- `references/principles.md`: 14 principles, each with its backend consequence.
- `references/patterns.md`: interaction patterns by job.
- `references/journeys.md`: actor framing, journey template, branch probes.
- `references/scope-expansion.md`: coverage matrix and the capabilities a brief usually forgets.
- `references/screen-spec.md`: field, action and state tables.
- `references/domain-and-states.md`: entities, state machines, ledgers, versioned config, invariants.
- `references/backend-contract.md`: lists, per-row permissions, idempotency, conflicts, errors, realtime, audit.
- `references/handoff-template.md`: the document handed to the backend agent.
- `references/review.md`: checklist and anti-patterns.
