# Vigil readiness

Assessment date: 2026-07-13

Decision: **NO-GO for a standalone Vigil module.** Current evidence supports
ATLAS's bounded session reader, not another repository or product.

## Current baseline

ATLAS `1.0.0rc2` already implements read-only session inspection:

```text
atlas sessions list [--limit N] [--json]
atlas sessions show <session-id> [--json]
atlas sessions timeline [--agent A] [--status S] [--risk R] [--limit N] [--json]
```

The schema-0.1 reader rejects malformed and unsupported records, bounds a
request to 100 records, emits stable JSON, and filters by objective captured
fields. Six dedicated reader tests passed on 2026-07-13. No schema-valid,
non-test `.atlas/sessions` record was found in the workspace.

## What standalone Vigil would have to add

Vigil may exist only if ordinary use repeatedly produces objective,
cross-session questions that the current commands and JSON output cannot
answer without bespoke analysis. Candidate outputs remain factual and bounded:
filtered records, exact counts, normalized field groupings, and exports with
the source session IDs and schema version. It must not score quality,
productivity, intelligence, intent, or users.

## Preconditions and evidence plan

| Gate | Evidence required | Current state |
|---|---|---|
| Real history | At least 20 schema-valid, non-synthetic sessions produced by ordinary work. Twenty is a governance floor for reassessment, not a claim of statistical adequacy. | 0 found; **not met** |
| Unserved need | At least two distinct objective questions, each recorded with the attempted ATLAS command/JSON query and the missing factual output. | None documented; **not met** |
| Stable input | The required session fields retain approved semantics throughout collection. | Schema reader exists, but cross-module strictness gaps remain; **not met** |
| Separate ownership | A bounded prototype shows the query cannot be closed more cheaply by one ATLAS filter/export and that a separate release boundary reduces coupling. | No such comparison; **not met** |
| Approval | A new locked Arx decision approves exact inputs and outputs. | D-020 records NO-GO; **not met** |

Synthetic records may verify ordering, filtering, limits, malformed-input
handling, and rendering. They cannot satisfy the real-history or unserved-need
gates.

## Research basis

- The [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
  (specification material under the OpenTelemetry project, Apache-2.0)
  emphasizes unambiguous semantic mapping across log formats. This supports
  explicit field semantics and provenance, but does not justify importing
  telemetry, traces, collectors, or its schema into Arx.
- [Prometheus alerting rules](https://prometheus.io/docs/prometheus/3.5/configuration/alerting_rules/)
  (Prometheus is Apache-2.0) distinguish pending from firing conditions and
  require persistence when configured with `for`. The relevant lesson is that
  repeated state needs an explicit persistence rule; Vigil has no alerting
  mandate, time-series input, or notification service, so the implementation
  is rejected.

These sources were reviewed on 2026-07-13. No source code or schema was copied.

## Re-entry decision

After the evidence floor is met, compare three options in order: an existing
ATLAS JSON query, one bounded ATLAS filter/export, and a standalone read-only
Vigil prototype. Approve Vigil only if the first two cannot answer the recorded
questions and the third demonstrably lowers coupling. Until then, keep the
documentation-only `vigil/` repository unchanged.
