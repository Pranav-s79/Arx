# Memory Firewall (future module)

**Status: not implemented. A documentation-only `memory-firewall/`
module repo was scaffolded on 2026-07-12 (owner instruction); no code exists.**

## Purpose

Prevent repeated agent mistakes by mining local session history — counting
and rules over flat JSON, not intelligence. Warns when the same risky file
keeps failing, the same required test keeps being skipped, the same scope
pattern recurs, or the same warnings repeat. Warning-only at MVP: blocking
stays the guard's job.

## Consumes

```
.atlas/sessions/*.json     schema 0.1+ (validate first)
.atlas/handoff/*.md
rules.yml / risk-map.yml / test-map.yml
docs/arx/decision-log.md
```

## Writes

```
.atlas/memory/warnings.md      human-readable warnings
.atlas/memory/patterns.json    machine form (versioned schema)
Dossier injection              bounded "Recurring patterns" section (≤8
                               lines) via atlas context — never a new
                               agent-facing channel
handoff "Known risks"          may cite recurring patterns
```

## Initial detection rules (mechanical conditions over schema-0.1 fields)

```
fragile_file:           same changedFiles[].path in >=3 sessions with
                        evidence.status != "partial"/"verified" in last N
repeated_missing_test:  same tests.missing entry in >=2 sessions for the
                        same file pattern -> mark high-priority in Dossier
risky_no_evidence:      riskTier high touched while tests.status == unknown
                        -> warn future sessions touching the same path
repeated_warning:       same evidence.warnings string in >=3 of last 5
scope_creep_pattern:    needs a declared-scope input that does not exist
                        yet -> listed as a schema request, not assumed
```

Thresholds (N of last M) configurable in a future `.atlas/memory-firewall
.yml`; illustrative defaults 3-of-5.

## Eventual CLI

`atlas memory scan | warnings | explain <pattern-id>` inside ATLAS first;
a standalone `memory-firewall` CLI only after the integrated MVP proves
value.

## Preconditions before any build

20+ real session records; stable schema 0.1 and evidence statuses (v0.7);
handoff format stable; decision-log approval (schema requests go through
D-005).

## Must avoid

Graph DBs, embeddings, model calls, daemons, autonomous blocking at MVP,
secret ingestion, global memory across unrelated repos, memory injection
beyond the bounded Dossier section.
