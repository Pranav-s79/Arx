# Arx decision log

Locked strategic decisions. Future builders must respect these; superseding
a decision requires a new entry that names what it replaces.

| ID | Date | Decision | Reason | Supersedes |
|----|------|----------|--------|------------|
| D-001 | 2026-07-09 | Keep the shipped v0.2 copy model: config authored in `layers/base/`, copied at install; `rules.yml` consumed live by the guard. The compile → `.atlas/generated/` → review/apply pipeline is a documented future design only (`docs/atlas/future-compile-pipeline.md` planned; `blueprints/08`). | v0.2 is validated and working; nothing is derived per-repo yet, so there is nothing to compile. Rejected: full compile pipeline now (rewrites a working core). | — |
| D-002 | 2026-07-09 | ATLAS v0.3 = continuity core: `atlas handoff`, `.atlas/handoff/latest.md`, derived session records, Dossier handoff embedding, Claude↔Codex continuity docs/tests. Former ROADMAP v0.3 items (atlas update, CI matrix, skill linter) move to v0.4. | Cross-agent continuity is ATLAS's immediate value. Rejected: merging both scopes (drift risk). | — |
| D-003 | 2026-07-09 | Arx root is its own git repo tracking `docs/` + `blueprints/`; nested `atlas/` keeps its own repo and is gitignored (anchored `/atlas/`). | Ecosystem docs separate from product code; atlas already has a GitHub remote. | — |
| D-004 | 2026-07-09 | Sessions are derived records written by `atlas evidence` from git + evidence state. No PostToolUse/live logging hooks before v0.5+ (and only with explicit approval). | Continuity needs zero runtime footprint; hooks add privacy/size/fragility before Arx needs telemetry. Rejected: live JSONL logging hook. | — |
| D-005 | 2026-07-09 | Shared artifact schemas are versioned; any schema change requires a new decision-log entry. | Future modules depend on these contracts. | — |
| D-006 | 2026-07-09 | Session record schema `0.1` is the nested shape in `data-contracts.md` §1 (git/task/agent/tests/evidence/handoff objects), per `ARX_Full_Ecosystem_Implementation_Blueprint.md` §5.1, with one deviation: `changedFiles[].riskReason` instead of `matchedRules` (risk-map entries have no rule ids). | The ecosystem blueprint supersedes the earlier flat draft (architect report §6); no code existed yet, so no behavior broke. | D-004's schema sketch |
| D-007 | 2026-07-09 | Dossier stays a single file (`.atlas/context/atlas-context.md`) through v0.3; the multi-file `.atlas/context/latest/` layout is a Dossier v0.4+ design. | Repo behavior wins over planning docs; v0.2 ships and tests the single file. | — |
| D-008 | 2026-07-09 | No auto-commits. Nothing is committed in either repo without explicit owner approval. | Owner instruction (implementation phase). | — |
| D-009 | 2026-07-09 | Naming and scope locks: Arx = ecosystem; ATLAS stays narrow (no Agent OS/swarm/harness/dashboard/IDE/marketplace); Vigil is objective-only (no subjective scores); future modules start inside ATLAS's CLI (`atlas sessions|lab|memory`) and split out only when proven. | Prevents scope creep; keeps the safety-first brand honest. | — |
| D-010 | 2026-07-09 | Handoff hard cap is 80 lines (raised from the 60-line draft) to fit the required read-first and continuation-prompt sections. | New mandatory sections; still Dossier-embeddable (embed is first 20 lines). | blueprint 05 draft |

## Standing scope exclusions (all modules)

No daemon, server, dashboard, vector DB, cloud dependency, runtime harness,
swarm orchestration, subjective scoring, benchmark leaderboards, or global
cross-repo memory. MCP stays off by default in ATLAS-managed repos.
