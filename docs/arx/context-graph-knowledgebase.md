# Context Graph / Knowledgebase

**Status: deferred design. A clean local documentation-only repository exists
at `context-graph/`; it has no remote, graph, index, or implementation.**

## Boundary

The proposed Context Graph is long-term repository mapping. The Dossier is a
bounded, disposable ATLAS output for one task. They are not interchangeable:

```text
Context Graph = potential stored mapping, only after a proven need
Dossier       = implemented per-task packet from current repository facts
```

## What exists today

Arx architecture documents, governance maps, ATLAS session/evidence/handoff
contracts, and Git repository state exist as flat files. They form available
project records; they are not a validated context-routing knowledgebase.
`atlas context` does not currently consume `docs/arx/`, a graph, or a
repository index.

No non-synthetic session archive or documented real Dossier miss was found in
scope on 2026-07-12.

## Historical design sketch

Prior planning proposed file/test/rule/risk/session/decision nodes and
`requires`, `applies_to`, `produces`, `consumes`, and `supersedes` edges under
`.atlas/graph/`. That sketch is preserved in the pre-normalization commit and
nested documentation snapshot. It is not an approved schema or path layout.

## Preconditions for even a small internal index

1. Record at least two independent, real Dossier misses of the same causal
   class. Each record identifies the task/session, needed path or relation,
   available inputs, expected and actual Dossier output, human-confirmed
   impact, and why clarification or current governance maps were insufficient.
2. Deterministic replay proves a file-backed index would surface the required
   pointer within the Dossier's content cap without reading secrets.
3. Freshness is tied to deterministic repository state.
4. A locked decision approves the smallest exact schema.
5. The helper is named `repo_index`, `context_index`, `kb_index`, or
   `dossier_index`, never Context Graph.

Synthetic repositories can prove mechanics of an already-justified index.
They cannot supply the real misses that justify one.

## Additional Context Graph preconditions

A separate Context Graph requires stable released ATLAS behavior, real
artifact history, and evidence that the smaller internal index boundary is
insufficient. Until then, do not create `.atlas/graph/`, node/edge schemas, a
graph database, embeddings, vector search, RAG, cloud memory, or a universal
context layer.
