# Arx module boundaries

Arx owns ecosystem policy, contracts, maturity, and build order. Each major
module owns its runtime and release lifecycle in a separate repository. A
documentation-only repository may reserve a boundary, but it is not an
implementation. Only ATLAS is implemented.

## Arx control repository

- **Does:** preserves architecture history; records locked decisions,
  contracts, boundaries, readiness evidence, module status, and sequence.
- **Writes:** documentation and the small `modules.yml` registry only.
- **Avoids:** runtime orchestration, shared databases, servers, dashboards,
  module packages, release automation for child modules, and synthetic
  adoption claims.

## ATLAS (implemented; release-pending)

- **Repository:** <https://github.com/Pranav-s79/Atlas>
- **Version observed:** `1.0.0rc2`.
- **Does:** copied project-local governance; deterministic guard and evidence
  audit; Dossier generation; task lifecycle and checkpoints; schema-valid
  session records; handoffs; read-only session list/show/timeline; readiness,
  audit, verification, and update reports.
- **Consumes:** Git state, project files, `rules.yml`, `risk-map.yml`,
  `test-map.yml`, and bounded test output supplied by the caller.
- **Writes:** project-local `.atlas/` artifacts, including evidence Markdown,
  session schema `0.1`, latest handoff, Dossier, task state, locks, and
  backups.
- **Avoids:** running agents, subjective scores, telemetry, daemons, servers,
  dashboards, cloud state, and silent config activation.
- **Release state:** implementation and release preparation exist; public
  release, deployment, tagging, and package publication remain pending and
  are out of scope for the current milestones.

## Dossier (implemented ATLAS feature, not a module)

- **Does:** creates bounded task context from repository facts, governance,
  current Git state, and the latest handoff.
- **Writes:** `.atlas/context/atlas-context.md`.
- **Avoids:** session-archive ingestion, LLM relevance selection, graph or
  vector databases, full-repository summaries, and persistent-memory claims.

## AgentLab (research; separate boundary)

- **Current state:** clean documentation-only local repository; no remote and
  no implementation.
- **Proposed role:** deterministic black-box validation of public ATLAS
  workflows and approved artifact contracts in disposable repositories. It
  tests product behavior, never agent intelligence.
- **Would consume:** an explicitly selected ATLAS executable/version and
  approved session, evidence, handoff, and fixture contracts.
- **Would write:** deterministic fixture-run reports and no persistent user
  state.
- **Preconditions:** multiple fixture categories pass across Windows/Linux;
  every validated artifact has truthful version discrimination; external
  contract-test ownership demonstrably reduces coupling; a formal assessment
  approves a deliberately small subset; D-011's separate-repository boundary
  is followed.
- **Avoids:** importing ATLAS internals, duplicating ATLAS business logic,
  arbitrary agent execution, leaderboards, scoring, cloud sandboxes,
  dashboards, and claims of real adoption.

## Vigil (standalone deferred)

- **Current implemented capability:** ATLAS already owns bounded,
  schema-validating `sessions list`, `show`, and `timeline`, including
  objective filters and JSON output.
- **Potential standalone role:** objective aggregation/export that answers a
  demonstrated question the ATLAS reader cannot answer.
- **Preconditions:** at least 20 schema-valid non-synthetic sessions from
  ordinary work; documented unmet objective queries; evidence that a
  separate release boundary reduces coupling; explicit decision approval.
- **Avoids:** duplicating ATLAS readers, scoring, rankings, monitoring,
  dashboards, databases, cloud state, or loading history into agent context.

## Memory Firewall (deferred)

- **Potential role:** deterministic, advisory detection of human-confirmed
  repeated failures in real session history.
- **Would consume:** schema-0.1 session records and only explicitly defined
  joins to governance maps. The overwritten latest handoff is not history.
- **Preconditions:** at least 20 real sessions; demonstrated recurrence and
  actionability; rules expressed over exact approved fields; a read-only
  shadow evaluation of false-positive risk; explicit decision approval.
- **Avoids:** autonomous blocking, model calls, embeddings, graph databases,
  secret ingestion, daemons, global memory, and invented scope inputs.

## Context Graph / Knowledgebase (deferred)

- **Current reality:** architecture documents, governance files, and artifact
  contracts exist; no validated context-routing knowledgebase, graph, or
  index exists.
- **Potential role:** a future local mapping only if repeated real Dossier
  misses demonstrate that existing maps and task clarification are
  insufficient.
- **Preconditions:** stable released ATLAS behavior; real artifact history;
  repeated documented misses of the same causal class; deterministic replay;
  an approved exact schema and boundary.
- **Avoids:** creating `.atlas/graph/` today, graph/vector databases,
  embeddings, RAG servers, semantic daemons, cloud memory, or a universal
  context layer.

## Cross-module rules

1. Runtime code stays in the module's repository; Arx never vendors it.
2. Consumers use public CLIs or approved artifacts, never another module's
   private implementation.
3. Consumers validate explicit versions. Session JSON is `0.1`; evidence and
   handoff Markdown remain a readiness gap because they are not self-versioned.
4. Unsupported versions fail clearly; no compatibility guessing or silent
   fallback is allowed.
5. Synthetic fixtures prove mechanics only and remain labeled with provenance.
6. No module adds a daemon, server, dashboard, cloud dependency, subjective
   score, or global memory without a new locked decision.
