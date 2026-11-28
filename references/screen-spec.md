# Screen spec

One block per screen. Modals and drawers that carry their own decisions get their own block.

```
### S<n>. <screen name>
Purpose: the job this screen serves (link the journey).
Who: roles that can open it; what each can do here.
Pattern: from patterns.md.
Layout: regions and what lives in each.
Entry points: where users come from (nav, notification, link, scan).
```

## Fields

| Field | Type | Format and example | Source | Editable by | Validation |
|---|---|---|---|---|---|
| amount | money | `1,250.00` | stored | owner | > 0, ≤ limit |
| remaining | money | `250.00` | computed: limit − used | none | n/a |
| status | enum | badge "Needs review" | stored | system | n/a |

Rules:
- Every badge is an enum value; list all values.
- Every number shown is either stored or computed; if computed, give the formula.
- Masked values state the mask and who may reveal them.
- Dates state the format and time zone.

## Actions

| Action | Visible when | Enabled when (else reason code) | Effect | Confirm | Feedback | Operation |
|---|---|---|---|---|---|---|
| Approve | status = needs_review | latest check ≠ duplicate (`DUPLICATE_EVIDENCE`) | needs_review → approved; ledger +amount | none | toast "Approved 1,250.00 for A" | `POST /x/{id}/approve` |

Rules:
- Feedback names what happened and the resulting value. No bare "Success".
- Every destructive action has a consequence confirm or an undo.

## State matrix

Mark each state Drawn, Not needed (with reason), or Missing.

| State | What the user sees | What triggers it |
|---|---|---|
| First use (nothing ever created) | | |
| Empty (filtered or bucket) | | |
| Loading | | |
| Partial load (some sections failed) | | |
| Error with retry | | |
| No permission | | |
| Permission revoked mid-session | | |
| Read-only (viewer, closed object, locked) | | |
| Stale data (with last-updated time) | | |
| Dependency disconnected or degraded | | |
| Long content and overflow | | |
| Many items and pagination | | |
| Offline or weak connection | | |
| Saving | | |
| Save failed | | |
| Conflict (changed by someone else) | | |
| Limit reached (quota, stock, cap) | | |
