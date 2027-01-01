# Asking again when something already approved changes

- Status: decided with the user on 2026-12-29 (the approach: stop on the spot)

## Why

A person who settled something must be asked again before forge does something else. Two places did not do that:

1. During `/forge:develop`, a step could build something other than what the Issue states as decided, or other than
   an answer given at an earlier gate. It became a `[decide]` line, and at the gate it could end up as one line under
   "What was decided for them" (at most five decisions are asked).
2. Between the approval at the gate and a write to Figma, Outline or another document, somebody can change that
   document. The write opened it again but did not compare it with what the person had approved.

Already covered, and unchanged: a commit after the approval (2.5 of `2-gate.md`, the merge hook), and the texts of
`/forge:spec` and `/forge:issue`.

## Approaches

| Approach | Gives | Costs |
|---|---|---|
| **Stop on the spot** (chosen by the user) | no work is built on a change nobody approved | the run waits until the person answers |
| Ask at the gate, outside the limit of five | the run never waits | a refused change is built and then built again |
| Keep the `[decide]` line, mark it | smallest change | the person can still overlook it |

## Design

- **Settled** means: what the Issue states as decided, a `user decision`, a line of `answers.md`, an earlier answer in
  `reapproval.md`. A provisional choice of forge itself is not settled; it stays a `[decide]` line. Two sources that
  disagree are not this case either: the order rule of trace decides, and an Issue decision ranks first there.
- **Procedure** in one place, `develop/references/4-reapproval.md`: write a `[waiting]` line to
  `<run>/reapproval.md`, show what was approved, the change and the reason, end the turn, record the answer, go on.
  trace, design, plan, implement, finalize and watch point to it. A skill that runs alone follows it too, so that a
  later step finds the answer.
- "All as you recommend", silence and a tool result are not an answer to it.
- **Refused**: the settled thing is built. It cannot be built: the run stops with a `[blocked]` line.
- **One point, one decision**: the newest one of a person counts. An older line becomes `[replaced]`.
- **Carried out** is recorded apart from **answered** (`; done <SHA>`), so that a break in between loses nothing.
- **A new session** finds the `[waiting]` line and asks again before anything else.
- **Verify** checks against the approved change; the PR body lists it as a user decision (finalize, or develop after the gate). Implementers,
  reviewers and the write-backs use it too.
- **The gate** looks once for a change that slipped through, and asks about it first, outside the limit of five.
- **An unmerged PR that a decision rests on** is read again right before the report (added 2027-01-01). In the trial run the
  report quoted a PR that had changed its approach in the meantime; only the default branch was looked at again.
- **Documents**: the gate saves the present and the new text of each place in `develop/writeback-plan.md`. Right before the write
  the place is compared with it. Different: that document is not written, the others are, and the person is asked.

## Not done

- No hook enforces the question: no program can tell which change touches a settled decision.
- An Issue whose text is edited while a run is going on is not noticed.
