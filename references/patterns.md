# Pattern catalogue

Each pattern lists when to use it, its anatomy, the states it must have, and what the backend must provide. Pick by the job, not by habit.

| Job | Start with |
|---|---|
| Work through incoming items | Status queue, review screen, bulk triage |
| Act on one object with context | Workspace with context panel, action launcher |
| Change rules or settings | Staged settings, versioned config, live calculator, wizard |
| Remove or disable something | Consequence confirm, guarded toggle, soft delete |
| Connect an external system | Integration card, setup wizard |
| Share work between people | Claim and hand-over, invite and accept |
| Monitor | Exception surfacing, dashboard with periods |

## Work queues

### Status queue
- **Use when** items arrive and must move through states.
- **Anatomy.** Bucket tabs with counts, facet chips with counts (reason, type), search, date range, a list with the age of each item, and row click opening the item.
- **States.** Empty per bucket ("nothing waiting"), filtered empty with "clear filters", loading, error with retry.
- **Backend.** Bucket mapping, facet counts honouring filters, sort by age, realtime count updates.

### Review screen (claimed vs evidence)
- **Use when** a person confirms or rejects something a customer or system submitted.
- **Anatomy.** Verdict banner, claimed column, evidence column, computed differences, evidence viewer, re-check, decision buttons, required reason on reject, optional note on approve.
- **States.** No evidence yet, check running, check failed (by code), check provider down, already decided by someone else, read-only for viewers.
- **Backend.** Result-code enum, append-only check attempts, guard per code (which codes block approval), compare-and-set decision, reason-code catalogue, effects in one transaction.

### Bulk triage
- **Use when** many similar items get the same decision.
- **Anatomy.** Row checkboxes, a selection bar with the count and actions, risky rows locked out of bulk with a reason, a per-item result summary after the action.
- **Backend.** Bulk endpoint returning per-item success or error, re-checking locks on the server, one audit entry per item.

## Working on one object

### Workspace with context panel
- **Use when** an operator handles one object for a while (a customer, an order, a case).
- **Anatomy.** Main pane for the work, side panel with summaries in collapsible sections, header with identity and key flags, inner tabs for history. Optionally several objects open as tabs.
- **Backend.** Context endpoint with precomputed summaries; tab endpoints paginated separately.

### Action launcher
- **Use when** one object supports several distinct operations.
- **Anatomy.** After selecting the object, a set of action cards, each opening a task-specific form instead of one generic edit modal.
- **Backend.** One endpoint per operation sharing the same ledger or state rules; `allowed_actions` decides which cards show.

### Inline edit and inline toggle
- **Use when** a single field or flag changes often.
- **Anatomy.** Pencil to edit in place with confirm and cancel; toggles in the row; a tooltip on a blocked toggle.
- **Backend.** PATCH per field with typed guard errors; derived display states (expired, limit reached) returned with the row.

## Rules and settings

### Staged settings with sticky save bar
- **Use when** a settings page has many related fields.
- **Anatomy.** Edits staged locally, sticky bar with the change count, Save disabled while invalid, leave guard, section markers on sections with errors.
- **Backend.** PUT of the whole aggregate with a version, field and group errors in the response.

### Versioned config (draft, preview, publish, revert)
- **Use when** settings change outcomes for end users or money.
- **Anatomy.** "Unpublished changes" badge, last edited by and when, preview, publish confirm with version, changed groups and effective time, revert to an earlier version.
- **Backend.** Draft document, immutable versions, diff by group, scheduled `effective_at`, cache purge or push job on publish, version stamped on records created under it.

### Live calculator
- **Use when** a rule turns inputs into amounts (fees, discounts, limits, prices).
- **Anatomy.** A sample input beside the form and the computed outputs with a one-line explanation of the formula.
- **Backend.** The same pure function for preview and production, or a preview endpoint.

### Sectioned long form
- **Use when** a form has more than about eight fields.
- **Anatomy.** Collapsible groups, each with a completion check and a one-line summary when collapsed, "expand all / collapse all", presets that fill defaults.
- **Backend.** Validation results per group; publish blocked while any required group is invalid.

### Setup wizard
- **Use when** a setup spans external steps or several dependent choices.
- **Anatomy.** Numbered steps, validation against the external system before moving on, the option to save a half-done setup, a progress checklist for async work, retry from the failed step.
- **Backend.** Setup status including partial states, async job resource with progress events, idempotency on the external identifier.

## Removing and disabling

### Consequence confirm
- **Use when** an action loses data, affects other people, or cannot be undone.
- **Anatomy.** Title naming the object, list of consequences with numbers, type-to-confirm for the highest-blast actions, destructive button styled as such.
- **Backend.** Impact-preview endpoint, soft delete with restore window where possible, idempotent delete.

### Undo
- **Use when** the action is low-risk and frequent.
- **Anatomy.** Act immediately, show a toast with Undo for a few seconds.
- **Backend.** Either a delayed commit or a compensating operation; for ledgers, undo is a reversal entry.

## Integrations

### Integration card
- **Use when** the product depends on an external service or credential.
- **Anatomy.** Status chip, last checked time, masked secret with reveal rules, test connection, re-check, edit credentials (validated before save, old values kept on failure), dependency warnings elsewhere linking here.
- **Backend.** Status enum, health-check job, test endpoint, encrypted write-only secrets, events on status change.

## Sharing work

### Claim and hand-over
- **Use when** several operators could take the same item.
- **Anatomy.** Claim button on unowned items, owner shown on owned ones, take-over with a reason, transfer with an optional note, invite a helper who accepts or declines, wait-time colour bands.
- **Backend.** Compare-and-set claim, participant records with status, events for each change, hooks when an owner loses access.

### Invite and accept
- **Use when** adding people to an account or a team.
- **Anatomy.** Invite by address, pending list with resend and copy link, expiry, an expired-link page that says who to contact.
- **Backend.** Invite token with expiry and status, role at invite time, rate limits.

## Monitoring

### Exception surfacing
- **Use when** a long list hides a few items needing attention.
- **Anatomy.** A summary alert at the top ("2 need attention"), the affected rows marked, an inline reason on each row.
- **Backend.** Computed health per item (staleness, error codes, thresholds).

### Dashboard with periods
- **Use when** showing performance over time.
- **Anatomy.** A KPI block with its own period and delta, chart cards each with their own period, automatic bucketing (days for short ranges, weeks for long ones), rankings, a "last updated" time.
- **Backend.** Daily aggregates plus live counters, bucket parameter, ranking queries.

## Lists in general
- Filters as removable chips, one date-range control everywhere with whole-day bounds, totals shown ("50 of 159"), export with the same filters, names linking to the object, a standard empty state, and frozen key columns on wide tables.
