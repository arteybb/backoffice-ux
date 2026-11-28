# Domain model and state machines

## Deriving the model from the specs

- Every noun the user acts on is an entity candidate. Merge synonyms; pick one name.
- Every column and field becomes a typed attribute. Record whether it is stored or computed.
- Every badge becomes an enum. Every enum that changes over time becomes a state machine.
- Every counter or balance is either computed from a ledger or a cache of it.
- Every "by whom and when" line becomes audit fields or an event.
- Every list filter implies an index or a query path.
- Every "only one of these may be active" rule is an invariant with a database constraint where possible.

## Entity table

| Entity | Fields (type) | Relationships | Invariants | Notes |
|---|---|---|---|---|

Every mutable entity carries `created_at, created_by, updated_at, updated_by`. Use soft delete (`deleted_at, deleted_by`) when the UI offers restore or history must keep the row. In multi-tenant systems every row carries the tenant id, and every query is scoped by it.

Types: money as fixed-point decimal, never float. Timestamps with time zone; state the display zone. Identifiers shown to people (short codes) are separate from internal ids.

## State machines

Write each one as a diagram and a transition table.

```
needs_review ─approve (guard)─► approved      [terminal]
needs_review ─reject(reason)──► rejected      [terminal]
approved ─reverse(reason)─────► reversed      [terminal]
```

| From | Action | Actor | Guard | To | Effects (same transaction) | Events |
|---|---|---|---|---|---|---|
| needs_review | approve | reviewer | latest check not blocking; CAS | approved | ledger entry, audit, notification handled | `x.approved` |

Rules:
- List every state, including terminal ones and system-driven ones (expired, auto-closed).
- Name the actor for each transition: a role, the system, a scheduler, or an external callback.
- State what happens to dependent objects (reservations released, notifications handled, counts changed).
- Mark transitions the UI never offers but the system needs (timeouts, expiry, reversal).

## Ledgers

Use a ledger for any quantity that people trust: money, points, credit, stock, quota.

- Append-only entries: `id, account, subject_id, delta, balance_before, balance_after, reason (enum), ref_type, ref_id, reverses_entry_id, rule_version_id, idempotency_key, actor, created_at`.
- Unique `idempotency_key` and unique `(ref_type, ref_id, reason)`.
- Corrections are reversal entries linked to the original. An entry is reversed at most once.
- Define whether the balance may go negative, and check it under a row lock.
- The balance is computed from entries; a stored balance is a cache updated in the same transaction.
- Reservations (hold now, settle or release later) are entries too, with a release path on expiry.

## Versioned configuration

- `ConfigDocument {kind, draft, published_version, updated_by, updated_at}` and immutable `ConfigVersion {n, snapshot, changed_groups, effective_at, published_by}`.
- Records created under a rule store the version they used.
- Publishing never rewrites past records. Revert publishes an older snapshot as a new version.

## Invariants checklist

- Exactly-one rules (one owner per account, one active item of a kind).
- Uniqueness per scope (per tenant, per account, global). State the scope explicitly.
- Upper and lower bounds (quota ≥ used, balance ≥ 0).
- Ordering (end after start; no overlapping ranges).
- Immutability after a state (no edits once approved; only reversal).
