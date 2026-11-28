# Scope expansion

A brief is a floor, not a ceiling. Briefs list the features someone thought of; working software also needs the surfaces those features imply. Find them, propose them, and keep them visibly separate from what the brief asked for.

## Rules

- Treat menus, sitemaps and screen lists in a brief as a starting proposal unless the brief marks them as decided.
- Never drop or rename a decided item. Add beside it.
- Every addition carries a reason that traces to a journey step, a principle, or a probe, and is tagged [Proposed].
- Suggest a release for each addition (same release as the feature that needs it, or later).
- Additions go in their own section of the handoff ("Added beyond the brief") so the owner can accept or cut each one.
- Do not add features the product owner would have to invent a business rule for. List those as open questions instead.

## Coverage matrix

Build this after the journeys. Every row must land on a screen.

| Journey step | Needs (data, action, state) | Screen in brief | Screen added | Why |
|---|---|---|---|---|

A step with no screen in the brief is a gap. Either add a screen or a region on an existing screen, or explain why none is needed.

Run it the other way too: every screen in the brief should serve at least one journey step. A screen nobody reaches is a candidate to cut or to merge.

## Implied capabilities checklist

Ask whether each one applies. Most operational products need most of them.

**Getting started**
- First-run setup checklist that shows what is configured and what is missing, with links to each fix.
- Empty states that teach the first action on every main screen.
- Sample or demo data, if the product is hard to judge empty.

**Awareness**
- Notification inbox with read and handled states, and per-person notification preferences.
- A home screen that lists what needs attention now (waiting items, broken integrations, limits near).
- Notifications to end users about outcomes that affect them.

**Trust and control**
- Activity log per person and per object, with before and after.
- Version history and revert for rules and settings that change outcomes.
- Impact preview before destructive actions; restore for soft-deleted items.
- Approval for actions above a threshold, if money or access is involved.

**People and access**
- Invite, accept, suspend and remove people; roles and permissions; the "permission revoked" state.
- Own profile, password or sign-in methods, active sessions, sign out everywhere.

**Integrations**
- Health page for every external dependency, with test, re-check and the last error.
- Usage and quota meters for anything metered, with warnings before the limit.

**Data**
- Search and filters on every list that grows; export with the same filters.
- Personal data handling: masking, reveal with audit, consent records, requests to access or delete data.
- Import, if the customer arrives with existing records.

**Account and plan**
- Current plan, usage against limits, upgrade path, billing history.

**Failure and support**
- Error, maintenance and offline pages; a way to reach support from inside the product.
