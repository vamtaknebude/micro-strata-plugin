---
name: record-decision
description: Record a durable software decision (tool or SaaS choice, architecture, data design, prioritization, continue or stop) as a business case in .decisions/, from a conversation or from an issue, PR or ADR.
---

# Record a decision

A decision record is a small business case: the question, the alternatives
with the status quo among them, the assumptions and how each would be
refuted, numeric projections with baselines and sources, the choice, and when
to look again. A later review compares the projections with real data, so
every number needs a source someone can read again.

## Tools

Use the `mstr` MCP tools when they are available. Their names are the
command words joined by `_`: `init`, `new`, `add_alternative`,
`add_assumption`, `add_metric`, `add_projection`, `decide`, `list`, `show`,
`check`. Otherwise run the same commands in the shell, for example
`mstr add alternative <decision> --label ... --json`; `mstr <command> --help`
lists the options. Both write one JSON file per record under `.decisions/`.
Records are append-only: to fix a record, write a new one with `replaces`
set to the old id. Never edit or delete files in `.decisions/`.

## Steps

1. **Project.** Run `list`. If there is no `.decisions/` directory, ask the
   user for the value of one of their hours and the value unit (default
   USD), then run `init`. Do not guess the hour value.
2. **Source.** If the decision lives in an issue, PR or ADR, read it with
   `gh issue view <n> --comments`, `gh pr view <n> --comments` or by opening
   the file. Take the question, alternatives, reasons and any numbers from
   it, and cite it in `context`. A decision made earlier is recorded the same
   way.
3. **Frame.** Pick a kebab-case slug. Run `new` with a title, the question
   the decision answers, the context, `horizon_months` (how far the
   projections look, usually 3 to 12), the decision kind as a tag, and the
   deciders. If an earlier decision on the same subject exists in `list`,
   set `supersedes` to its slug and `corrects` to the expectation that
   turned out wrong.
4. **Alternatives.** Add at least two with `add_alternative`. Mark the
   current state or the simplest option with `status_quo`. Value is
   measured relative to it.
5. **Metrics.** For each effect you will project, find or design a metric.
   Follow the `design-metrics` skill. Reuse metrics already in
   `.decisions/metrics/`.
6. **Assumptions.** Add the beliefs the choice depends on with
   `add_assumption`: a statement, a confidence from 0 to 1, `refuted_if`
   (the observation that would show it is wrong), and `check` (a trigger for
   when to look). If the data does not exist yet, say in `refuted_if` who
   will produce it and by when. Scope it with `applies_to` when it concerns
   only some alternatives.
7. **Projections.** For each non-status-quo alternative and each affected
   metric, run `add_projection`: the baseline value, the date it was
   measured and where it was read, and low, likely and high values expected
   by a date. When a decision trades one quantity for another (speed for
   quality, cost for time), project both sides.
   To put a projection into the project's value unit, set `value_per_unit`
   and `value_assumption`, the id of an assumption that states the
   conversion (for example "one owner hour is worth 100 USD"). Net value is
   (expected − baseline) × `value_per_unit`, so a metric where lower is
   better takes a negative `value_per_unit`. Net value is one total over
   the whole horizon. For a rate metric (per week, per month), set
   `value_per_unit` to the value of one unit of the rate over the horizon
   (for example 60 USD per delayed export × 6 months = 360 USD), so it adds
   up correctly with one-time costs such as build hours.
   Project the main benefit and the main cost of every alternative, not
   only of the one you expect to choose; an alternative whose advantages
   are not projected loses the comparison by default.
8. **Choice.** If the decision is made, run `decide` with the alternative,
   at least one trigger, and the cost to reverse it (`reversal_cost` with
   `reversal_unit`, for example `owner_hours`). Triggers are
   `date:YYYY-MM-DD`, `event:<text>`, or `metric:<slug>>=<n>` /
   `metric:<slug><=<n>`. If the alternative was chosen without comparing
   options, pass `inherited` and still add the status quo and a trigger.
9. **Check.** Run `show` on the decision and `check`. Fix any problem with
   a correcting record. Give the user the summary that `show` prints, and
   quote its net values rather than computing them yourself.

## Numbers

- Never invent a baseline or a measured value. Read it from the source
  (CI, git history, a dashboard, an invoice), or ask the user, and name the
  source in the record.
- An estimate the user gives is fine as a projection. A wide low-to-high
  range is better than a false point value.
- When no source can produce a metric yet, still record the projection and
  mark the metric `needs_telemetry`; `list --blind` will show it until data
  arrives.

## Asking the user

Ask only for what you cannot read: the hour value, estimates only they can
make, which alternatives they considered. Ask in one batch, and propose
defaults they can accept.
