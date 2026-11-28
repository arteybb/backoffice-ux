# Framing and journeys

## Frame

Fill this before any screen work.

| Actor | Kind | Jobs | How often | Where and on what device |
|---|---|---|---|---|
| e.g. Owner | human role | approves exceptions, sets rules | daily | desk, laptop |
| e.g. Staff | human role | serves customers at the counter | every few minutes | standing, phone |
| e.g. Customer | end user | submits requests, checks status | weekly | phone |
| e.g. Verification service | system actor | checks submitted evidence | per request | n/a |
| e.g. Scheduler | system actor | expires, recomputes, reminds | on schedule | n/a |

Then list the objects each job touches and who owns each object.

## Notation

- `→` screen or state change
- `◆` decision point
- `✗` failure or edge branch
- **Ops** the backend operations the journey needs

## Template

```
### J<n>. <actor> <job>  [release: v1 | later]
Trigger: what starts it (user action, notification, schedule, external event).
Preconditions: what must already be true.
1. <step> → <screen/state>
   ◆ <decision>: <option A> → … / <option B> → …
   ✗ <failure>: <what the user sees> · <what the system does>
2. …
End states: every way the journey can end, with the resulting object states.
Notifies: who learns about the outcome, through which channel.
Ops: <operation> {inputs} → effect · guard · idempotency · events
```

Every step that changes data must appear in Ops. Every `✗` must say both what the person sees and what the system does.

## Branch probes

Ask each question of every journey. Write a `✗` line for each that applies, or note why it doesn't.

1. Empty or invalid input.
2. The object is not found, or belongs to another account or tenant.
3. A duplicate already exists (same reference, same person, same evidence).
4. The object is in the wrong state by the time the action arrives.
5. Another person or the system acts on the same object at the same moment.
6. The actor's permission changes or is revoked mid-flow.
7. An external dependency is down, slow, rate-limited or out of quota.
8. A step succeeds partly (some items succeed, some fail; money moved but the follow-up failed).
9. The same request arrives twice (double tap, retry, network replay).
10. Nothing happens for too long (stuck, timeout, abandoned). Who notices and when.
11. Someone needs to undo or reverse it afterwards, including after the result was used.
12. Something expires (link, token, reservation, offer).
13. The device is offline or the connection is weak.
14. The affected party needs to be told the outcome.
15. A limit is reached (quota, stock, daily cap, plan limit).
16. Abuse: farming, self-dealing, multiple accounts, replay of old evidence.
17. Personal data: what is masked, who may reveal it, what consent covers it.

## Worked example (generic)

```
### J1. Reviewer decides a submitted expense claim  [v1]
Trigger: notification "claim waiting" with "Open".
Preconditions: claim status needs_review; reviewer has review permission.
1. Open from notification → review screen (claimed vs receipt, verdict banner).
   ◆ Banner code:
     duplicate → Approve disabled, reason shown; only Reject.
     amount_mismatch → difference shown; Approve at receipt amount or Reject.
   ✗ Check service down → banner "check unavailable", Re-check offered later.
2. Approve → status approved, payout ledger entry, notification handled.
   ✗ Another reviewer decided first → 409; screen reloads read-only with their decision.
3. Reject → reason code required → status rejected → claimant notified with reason.
End states: approved, rejected.
Notifies: claimant (outcome), reviewers (item leaves queue).
Ops:
  POST /claims/{id}/approve {amount?, note?} · CAS needs_review · Idempotency-Key · events claim.approved
  POST /claims/{id}/reject {reason_code, text} · CAS needs_review · events claim.rejected
  POST /claims/{id}/recheck · creates a check attempt
```
