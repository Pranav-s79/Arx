# Memory Firewall (future module)

**Status: deferred. A clean local documentation-only repository exists at
`memory-firewall/`; it has no remote and no implementation.**

## Purpose

Memory Firewall could warn about deterministic, human-confirmed repeated
failures in a real repository's ATLAS session history. It would count exact
fields and rules, not infer intent or intelligence. Output would be advisory;
blocking remains the ATLAS guard's responsibility.

## Candidate inputs

```text
.atlas/sessions/*.json     schema 0.1, validated before use
rules.yml
risk-map.yml
test-map.yml               only through an explicitly specified join
```

`.atlas/handoff/latest.md` is an overwritten pointer, not historical input.
Session records are the factual history.

## Contract-correct candidate observations

- A path appears in `changedFiles` across several sessions whose
  `evidence.status` is `partially_verified`, `not_verified`, or
  `missing_evidence`.
- The same normalized `tests.missing` command recurs across sessions.
- A `high`-risk path recurs when `tests.status` is not `verified`.
- The same normalized `evidence.warnings` value recurs in a bounded window.

These are hypotheses, not approved warning rules. Schema `0.1` does not pair
each missing test with one changed file. Any file-to-test claim must define a
deterministic join to the captured governance map. Scope drift still lacks a
declared-scope artifact and must not be inferred.

## Preconditions before any build

1. At least 20 schema-valid non-synthetic sessions from ordinary work.
2. At least two distinct repeated patterns are confirmed by a human as harmful
   and actionable.
3. Every rule is written over exact approved fields and stable normalization
   keys; schema additions follow D-005.
4. A read-only shadow evaluation records candidate warnings, dispositions,
   and false-positive risk before any warning is surfaced to an agent.
5. Output remains bounded and advisory, and a locked decision approves it.

## Evidence boundary

Synthetic histories can prove windowing, thresholds, normalization, schema
rejection, and deterministic output. They cannot prove real recurrence,
frequency, harm, actionability, acceptable false-positive rate, or necessity.
No qualifying real history was found in scope on 2026-07-12.

## Must avoid

Model calls, embeddings, graph databases, daemons, autonomous blocking,
secret ingestion, global cross-repository memory, invented scope fields, and
new agent-facing channels.
