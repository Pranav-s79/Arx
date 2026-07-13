# Arx roadmap: control repository to evidence-backed modules

Date: 2026-07-13

This file is the ecosystem sequence. ATLAS owns its product roadmap and
release process in its own repository. The old v0.3-v1 sprint sequence is
preserved in Git history and `blueprints/`; it is not current status.

## Current baseline

- ATLAS is implemented at `1.0.0rc2`, independently versioned, and
  release/publishing pending.
- ATLAS already provides the native task lifecycle, evidence, checkpoints,
  handoffs, schema-0.1 sessions, and bounded session inspection.
- The ATLAS synthetic corpus and Windows/Ubuntu CI provide strong mechanical
  regression evidence. They provide no adoption or field-history evidence.
- Arx is becoming the authoritative documentation-first control repository.
- AgentLab, Vigil, Memory Firewall, and Context Graph have documentation-only
  local repositories, no remotes, and no runtime implementation.

ATLAS deployment, tagging, PyPI publication, and additional release polishing
are not roadmap work here.

## Milestone 1 — Arx control repository foundation

1. Preserve imported architecture source before normalization.
2. Publish a user-facing ecosystem README and Mermaid map.
3. Reconcile tested ATLAS behavior with locked decisions and historical docs.
4. Establish the small module registry and readiness matrix.
5. Keep all module runtime code outside Arx.

**Exit gate:** links and registry validate; module status is consistent; no
nested repository content is tracked; a focused branch is pushed and has a
reviewable PR base.

## Milestone 2 — AgentLab readiness assessment

Evaluate, without product code:

- deterministic fixture breadth and cross-platform results;
- stability and version discrimination of every consumed artifact;
- whether black-box validation has outgrown ATLAS-specific ownership;
- whether a separate repository reduces coupling;
- exact Phase 0 boundaries and stop conditions.

The only valid decisions are `GO`, `CONDITIONAL GO` with an explicit subset,
or `NO-GO`. Model time and synthetic corpus size are not reasons to build.

## Milestone 3 — AgentLab Phase 0, only after an approved gate

If approved, AgentLab lives only in its separate repository and validates
public ATLAS behavior in disposable repositories. It remains deterministic,
offline-capable, cross-platform, and free of agents, scoring, dashboards,
cloud services, and duplicated ATLAS logic.

If artifact version discrimination or ownership remains unresolved, this
milestone is skipped and fixtures remain in ATLAS.

The 2026-07-13 [formal assessment](agentlab-readiness-assessment.md) is
**NO-GO**, so this milestone is currently skipped.

## Milestone 4 — next-module gates

Produce separate evidence-backed decisions; do not implement the modules:

1. **Vigil:** keep the reader inside ATLAS until at least 20 real sessions and
   unmet objective queries demonstrate a standalone need.
2. **Memory Firewall:** require 20+ real sessions, human-confirmed recurrence,
   exact rule inputs, and a read-only false-positive evaluation.
3. **Context Graph:** require stable released ATLAS behavior and repeated real
   Dossier misses. Consider a small, honestly named internal index before any
   separate graph module, and only if deterministic replay proves the need.

The formal plans are [Vigil](vigil-readiness.md),
[Memory Firewall](memory-firewall-readiness.md), and
[Context Graph](context-graph-readiness.md). Their shared order and independent
exit gates are recorded in the
[next-module sequence](next-module-sequence.md).

## Evidence-backed default sequence

1. Establish and publish the Arx control-repository foundation.
2. Complete the AgentLab assessment; implement only an approved narrow Phase 0.
3. Collect labeled, non-synthetic ATLAS dogfood sessions from ordinary work.
4. Reassess standalone Vigil against questions the ATLAS reader cannot answer.
5. Reassess Memory Firewall after real recurrence and false-positive evidence.
6. Reassess a context index only after repeated documented Dossier misses.
7. Consider Context Graph only if the smaller index boundary is insufficient.

Every step uses a fresh branch and coherent PR. No direct or force push to
`main`; no module implementation is committed to Arx or ATLAS for
convenience.
