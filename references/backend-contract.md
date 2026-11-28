# Backend contract

Cross-cutting rules every screen relies on. Write them once in the handoff, then reference them per screen.

## Lists
- Request: `q`, repeatable multi-value filters, `from` and `to` as whole days in the display time zone, `sort`, `page`, `page_size` (state the default).
- Response: `{items, total}`.
- `GET …/counts` takes the same filters and returns counts per bucket and per facet.
- `POST …/exports` takes the same filters and returns a job id; the job yields a download link. Exports are permission-gated and audited.

## Per-row authorization
- Every entity in a response carries `allowed_actions: [..]` and `blocked_reasons: [{action, code}]`.
- Permissions are keys (`module.action`). Roles are named sets of keys; per-person overrides are optional. Model keys even when the product has two roles today.
- Management actions on people also compare rank (an actor cannot act on an equal or higher role).

## Idempotency
- `Idempotency-Key` header on every create, decision, scan, transfer, redeem and bulk request.
- The server stores the key with the result and returns the same result on replay.

## Concurrency
- Decisions are compare-and-set: `UPDATE … WHERE id = :id AND status = :expected`.
- The loser gets `409 {code: "STATE_CHANGED", current}`.
- Configuration and settings carry a `version` or ETag; a stale write gets `409 {code: "STALE_VERSION", current}`.
- Limits that can change during an edit (quota, stock) are re-checked inside the write transaction.

## Errors
- Typed codes, never only messages. Start from this set and extend it:
  `VALIDATION {field_errors, group_errors}`, `PERMISSION_DENIED`, `NOT_FOUND`, `STATE_CHANGED`, `STALE_VERSION`, `DUPLICATE`, `LIMIT_REACHED`, `INSUFFICIENT_BALANCE`, `EXPIRED`, `ALREADY_USED`, `DEPENDENCY_UNAVAILABLE`, `INTEGRATION_DISCONNECTED`, `RATE_LIMITED`.
- Each code maps to UI copy in the screen spec.

## Previews and calculations
- Any computed amount shown before commit comes from the same function the commit uses, exposed as `POST …/preview` or shared code.

## Async work
- Long or external work runs as a job resource: `POST` returns `{job_id}`, `GET /jobs/{id}` returns status and progress steps, and completion emits an event.
- Retries use backoff and map failures to result codes.

## Realtime
- One authenticated channel per session (WebSocket or SSE) with a polling fallback.
- Event shape: `{type, entity_type, entity_id, payload, occurred_at}`.
- Typical events: `notification.created`, `<entity>.status_changed`, `counts.changed`, `integration.status_changed`, `permission.revoked`.

## Notifications
- `Notification {type, category, severity, entity_type, entity_id, payload, created_at}`.
- `NotificationRecipient {recipient_id, read_at}`.
- `handled` is derived from the target entity's state.
- Fan-out only to recipients allowed to act. Mute settings are per person.
- End-user messages (email, chat, push) are their own channel with templates and quota accounting.

## Integrations and secrets
- `Integration {kind, status, last_checked_at, last_error_code}`, `POST …/test`, scheduled health checks.
- Secrets encrypted at rest, write-only through the API, returned as the last 4 characters.
- Credential edits are validated against the external system before saving; on failure the old values stay active.

## Personal data
- Masking is applied by the server by role.
- Reveal is a separate endpoint that requires a permission and writes an audit entry.
- Consent is a record with version and timestamp.

## Audit
- One immutable `AuditEvent` per mutation: `actor, module, action, target_type, target_id, summary, reason, before, after, ip, created_at`.
- Queryable by actor and by target. Secrets redacted before storing.
- State retention per class (money, configuration, authentication) and the maximum query window.
