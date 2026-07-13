# Arx ecosystem map

Arx is a lightweight, local-first devtool ecosystem for making AI
coding-agent work safer, cheaper, more context-aware, and easier to verify.
Only ATLAS is implemented. Every future module is designed around artifacts
ATLAS creates: ATLAS produces the shared facts; future modules consume them.

## The map

```
Arx
│
├── ATLAS                       # implemented now (atlas/)
│   ├── Doctor                  # repo readiness report (atlas doctor)
│   ├── Dossier                 # context bundle (atlas context)
│   ├── Rules / Guard           # rules.yml consumed live by the guard
│   ├── Evidence Auditor        # deterministic post-run audit (atlas evidence)
│   ├── Sessions                # derived flat session records (v0.3)
│   └── Handoff                 # compact next-agent summary (v0.3)
│
├── Vigil                       # future: objective session/evidence reader
├── AgentLab                    # future: fixture-based validation of ATLAS
├── Memory Firewall             # future: repeated-failure warnings
└── Context Graph / Knowledgebase
                                # future: local repo memory map feeding Dossier
```

Details per module: `module-boundaries.md`. Artifact schemas:
`data-contracts.md`. Build order: `roadmap-v0-to-v1.md`.

## Core data flow

```
1. atlas doctor            -> repo readiness gaps
2. atlas context "task"    -> Dossier (.atlas/context/atlas-context.md)
3. Claude/Codex works      -> using repo instructions + Dossier
4. atlas evidence          -> evidence artifact + flat session JSON
5. atlas handoff           -> .atlas/handoff/latest.md
6. next agent reads        -> AGENTS.md/CLAUDE.md + Dossier (embeds latest
                              handoff) + evidence artifact
7. future modules consume  -> .atlas/sessions/*.json, .atlas/handoff/,
                              docs/arx/decision-log.md, governance files
```

## The continuity principle

Claude and Codex must not depend on private chat memory. The continuity
source of truth is repo-local:

```
git diff + evidence artifact + session record + handoff summary
+ Dossier + rules/test/risk maps
```

Optimized outcome: a fresh agent opens the repo cold, reads a small Dossier
with the latest handoff embedded, and continues the work without the user
re-explaining anything.

## Two memory types

- **Raw factual memory**: `.atlas/sessions/*.json` — machine archive; agents
  never read it by default; Vigil/Memory Firewall input.
- **Compact agent memory**: `.atlas/handoff/latest.md` — the only memory an
  agent loads by default, hard-capped in size.

## What keeps Arx lightweight

Every module obeys the same constraints: local files, git state, YAML/JSON/
Markdown, deterministic heuristics. No daemon, no server, no dashboard, no
vector DB, no cloud dependency, no runtime harness, no swarm, no subjective
scoring. ATLAS stays a narrow governance/evidence tool — the ecosystem grows
by adding *consumers of its artifacts*, not by widening ATLAS.

## Repo layout (Arx root)

```
C:\SideProjects\Arx
├── atlas/            nested git repo — the only implemented tool
├── blueprints/       sprint blueprints (flat 01-10 for ATLAS v0.3 + designs)
├── docs/arx/         ecosystem docs (this folder) + FABLE_LIVE_HANDOFF.md
└── docs/atlas/       ATLAS planning docs (architect report, current state)
```

Note: `Arx/docs/atlas/` (planning) is distinct from `Arx/atlas/docs/atlas/`
(product docs shipped with the tool). Never merge them.
