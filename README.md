# Arx

Arx is the ecosystem-level control repository for a family of local-first
tools that make coding-agent work easier to inspect and verify. This
repository owns ecosystem architecture, module boundaries, artifact
contracts, readiness decisions, and build order. It does not contain module
runtime code.

[ATLAS](https://github.com/Pranav-s79/Atlas) is the first implemented Arx
module. It is independently versioned and currently at `1.0.0rc2`: the
implementation and release preparation exist, while public release and
package publication remain pending and are outside the current work.

## Ecosystem status

| Boundary | Status | Repository |
|---|---|---|
| Arx | Control repository foundation | [Pranav-s79/Arx](https://github.com/Pranav-s79/Arx) |
| ATLAS | Implemented; release/publishing pending | [Pranav-s79/Atlas](https://github.com/Pranav-s79/Atlas) |
| Dossier | Implemented ATLAS feature, not a module | ATLAS |
| AgentLab | Research; Phase 0 formally NO-GO | No GitHub repository established |
| Vigil | Deferred; ATLAS already provides bounded session inspection | No GitHub repository established |
| Memory Firewall | Deferred pending real recurrence evidence | No GitHub repository established |
| Context Graph | Deferred pending repeated real Dossier misses | No GitHub repository established |

Local documentation-only repositories exist for the four future module
boundaries. They are separate Git repositories, have no configured remotes,
and contain no product implementation. Their copied design notes are
historical snapshots; this Arx repository remains authoritative for
ecosystem policy and readiness.

```mermaid
flowchart TB
    Arx["Arx control repository<br/>architecture, contracts, readiness"]
    Atlas["ATLAS<br/>implemented; release pending"]
    Dossier["Dossier<br/>ATLAS feature"]
    AgentLab["AgentLab<br/>research"]
    Vigil["Vigil<br/>deferred"]
    Memory["Memory Firewall<br/>deferred"]
    Context["Context Graph<br/>deferred"]

    Arx --> Atlas
    Atlas --> Dossier
    Atlas -. artifacts and public CLI .-> AgentLab
    Atlas -. session artifacts .-> Vigil
    Atlas -. real session history required .-> Memory
    Dossier -. repeated real misses required .-> Context
    Arx -. gates and contracts .-> AgentLab
    Arx -. gates and contracts .-> Vigil
    Arx -. gates and contracts .-> Memory
    Arx -. gates and contracts .-> Context
```

## Maturity model

The registry uses five deliberately small maturity values:

- `implemented`: working module behavior exists.
- `release-pending`: implemented, but the current public release or
  publication checkpoint is incomplete.
- `prototype`: bounded experimental behavior exists and is not stable.
- `research`: evidence and boundary work only.
- `deferred`: a documented gate currently prevents implementation.

Maturity follows tested repository behavior first, then locked decisions and
versioned contracts. A directory, design document, synthetic corpus, or CI
fixture does not make a module implemented.

## Evidence policy

Synthetic fixtures can prove deterministic mechanics: parsing, schema
rejection, malformed inputs, path portability, and repeatable expected
outputs. They cannot prove adoption, production reliability, real recurring
failures, standalone product need, security guarantees, or savings in real
projects. Those claims require labeled, non-synthetic usage evidence.

## Control documents

- [Ecosystem map](docs/arx/ecosystem-map.md)
- [Module boundaries](docs/arx/module-boundaries.md)
- [Shared artifact contracts](docs/arx/data-contracts.md)
- [Locked decision log](docs/arx/decision-log.md)
- [Module registry](docs/arx/modules.yml)
- [Readiness matrix](docs/arx/module-readiness.md)
- [AgentLab readiness assessment](docs/arx/agentlab-readiness-assessment.md)
- [Agent validation research](docs/research/agent-validation-landscape.md)
- [Vigil readiness](docs/arx/vigil-readiness.md)
- [Memory Firewall readiness](docs/arx/memory-firewall-readiness.md)
- [Context Graph readiness](docs/arx/context-graph-readiness.md)
- [Next-module sequence](docs/arx/next-module-sequence.md)
- [Architecture reconciliation record](docs/arx/architecture-reconciliation.md)
- [Roadmap](docs/arx/roadmap-v0-to-v1.md)

ATLAS product documentation lives in the ATLAS repository. The `docs/atlas/`
tree here and the committed blueprints are preserved architecture history;
they do not override tested ATLAS behavior.
