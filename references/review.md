# Review before handoff

## Checklist

Journeys
- [ ] Every actor in the frame has at least one journey, including system actors.
- [ ] Every journey ran all branch probes; skipped probes say why.
- [ ] Every `✗` says what the person sees and what the system does.
- [ ] Every data-changing step appears in Ops.

Scope
- [ ] The coverage matrix exists; every journey step lands on a screen.
- [ ] Every screen in the brief serves a journey step, or is flagged to cut or merge.
- [ ] The implied capabilities checklist was run; each item is added, deferred, or marked not needed with a reason.
- [ ] Additions are listed separately from the brief, each with a reason and a suggested release.

Screens
- [ ] Every screen has field, action and state tables.
- [ ] Every badge maps to a listed enum value; every computed number has a formula.
- [ ] Every disabled action has a reason code; every reason code has UI copy.
- [ ] Every destructive action has a consequence confirm or an undo.
- [ ] Feedback messages name the object and the resulting value.

Model
- [ ] Every enum that changes has a state machine with actors, guards and effects.
- [ ] Terminal, timeout, expiry and reversal transitions are present.
- [ ] Every balance is a ledger; corrections are reversals.
- [ ] Uniqueness rules state their scope.
- [ ] Records created under a rule store the rule version.

Contract
- [ ] Every create and decision is idempotent.
- [ ] Every action two actors can take at once has a compare-and-set rule and a 409 shape.
- [ ] Lists, counts and exports share one filter contract.
- [ ] Permission keys exist for every action, including exports and personal-data reveal.
- [ ] Every external dependency has a status, a test, a health check and a failure path in the journeys.
- [ ] Audit covers every mutation; secrets are redacted.

Honesty
- [ ] Every claim carries [Observed], [Decided] or [Proposed].
- [ ] Undecided rules about money, permissions, data loss or end-user impact are open questions with a default.
- [ ] Nothing from a studied reference (features, vocabulary, entity names, visual style) appears in the target unless the user asked for it.

## Anti-patterns

- A table with an "Add" button and an edit modal as the answer to every job.
- A status dropdown that lets people jump to any state.
- An editable balance field.
- "Are you sure?" with no consequences listed.
- Generic toasts ("Success", "Error").
- Only the happy, populated state designed.
- Approve with a server that trusts the disabled button.
- Rules that change past records when edited.
- Secrets shown in plain text, or returned by the API.
- A single confirm in front of an action that affects every user.
- Internal spec codes or rule ids shown to operators.
- Menus and tabs with nothing behind them.
- Sample numbers that do not follow the stated formula.
