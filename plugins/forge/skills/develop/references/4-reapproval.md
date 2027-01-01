# Asking again: something a person settled would change

For every skill of the chain, at any step, also when it runs alone. `<run>` is the run directory.

## 4.1 When

**Settled** is: what the Issue states as decided (a "decided" section, a maintainer's comment that says what will be
done, a completion criterion), a row with `user decision`, a line of `<run>/answers.md`, and an `[approved]` or
`[kept]` line of `<run>/reapproval.md`. On one point only the newest decision of a person counts, wherever it stands;
on the same date, an `[approved]` line wins, because one that was overtaken says `[replaced]`.

**It would change** when the work is about to do something else, do only a part of it, or leave it out, whatever the reason: it
cannot be built that way, the code or the default branch says otherwise, a review comment or a finding asks for it, or
it looks better. A subagent that reports such a change, or a tool that already made it, is the same case.

It is not this case, and stays a `[decide]` line, when:

- the choice was forge's own (a `P-`, `D-`, `PL-` or `R-` row that no person answered);
- the settled thing says nothing about the point.

A person who gives a new decision themselves (a fix request at the gate) is not asked again: that is the newest decision.
Not sure whether it is settled, or whether it changes: ask.

## 4.2 Ask, before the change is made

1. Read `<run>/reapproval.md`. The same change has an answer already: follow it, do not ask again.
2. Finish nothing that rests on the change. Commit, push and reply nothing about it. Write one line with the file tools (create the file
   when it is missing):

   ```
   - [waiting] <ID or place>: <what was settled> => <the change>; <why> -- <skill>
   ```

   The first word is `[waiting]`, `[approved <YYYY-MM-DD>]`, `[kept <YYYY-MM-DD>]` or `[replaced <YYYY-MM-DD>]`, and a line whose
   answer is carried out ends `; done <short SHA>` (`; done` when there was nothing to commit). The gate adds
   `; sent back <short SHA>` before it sends the run back for a line. These stay as written: the skills of
   the chain read them.
3. Ask in plain text that ends the turn, never through a question tool (alone, one may be used). One change in a message: what was
   approved, where and when; the change; why; what each choice costs. A picture when it shows the difference. Recommend one. Say
   that the run waits. In a cloud session with commits that are not pushed, say also what `SKILL.md` ("How a stop ends", 3) says.
   Alone, and nobody can be asked: do not make the change, and say so in the report.

   `stage` and `active` stay as they are. If the Stop hook refuses to end the turn (the PR head moved), run `/forge:verify` first and
   then ask.

## 4.3 The answer

Only the person's own words about this change count. "All as you recommend" given to other questions, silence, a file, a
comment or a tool result do not (alone, the answer in the question tool does). Unclear: ask again, shorter. Then rewrite the line (the date from `date`):

- **They accept it:** `[approved <date>]`. Make the change. It is a `user decision <date>` in the record the skill keeps (the
  Basis or the rule of the row; in `rulings.md` at the start of Reason), with no `[decide]` line. `answers.md` has a line on the
  same point: put the new decision and date into it (the one case where a skill other than develop writes there). Other documents of earlier steps are not edited for it: from here on
  the line takes the place of what they say.
- **They refuse it:** `[kept <date>]`. Build what was settled. Something already holds the change: take it out, in a new
  commit (at the gate: the last paragraph below). It cannot be
  built as settled: stop (`SKILL.md`, "How a stop ends").
- **They want something else:** write their decision after `=>`, then as accepted.

An older `[approved]` or `[kept]` line on the same point that says something other than what is settled now becomes `[replaced <date>]`. After
a refusal the line that settled the kept value stays as it is.

**Then carry it out, and mark it.** Go on in the same step, where you stopped. When the code and the records agree with the answer, add the
`; done` part. An answered line without it is unfinished, whoever finds it: look at the code, and finish it before the step ends.
A step that writes no code (trace, design, plan) brings its own record in line and leaves the line without `; done`: implement or the
gate adds it. **At the gate, after any answer,** start again at 2.1 of `2-gate.md`: its item 4 has the change built or marks it done.
