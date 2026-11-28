# Principles

Each principle has a rule, the shape it takes in the UI, what the backend must provide, and the smell that shows it is being broken.

## P1. Queues, not tables
- **Rule.** Where staff must act, show a queue split by state, not one table with a status column.
- **UI.** Tabs or segments per bucket, each with a live count. Work flows left to right (to do → in progress → done/history). Counts follow the active filters.
- **Backend.** Statuses grouped into buckets. A counts endpoint that accepts the same filters as the list. Counts pushed or cheaply polled.
- **Smell.** A status dropdown filter on a list that people work through every day.

## P2. Work comes to the operator
- **Rule.** A new item that needs action reaches the people who can act on it, and opens straight onto that item.
- **UI.** Toast or bell entry with a call to action that opens the item itself (often a modal over the current page). "Read" and "handled" are separate. A notification stays live until the underlying item is dealt with. Bursts are grouped. The item already open does not notify.
- **Backend.** Notification with `type, category, severity, entity_type, entity_id, payload`. Per-recipient `read_at`. `handled` derived from the target's state. Fan-out only to recipients whose permissions allow the action. A realtime channel.
- **Smell.** Operators refresh a list to find new work.

## P3. Decide on one screen
- **Rule.** A review decision shows what was claimed next to the evidence, with the machine's verdict on top.
- **UI.** Two columns at equal height (claimed vs evidence), a verdict banner driven by a result code, zoomable evidence, a re-check action, and the decision buttons. A computed difference ("claimed 1,000, evidence 900, short by 100") instead of leaving the comparison to the eye.
- **Backend.** Claimed data and extracted evidence stored as separate structured records. Every automated check stored as an append-only attempt with a result code and raw response. The same result code drives the banner and the server-side guard on the decision.
- **Smell.** The reviewer opens two pages or does arithmetic in their head.

## P4. Show the next correct action, explain the blocked ones
- **Rule.** Offer only the actions valid for the current state and viewer. When an action is unavailable, say why in place.
- **UI.** One primary action per state instead of a status dropdown. Disabled controls carry a tooltip or a replacement bar with the reason and, where possible, the fix.
- **Backend.** Every entity response carries `allowed_actions` and `blocked_reasons: [{action, code}]`, computed on the server. The client never re-implements policy. Disabled buttons are hints; the server re-checks.
- **Smell.** Frontend code with role and status conditionals that mirror backend rules.

## P5. Context beside the work
- **Rule.** While acting on an object, the operator sees its relevant context without navigating away.
- **UI.** A side panel or summary strip with balances, recent activity, open items and flags, using collapsible sections whose header shows a one-line summary.
- **Backend.** One context endpoint returning precomputed summaries for the panel.
- **Smell.** "Open in new tab to check" as part of a routine task.

## P6. The timeline is the audit
- **Rule.** Lifecycle events appear inline in the object's timeline, and history is built from them.
- **UI.** System lines ("A accepted", "B reassigned to C", "closed: reason") interleaved with user content. An audit strip in detail views showing creator, editor, approver and field diffs.
- **Backend.** Typed lifecycle events (`event_type, actor, payload, created_at`), not text. A timeline query merging events, content and notes.
- **Smell.** History is a free-text "remarks" field.

## P7. Money and counters are ledgers, never fields
- **Rule.** Any balance (money, points, credit, stock, quota) changes only through ledger entries. Corrections are compensating entries.
- **UI.** Entry detail shows balance before and after, source, reference and status. A reversed entry stays visible, marked reversed, linked to its reversal.
- **Backend.** Append-only entries with idempotency key, before/after balances, reference to the cause, and `reverses_entry_id`. See `domain-and-states.md`.
- **Smell.** An "edit balance" input.

## P8. Rules change through draft, preview, publish
- **Rule.** Configuration that changes outcomes for end users is drafted, previewed and published as a new version, and never applies retroactively.
- **UI.** "Unpublished changes" badge, save draft, preview, publish. The publish confirm shows version n → n+1, the changed groups and the effective time. A live calculator beside rule forms. Long forms split into collapsible groups, each with a completion check and a one-line summary when collapsed.
- **Backend.** Draft plus immutable published versions, field-group diff, `effective_at`. Records created under a rule store the rule version. One calculation function shared by preview and production, or a preview endpoint.
- **Smell.** Saving a rule silently changes what existing records mean.

## P9. Stage edits, save once; one click for small changes
- **Rule.** Multi-field settings are staged and saved together. Single toggles act immediately.
- **UI.** A sticky bar "N unsaved changes · Cancel · Save" that appears only when dirty, a save button disabled while incomplete, and a guard when leaving with unsaved changes. Inline toggles with a reason tooltip when blocked.
- **Backend.** A PUT validating the whole aggregate with a version or ETag. Small PATCH endpoints returning typed guard errors.
- **Smell.** A modal per field, or a toggle that fails with a generic error.

## P10. Destructive actions show their consequences
- **Rule.** Before an action that loses data or affects others, show the impact in numbers.
- **UI.** A consequence list ("3 open items will close", "used by 120 records"). Type-to-confirm for high-blast actions. Undo instead of confirm for low-risk ones. Soft delete with a stated restore window.
- **Backend.** An impact-preview endpoint returning counts. Soft delete and restore. Idempotent mutations.
- **Smell.** "Are you sure?" with no information.

## P11. Integrations show health and point to the fix
- **Rule.** Every external dependency has a visible status, and anything that depends on it says so and links to where it is fixed.
- **UI.** Status chip (connected, credentials invalid, pending setup, quota low, error), "test connection", "re-check", the ability to save a half-finished setup, a summary alert for broken items, masked secrets.
- **Backend.** Integration status with `last_checked_at` and `last_error_code`, a test endpoint, a scheduled health check emitting events, write-only encrypted secrets returning only the last 4 characters, and cross-setting validation that returns a `fix_url`.
- **Smell.** A feature silently fails because a credential expired.

## P12. Concurrency is designed, not discovered
- **Rule.** For every action two people or a person and the system can take at once, define who wins and what the loser sees.
- **UI.** The loser gets a clear message and fresh data, never a silent overwrite. Limits that change underneath an editor are re-checked on save.
- **Backend.** Compare-and-set on decisions (`WHERE status = :expected`), 409 with the current state, versions on configuration, idempotency keys on creates and decisions.
- **Smell.** "Last write wins" by accident.

## P13. Every state is drawn
- **Rule.** Each screen specifies empty, loading, error, no permission, permission revoked mid-session, read-only, stale and dependency-down states.
- **UI.** See the state matrix in `screen-spec.md`.
- **Backend.** A typed error taxonomy and realtime events for permission or connection changes.
- **Smell.** Only the populated happy state exists.

## P14. Fit the device and the moment
- **Rule.** Design each task for where it happens. A counter or field task on a phone needs big targets, few taps, and safe retries on a weak connection.
- **UI.** Flows of three taps or fewer for frequent tasks, results that show the new value at once, and a clear retry.
- **Backend.** One idempotent call per frequent task that returns everything the next screen needs. Single-use, short-lived tokens for anything scanned.
- **Smell.** A desktop table squeezed onto a phone.
