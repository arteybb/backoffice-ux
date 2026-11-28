# Handoff document template

Copy this skeleton. Keep the section order so a backend agent can find things.

```
# <Product>: backoffice UX spec and backend contract

Audience: the agent that designs and builds the backend.
Tags: [Observed] seen in a reference or existing system · [Decided] user decision · [Proposed] default needing confirmation.
Sources: links to reference studies, if any (evidence only).

## 0. Decisions already made
Bullet list of [Decided] items the backend must not reopen.

## 1. Actors and jobs
The frame table from journeys.md.

## 2. Principles applied
Which principles from principles.md shape this product, each with the concrete choice it drove.

## 3. Journeys
J1..Jn in the journeys.md template, each tagged with its release.

## 3a. Added beyond the brief
Coverage matrix from scope-expansion.md, then a table:
| Addition | Reason (journey step, principle or probe) | Suggested release | Status: proposed / accepted / cut |

## 4. Screens
S1..Sn in the screen-spec.md format, with field, action and state tables.

## 5. Domain model
Entity table, state machines with transition tables, ledgers, versioned configuration, invariants.

## 6. Backend contract
The cross-cutting rules from backend-contract.md as they apply here, then a per-area table:
| Area | Operations | Permission keys | Realtime / jobs / notifications | Audit / concurrency |

## 7. Open questions
Numbered. Each: the question, why it matters (money, permissions, data loss, end-user impact), the recommended default.

## 8. Out of scope
What this document deliberately does not decide (visual design, later modules).
```
