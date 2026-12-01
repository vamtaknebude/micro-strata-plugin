---
name: review-decision
description: Review recorded decisions that are due or have no data, by measuring their metrics, recording observations and verdicts on assumptions and projections, and deciding to keep, revise or reverse.
---

# Review a decision

A review closes the loop: it reads the actual values of the metrics a
decision projected, says whether each assumption and projection held, and
decides what to do next.

## Tools

Use the `mstr` MCP tools `list`, `show`, `observe`, `verdict`, `review` and
`check`, or the same commands in the shell (`mstr list --due --json`).
Records are append-only: to fix a record, write a new one with `replaces`
set to the old id.

## Steps

1. **Find work.** Run `list` with `due` for decisions whose triggers have
   fired or that are reopened, and with `blind` for projections whose
   metrics have no data yet. If the user named a decision, review that one.
2. **Read the case.** Run `show` on the decision. Note the chosen
   alternative, its projections (metric, baseline, expected range, date),
   the assumptions with their `refuted_if`, and the triggers.
3. **Measure.** For each metric in the projections and assumptions, read the
   current value from the metric's source (see `.decisions/metrics/`). Use
   the same definition and unit as the baseline. Record each value with
   `observe`: the value, the date it was measured, the source, and a note
   for anything a reader needs to interpret it. If a value cannot be read,
   say so instead of estimating it.
4. **Judge.** For each assumption and each projection of the chosen
   alternative, run `verdict` with the target id, a result and a reason:
   - `confirmed`: the data agrees (a projection's actual value is within
     its low-to-high range, or better);
   - `refuted`: the data contradicts it, or the `refuted_if` condition
     happened;
   - `unknown`: there is not enough data yet; give the reason.
   List the observation ids as `evidence`. A refuted projection on the
   chosen alternative reopens the decision.
5. **Decide.** Run `review` with a summary of what was found, an outcome
   and the next triggers:
   - `keep`: the choice still holds; set when to look again;
   - `revise`: the choice holds but an expectation was wrong; record a new
     decision with the `record-decision` skill that supersedes this one and
     says what it corrects;
   - `reverse`: another alternative is better now; record the new decision
     the same way.
   Ask the user before choosing `revise` or `reverse`.
6. **Check.** Run `show` and `check`, and give the user the result: what was
   measured, which verdicts changed, and what happens next.
