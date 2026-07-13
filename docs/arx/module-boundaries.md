# Arx module boundaries

What each module does, what it consumes, what it writes, its eventual CLI,
its build preconditions, and what it must avoid. Only ATLAS is implemented.
Future modules get NO implementation folders until their preconditions are
met and the owner approves a build sprint.

## ATLAS (implemented — `atlas/`)

- **Does**: repo instruction management (AGENTS.md/CLAUDE.md + authored
  `.claude/`/`.codex/` config, copy-only install), live rules consumption
  (guard), Dossier generation, deterministic evidence audit, derived session
  records (v0.3), handoff summaries (v0.3), readiness diagnostics.
- **Consumes**: git state, governance files (`rules.yml`, `risk-map.yml`,
  `test-map.yml`), repo file tree, piped test output.
- **Writes**: `.atlas/context/atlas-context.md`, `.atlas/evidence/
  evidence-latest.md`, `.atlas/sessions/*.json`, `.atlas/handoff/latest.md`,
  `.atlas/manifest.lock.json`, backups.
- **CLI**: install | verify | list | audit | doctor | context | evidence |
  handoff (v0.3) | sessions (v1 window) — never serve/watch/dashboard.
- **Avoids**: Agent OS scope, running agents, compile pipeline (future
  design only), subjective scores, telemetry hooks (until explicitly
  approved, v0.5+ earliest).

## Dossier (ATLAS feature, not a folder)

- **Does**: smallest sufficient task context; explicit excluded-context
  notes; embeds latest handoff; surfaces doneDefinition.
- **Consumes**: repo facts, governance files, latest handoff, git status.
- **Writes**: single file `.atlas/context/atlas-context.md` (v0.2/v0.3).
  Multi-file `.atlas/context/latest/` is a v0.4+ design, not current.
- **Avoids**: LLM-generated relevance, vector DBs, full-repo summarization,
  persistent memory claims.

## Vigil (future)

- **Does**: objective reading/filtering/timeline of accumulated sessions +
  evidence. Answers "what happened, what is unverified, what touched risky
  files". Never scores agent quality.
- **Consumes**: `.atlas/sessions/*.json` (schema 0.1+), evidence artifacts,
  handoffs, governance files, git history.
- **Writes**: reports to stdout / exported Markdown+JSON only.
- **CLI (eventual)**: starts INSIDE ATLAS as `atlas sessions list|show|
  timeline`; splits into `vigil` only if usage proves the need.
- **Preconditions**: stable session schema; 10–20 real session records.
- **Avoids**: dashboards, live watching, scoring, DBs. See `future-vigil.md`.

## AgentLab (future)

- **Does**: fixture repos with expected ATLAS findings; validates ATLAS
  behavior (not agent intelligence) deterministically.
- **Consumes**: ATLAS CLI outputs against fixture repos; session/evidence/
  handoff artifacts.
- **Writes**: fixture manifests + expected-findings files + run reports.
- **CLI (eventual)**: `atlas lab list|run <fixture>` first; standalone
  `agentlab` only later if warranted.
- **Preconditions**: stable evidence statuses, session schema, handoff
  format. Seeds live in `atlas/tests/` from v0.6 as ordinary test fixtures.
- **Avoids**: benchmarks/leaderboards, cloud sandboxes, SWE-bench clones.
  See `future-agentlab.md`.

## Memory Firewall (future)

- **Does**: frequency/rule-based mining of session history; warns the next
  session about repeated failures (fragile files, repeatedly-skipped tests,
  recurring scope creep). Warning-only at MVP — blocking stays the guard's.
- **Consumes**: `.atlas/sessions/*.json`, handoffs, governance files.
- **Writes**: `.atlas/memory/warnings.md`, `.atlas/memory/patterns.json`;
  a bounded warnings section injected into the Dossier.
- **CLI (eventual)**: `atlas memory scan|warnings|explain <id>`.
- **Preconditions**: 20+ real session records, stable schema + statuses.
- **Avoids**: graph DBs, embeddings, autonomous blocking, cross-repo global
  memory, secret ingestion. See `future-memory-firewall.md`.

## Context Graph / Knowledgebase (future)

- **Does**: local node/edge map of repo memory (files, tests, rules, risks,
  sessions, decisions) that Dossier and other modules query for smallest-
  sufficient context.
- **Now**: exists only as docs (`context-graph-knowledgebase.md`,
  `decision-log.md`). Machine-readable `.atlas/graph/nodes.yml`/`edges.yml`
  come only after the docs prove the shape.
- **Avoids**: Neo4j, vector DBs, hosted DBs, LLM-only extraction.

## Cross-module rules

1. Future modules consume ATLAS artifacts; they never reach into ATLAS
   internals or require ATLAS changes beyond versioned schemas.
2. New capability starts inside ATLAS's CLI (`atlas sessions`, `atlas lab`,
   `atlas memory`) and is split out only when proven.
3. Every shared artifact carries a schema version (`data-contracts.md`);
   consumers validate before reading.
4. Anything that would add a daemon/server/dashboard/DB is out, ecosystem-
   wide, until the owner explicitly reopens that decision.
