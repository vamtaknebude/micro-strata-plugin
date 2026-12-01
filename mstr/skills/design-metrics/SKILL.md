---
name: design-metrics
description: Design the metrics that a decision's projections and assumptions are checked against, with definition, unit, source and measurability, and propose the instrumentation work for data that does not exist yet.
---

# Design metrics

A projection is only checkable if its metric names a value someone can read
again later, from the same source, in the same unit. This skill designs
those metrics and adds them to the project catalog.

## Tools

Use the `mstr` MCP tool `add_metric`, or run
`mstr add metric <slug> ... --json` in the shell. The catalog is the
`.decisions/metrics/` directory: one JSON file per metric. Read it first and
reuse a metric that already measures the same thing. To change a metric,
add a new record with `replaces` set to the old id.

## Steps

1. **List what needs measuring.** For the decision at hand, list each
   expected effect, each side of a trade-off, and each assumption whose
   `refuted_if` needs data.
2. **Design one metric for each.** Give it:
   - a kebab-case slug and a short name;
   - a definition precise enough that two people would compute the same
     number (what is counted, over which period, which items are excluded);
   - a unit (`days`, `owner_hours`, `USD_per_month`, `percent`, a count);
   - a direction: `higher_is_better` or `lower_is_better`;
   - a source: the command, query, dashboard or file the value is read
     from, for example `gh pr list --state merged --json mergedAt` or the
     CI run history;
   - measurability: `readable` (the source exists and gives the value
     directly), `derivable` (it can be computed from data that exists), or
     `needs_telemetry` (nothing records it yet).
3. **Prefer fast signals for slow outcomes.** If the outcome takes longer
   than the horizon to show, add a leading or proxy metric that moves
   earlier, and say in its definition what it stands in for.
4. **Check readability.** For each `readable` or `derivable` metric, try the
   source now and note the current value: it is the baseline for the
   projection. If the source does not work, the metric is
   `needs_telemetry`.
5. **Plan the missing data.** For each `needs_telemetry` metric, propose the
   work that adds it: a GitHub issue or a small PR that starts recording the
   value. Say who should own it and by when. Ask the user before you open
   an issue or PR.
6. **Record.** Add each new metric with `add_metric`. Then use the slugs in
   `add_projection` and in metric triggers.

## Flags

A decision whose main projection rests only on `needs_telemetry` metrics
cannot be checked until the telemetry lands. Tell the user, and make the
instrumentation work part of the decision.
