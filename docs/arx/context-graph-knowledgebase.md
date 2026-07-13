# Context Graph / Knowledgebase

**Status: design layer only. No graph database. A documentation-only
`context-graph/` module repo was scaffolded on 2026-07-12 (owner
instruction); no implementation exists.**

## What it is

The Context Graph is the future local, node-oriented repo memory map that
lets the Dossier (and later Vigil / Memory Firewall / AgentLab) route agents
through the smallest sufficient context instead of rescanning everything.

It is NOT the Dossier:

```
Context Graph = stored repo memory/map (long-term)
Dossier       = task-specific packet compiled from repo + rules +
                knowledgebase + latest handoff (per-session, disposable)
```

## The knowledgebase today (file-backed v0 — already real)

The lightweight knowledgebase is deliberately just files:

```
docs/arx/decision-log.md        locked decisions and rejected scope
docs/arx/*.md                   ecosystem docs (this folder)
.atlas/sessions/*.json          session archive (per managed repo, v0.3)
.atlas/handoff/latest.md        compact continuity memory (v0.3)
governance files                rules.yml / risk-map.yml / test-map.yml
```

Deliberately NOT built: vector DB, embedding pipeline, RAG server, graph
database, cloud sync, semantic-search daemon, LLM-only graph extraction.

## Future machine-readable form (only after docs prove the shape)

```
.atlas/graph/nodes.yml
.atlas/graph/edges.yml
.atlas/graph/index.json
```

### Node schema draft

```yaml
nodes:
  - id: file:src/parser.py
    type: file            # file|test|rule|risk|session|decision|handoff|
                          # module|command|failure-pattern|future-feature
    title: src/parser.py
    risk: medium
    tags: [parser, core]
  - id: test:tests/test_parser_cycles.py
    type: test
    command: pytest tests/test_parser_cycles.py
```

### Edge schema draft

```yaml
edges:
  - {from: file:src/parser.py, to: test:tests/test_parser_cycles.py,
     type: requires}
  - {from: rule:parser-tests-required, to: file:src/parser.py,
     type: applies_to}
# edge types: produces|consumes|requires|blocks|warns_about|validates|
#             feeds|supersedes|related_to
```

## Future consumers

- **Dossier**: asks the graph for relevant files/tests/rules for a task.
- **Evidence**: verifies required tests via graph edges (beyond test-map).
- **Memory Firewall**: attaches failure patterns to nodes.
- **Vigil**: displays session history grouped by node/file/risk.
- **AgentLab**: validates graph-driven expectations in fixtures.

## Preconditions to build

1. ATLAS v1 shipped; session/handoff artifacts stable in real use.
2. The file-backed knowledgebase demonstrably insufficient (documented
   cases where the Dossier missed context the graph would have supplied).
3. A decision-log entry approving the build and the exact schema version.

Until then, everything above is a sketch, not a commitment.
