# Context Graph readiness

Assessment date: 2026-07-13

Decision: **NO-GO for Context Graph and NO-GO for an internal repository
index.** No documented real Dossier miss exists, and ATLAS remains
release-pending.

## Boundary

Context Graph is a possible future separate module for proven repository
mapping needs. It is not the ATLAS Dossier and is not a synonym for a small
file-backed helper. This milestone does not create `context-graph/`, a graph
schema, database, embedding, vector search, RAG system, cloud memory, or
universal memory layer.

## Preconditions for even a small ATLAS helper

1. Record at least two independent, real Dossier misses of the same causal
   class. Each record must identify the task/session, required path or
   relation, inputs available at generation time, expected and actual Dossier
   output, human-confirmed impact, and why clarification or current governance
   maps were insufficient.
2. Deterministically replay both misses and show that one small file-backed
   index would surface the required pointer within the Dossier cap without
   reading ignored, secret, or external content.
3. Tie freshness to an explicit repository-state fingerprint and reject stale
   data. The exact fingerprint and file schema require a locked decision; they
   are not invented in this NO-GO plan.
4. Compare task clarification and existing `risk-map.yml`/`test-map.yml`
   changes before adding an index.
5. If justified, name the helper `repo_index`, `context_index`, `kb_index`, or
   `dossier_index`, never Context Graph.

No item is currently met. Synthetic repositories may test a justified design,
but cannot create the missing product evidence.

## Preconditions for the separate module

A separate Context Graph additionally requires stable released ATLAS behavior,
real artifact history, repeated needs beyond one repository, and evidence that
the smaller helper boundary is insufficient. A locked decision must approve
its exact consumers, outputs, freshness model, privacy boundary, and repository
ownership.

## Research basis

- [Aider's repository map](https://aider.chat/docs/repomap.html) uses parsed
  symbols and a dependency graph to select repository context within a token
  budget. Aider is Apache-2.0. This proves that bounded repository maps are a
  real design pattern, but not that ATLAS currently needs one.
- [SCIP](https://github.com/scip-code/scip) (Apache-2.0) and
  [Kythe's schema](https://kythe.io/docs/schema/) (Apache-2.0 project) model
  semantic code identities and cross-references produced by language-aware
  indexers. Their precision comes with compiler/indexer and graph contracts far
  beyond a justified ATLAS helper, so they are rejected for current scope.
- [W3C PROV-O](https://www.w3.org/TR/prov-o/) is a W3C Recommendation for
  interoperable provenance using entities, activities, agents, and relations.
  ATLAS already records bounded local provenance; an ontology or RDF layer
  would add a subsystem without a demonstrated query, so it is rejected.

Sources and licenses were reviewed on 2026-07-13. No code, ontology, or schema
was copied.

## Re-entry decision

The next valid action is observation, not prototyping: capture real Dossier
misses in ordinary work. If two misses satisfy the gate, evaluate only the
small helper. Context Graph remains later than that experiment and only if the
helper is proven insufficient.
