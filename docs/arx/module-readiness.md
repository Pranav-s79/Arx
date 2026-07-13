# Arx module readiness matrix

Date: 2026-07-13

This matrix records current evidence, not aspiration. `NO-GO` means the
named implementation step must not begin; it does not discard the design.
The ATLAS synthetic corpus is mechanical test input only.

## Summary

| Future module | Current decision | Smallest valid next step |
|---|---|---|
| AgentLab | **NO-GO (formal assessment, 2026-07-13)** | Resolve contract version discrimination and prove a separate black-box owner reduces coupling |
| Vigil | **NO-GO for a standalone module** | Collect at least 20 real ATLAS sessions and record unmet objective queries |
| Memory Firewall | **NO-GO** | Collect real session history; correct rule inputs; perform read-only recurrence analysis |
| Context Graph | **NO-GO** | Record repeated real Dossier misses before considering even a small internal index |

## AgentLab

- **Problem:** ATLAS contract behavior is currently validated by a mixture of
  internal Python imports, POSIX shell suites, PowerShell suites, and
  repository-shaped fixtures. A separate black-box consumer could detect
  public-CLI and artifact compatibility regressions without duplicating
  ATLAS business logic.
- **Evidence available:** multiple labeled synthetic categories; disposable
  repository workflows; malformed and unsupported session cases; successful
  Windows and Ubuntu CI at the validated ATLAS checkpoint.
- **Missing preconditions:** evidence and handoff Markdown do not carry
  embedded format versions; no second implemented module consumes the
  contracts; session readers validate only a subset of the documented shape;
  `evidence.policyViolations` has inconsistent semantics; the ownership/
  coupling benefit has not yet been approved in the decision log; no AgentLab
  remote exists.
- **Synthetic fixtures can prove:** deterministic execution, schema
  rejection, path handling, report stability, and detection of known
  mechanical failures.
- **Only real usage can prove:** adoption, field reliability, usefulness to
  other modules, or product demand. Real usage is not required to test the
  narrow mechanics, but it cannot be claimed from this corpus.
- **Smallest next valid step:** keep fixtures in ATLAS, resolve artifact
  discrimination through separately justified provider changes, and reassess
  only after a second implemented consumer or provider demonstrates a real
  cross-repository compatibility need.
- **Status:** **NO-GO.** The formal
  [AgentLab readiness assessment](agentlab-readiness-assessment.md) found the
  contract, ownership, and separation preconditions unmet.

## Vigil

- **Problem:** objective cross-session inspection of what changed, what is
  unverified, and which risky files were touched.
- **Evidence available:** ATLAS already implements schema-validating,
  read-only `sessions list`, `show`, and `timeline`, including bounded JSON
  and filters.
- **Missing preconditions:** no non-synthetic ATLAS session archive was found
  in scope; no objective question is documented that the current reader
  cannot answer; no separate-boundary benefit is demonstrated.
- **Synthetic fixtures can prove:** ordering, filters, schema rejection,
  bounded output, and deterministic rendering.
- **Only real usage can prove:** recurring retrospective questions, practical
  schema stability, and a need for a standalone product.
- **Smallest next valid step:** collect at least 20 real sessions, then record
  concrete queries that current ATLAS commands cannot serve.
- **Status:** **NO-GO for standalone Vigil.** See the formal
  [Vigil readiness plan](vigil-readiness.md).

## Memory Firewall

- **Problem:** warn about objectively repeated failure patterns before they
  recur again.
- **Evidence available:** schema 0.1 exposes changed files, required/missing
  tests, evidence states, and warnings; synthetic histories can exercise
  counting algorithms.
- **Missing preconditions:** zero real histories in scope; no demonstrated
  recurrence or actionability; draft rules used invalid status values and
  assumed file-to-test relationships not present in one session record.
- **Synthetic fixtures can prove:** windows, thresholds, normalization,
  malformed records, and deterministic warning construction.
- **Only real usage can prove:** frequency, harm, actionability, acceptable
  false-positive rate, and module necessity.
- **Smallest next valid step:** after 20+ real sessions, run a read-only
  analysis and have candidate patterns reviewed before defining output.
- **Status:** **NO-GO.** See the formal
  [Memory Firewall readiness plan](memory-firewall-readiness.md).

## Context Graph

- **Problem:** route a Dossier to relevant repository context when the
  existing file-backed maps are demonstrably insufficient.
- **Evidence available:** a conceptual node/edge design and existing flat
  governance/session/handoff artifacts.
- **Missing preconditions:** no real Dossier miss is documented; ATLAS remains
  release-pending; the current Dossier does not consume an Arx knowledgebase;
  no approved graph or index contract exists.
- **Synthetic fixtures can prove:** deterministic indexing, freshness,
  schema rejection, path portability, and replay mechanics.
- **Only real usage can prove:** that Dossiers repeatedly miss necessary
  context and that an index is better than task clarification or existing
  governance maps.
- **Smallest next valid step:** capture at least two independent real misses
  of the same causal class. Only then evaluate a small ATLAS helper named
  `repo_index`, `context_index`, `kb_index`, or `dossier_index`.
- **Status:** **NO-GO for both Context Graph and an internal index today.** See
  the formal [Context Graph readiness plan](context-graph-readiness.md).
