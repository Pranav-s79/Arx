# Vigil (future module)

**Status: not implemented. A documentation-only `vigil/` module repo
was scaffolded on 2026-07-12 (owner instruction); no code exists.**

## Purpose

Vigil is the objective session/evidence recorder-and-reader for Arx. It
answers, across accumulated sessions: what happened, what evidence exists,
what is unverified, which sessions touched risky files, which tasks ended
partial. It never answers "was the agent smart" — no subjective scoring,
no rankings, ever (decision D-009).

## Consumes (all produced by ATLAS)

```
.atlas/sessions/*.json      schema 0.1+ (validate schemaVersion first)
.atlas/evidence/            evidence artifacts
.atlas/handoff/             handoff summaries
rules.yml / risk-map.yml / test-map.yml
git history
```

## Writes

Reports only: stdout, exported Markdown/JSON for retrospectives. No state,
no DB, no dashboard, no watch mode.

## Eventual CLI (Phase 0 stays inside ATLAS)

```
atlas sessions list                     # Phase 0 — inside ATLAS
atlas sessions show <session-id>
atlas sessions timeline
vigil sessions list | show | timeline | risks    # Phase 2+, only if the
                                                 # standalone split is proven
```

## Phased plan

- **Phase 0 (inside ATLAS, candidate for the ATLAS v1 window)**:
  `atlas sessions list/show` + schema validation. Reuses `atlas_common.py`.
- **Phase 1**: boundary decision — standalone CLI vs staying `atlas
  sessions`. Documented here before any code.
- **Phase 2**: timeline + filters (agent, risky files, missing evidence,
  unverified status). Risk/missing-evidence aggregation.
- **Phase 3**: optional Markdown/JSON report export. No UI unless CLI is
  proven insufficient in real use.

## Preconditions before any build

1. Session schema 0.1 stable across ≥10–20 real records in ≥1 real repo.
2. Evidence status vocabulary hardened (ATLAS v0.7).
3. Decision-log entry approving the sprint.

## Must avoid

Dashboards, live watching, daemons, scoring of any kind, DBs, cloud, and
reading session files into agent context by default (sessions are machine
memory; the handoff is the agent-facing memory).
