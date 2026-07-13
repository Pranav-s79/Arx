# Arx ecosystem map

Arx is a local-first ecosystem for making coding-agent work inspectable and
verifiable. This repository is its documentation-first control plane: it owns
module boundaries, shared contracts, readiness decisions, and sequence. It
does not orchestrate modules or contain their runtime code.

## Current map

```mermaid
flowchart TB
    Arx["Arx<br/>ecosystem control repository"]
    Atlas["ATLAS 1.0.0rc2<br/>implemented; release pending"]
    Doctor["Doctor"]
    Dossier["Dossier"]
    Guard["Rules / Guard"]
    Evidence["Evidence Auditor"]
    Sessions["Task lifecycle + Sessions"]
    Handoff["Handoff"]
    AgentLab["AgentLab<br/>research; gate not passed"]
    Vigil["Vigil<br/>standalone deferred"]
    Memory["Memory Firewall<br/>deferred"]
    Context["Context Graph<br/>deferred"]

    Arx --> Atlas
    Atlas --> Doctor
    Atlas --> Dossier
    Atlas --> Guard
    Atlas --> Evidence
    Atlas --> Sessions
    Atlas --> Handoff
    Atlas -. public CLI and artifacts .-> AgentLab
    Sessions -. real history required .-> Vigil
    Sessions -. real recurrence required .-> Memory
    Dossier -. repeated real misses required .-> Context
```

Only ATLAS has implementation. Dossier, Doctor, Guard, Evidence Auditor,
task lifecycle, bounded session inspection, and handoff are ATLAS features,
not separate modules. ATLAS is independently versioned and is not synonymous
with Arx.

Documentation-only local repositories exist for AgentLab, Vigil, Memory
Firewall, and Context Graph. They have no configured remotes and no product
code. The existence of a repository boundary does not satisfy an
implementation gate.

## Current data flow

```text
atlas init / install       -> copied, auditable project-local configuration
atlas task start           -> active task state + Dossier
Claude, Codex, or a human  -> works in the repository; ATLAS runs no agent
atlas evidence             -> evidence Markdown + schema-0.1 session record
atlas handoff              -> bounded latest handoff or explicit checkpoint
atlas sessions ...         -> read-only list/show/timeline over session records
future approved modules    -> consume public CLI behavior and approved contracts
```

The continuity source of truth is repository-local: Git state, governance
files, the Dossier, evidence, session records, and the latest handoff. Private
chat history is not a shared artifact.

Session JSON carries schema version `0.1`. Evidence and handoff Markdown do
not currently embed a format version; consumers must not guess one. See
[data-contracts.md](data-contracts.md).

## Evidence boundary

The ATLAS fixture corpus is explicitly synthetic. It can validate parsers,
known failure cases, CLI behavior, and cross-platform determinism. It is not
real session history and cannot demonstrate adoption, production reliability,
recurrence frequency, or the need for Vigil, Memory Firewall, or Context
Graph.

## Repository layout

```text
Arx/
├── README.md          public ecosystem entry point
├── docs/arx/          current ecosystem authority
├── docs/atlas/        preserved ATLAS architecture/planning history
└── blueprints/        preserved sprint/design history
```

The local workspace may also contain `atlas/`, `agentlab/`, `vigil/`,
`memory-firewall/`, and `context-graph/` as separate ignored Git
repositories. None is tracked inside the Arx repository.
