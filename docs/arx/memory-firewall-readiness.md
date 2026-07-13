# Memory Firewall readiness

Assessment date: 2026-07-13

Decision: **NO-GO.** There is no real session history from which to establish
recurrence, harm, actionability, or false-positive cost.

## Narrow proposed responsibility

Memory Firewall could emit bounded, advisory warnings for deterministic,
human-confirmed repeated patterns in one repository's validated ATLAS session
history. It would be read-only and would never infer intent, create persistent
agent memory, inspect conversations, call a model, or block a command or
deployment.

Only exact approved fields are candidates today:

- recurrence of the same normalized `tests.missing` value;
- recurrence of a `high`-risk path while `tests.status` is not `verified`;
- recurrence of a path while `evidence.status` is `partially_verified`,
  `not_verified`, or `missing_evidence`;
- recurrence of the same normalized `evidence.warnings` value.

These are hypotheses, not approved rules. Schema `0.1` does not pair a missing
test with one changed file, and it has no declared-scope field. File-to-test
claims require an explicitly approved join; scope drift must not be inferred.
`evidence.policyViolations` is excluded by D-018.

## Preconditions

| Gate | Evidence required | Current state |
|---|---|---|
| Minimum history | At least 20 schema-valid, non-synthetic sessions from ordinary work. This is a reassessment floor, not statistical proof. | 0 found; **not met** |
| Confirmed recurrence | At least two distinct repeated patterns, each linked to exact session IDs and confirmed by a human as harmful and actionable. | None; **not met** |
| Contract-correct rule | Pre-register exact fields, normalization, window, threshold, and output for each candidate. | No approved rule contract; **not met** |
| Shadow evaluation | Replay read-only over the real history and record every candidate warning as actionable, non-actionable, or ambiguous with a reason. | No history or dispositions; **not met** |
| False-positive decision | Review observed precision, ambiguous cases, suppression needs, and warning cost; lock an acceptance threshold from that evidence before surfacing warnings. | No baseline; an arbitrary percentage would be invented; **not met** |
| Approval | A locked decision approves the smallest rule set and advisory output. | D-020 records NO-GO; **not met** |

Synthetic histories can prove deterministic windowing, threshold boundaries,
normalization, malformed-input handling, and stable reports. They cannot prove
that a recurrence occurs in practice or that a warning helps rather than
annoys users.

## Research basis

- Google's [Tricorder paper](https://research.google/pubs/tricorder-building-a-program-analysis-ecosystem/)
  reports an in-situ, developer-response evaluation of analysis usefulness.
  The relevant lesson is to evaluate findings in the normal workflow and keep
  a feedback loop; its large-scale analysis platform and service architecture
  do not belong in this module.
- [Prometheus alerting rules](https://prometheus.io/docs/prometheus/3.5/configuration/alerting_rules/)
  use an explicit persistence interval before an alert fires and distinguish
  pending from firing state. This supports pre-registered recurrence logic,
  but Memory Firewall must not copy a time-series or alert-manager subsystem.
- The [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
  requires semantically meaningful mappings. That reinforces the exclusion of
  ambiguous `policyViolations` and invented joins.

The sources were reviewed on 2026-07-13. Prometheus and OpenTelemetry are
Apache-2.0 projects; Tricorder is cited as a research paper. No implementation
or schema was adapted.

## Re-entry decision

Collect the real history first. Then write a read-only analysis notebook or
one-off report outside the product boundary, obtain dispositions for every
candidate, and lock only the rules supported by those results. If no two
patterns remain actionable after review, Memory Firewall stays deferred.
