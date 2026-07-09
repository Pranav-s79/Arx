# Blueprint 2: Arx/ATLAS docs scaffold

## Builder

BUILDER: Claude Sonnet, working alone, cold start, cannot ask questions.

Why this builder fits:
Documentation authoring from two already-written source documents — no design decisions, no code.

## Goal

Create the Arx ecosystem's stable source-of-truth docs at the Arx root: five `docs/arx/` files and one `docs/atlas/architecture.md`, so future sessions (any model) can load the locked scope, naming, decisions, and continuity model without re-deriving them from chat history.

## Arx / ATLAS context the builder needs

- Arx is the ecosystem; ATLAS is the only implemented tool.
- ATLAS is a lightweight, copy-only installer of an agent-governance layer + deterministic evidence auditor for Claude Code and Codex. It is NOT a rules compiler (that is a documented future design), NOT an Agent OS, swarm, dashboard, runtime harness, or marketplace.
- Future modules — Vigil (objective session/evidence recorder), AgentLab (validation fixtures), Memory Firewall (repeated-failure prevention) — exist as docs only. Never create implementation folders for them.
- Current repo root: `C:\SideProjects\Arx` (a git repo tracking `docs/` + `blueprints/`; nested `atlas/` is a separate gitignored repo).
- This task creates documentation only, entirely at the Arx root. Do not touch `atlas/`.

## Files to read first

1. `docs/atlas/architect-report-v0.3.md` — the ratified decisions (§ header list), architecture (§6), backlog (§9), risks (§11). This is your primary source.
2. `ARX_Fable_Architect_Master_Prompt.md` — sections 1 (locked naming), 2 (locked ATLAS scope), 3 (constraints), 5 (continuity model), 6 (knowledgebase/Context Graph decision). Where it conflicts with the architect report (e.g. it assumes a compile pipeline and that Codex support is future), **the architect report wins** — it reflects the shipped repo and the owner's 2026-07-09 decisions.
3. `docs/atlas/current-state.md` — if it exists (produced by Blueprint 1); if not, note its absence and continue.
4. `atlas/README.md` and `atlas/ROADMAP.md` — read-only, to avoid contradicting shipped facts.

## Files to create or edit

Create exactly six files:

- `docs/arx/vision.md`
- `docs/arx/roadmap.md`
- `docs/arx/decision-log.md`
- `docs/arx/knowledgebase.md`
- `docs/arx/glossary.md`
- `docs/atlas/architecture.md`

## Must stay inside

- `docs/arx/` and `docs/atlas/` at the Arx root.

## Must not change

- Anything under `atlas/` (read-only).
- `blueprints/`, `docs/atlas/architect-report-v0.3.md`, `docs/atlas/current-state.md`, `ARX_Fable_Architect_Master_Prompt.md`, `.gitignore`.

## Stack/tools to respect

- GitHub-flavored Markdown, ~80-column prose wrap, terse factual tone matching `atlas/README.md`.
- Use real paths; never invent commands or files.

## Non-negotiables

- Keep local-first. No daemon/server/dashboard/vector DB/cloud dependency anywhere in the docs' plans.
- No subjective scoring (Vigil is objective recording only).
- Docs only — zero product code, zero new folders beyond the six files.
- Every doc must be ≤ ~120 lines. These are indexes and records, not essays.

## Data shapes / config shapes

Required content per file:

**`docs/arx/vision.md`** — What Arx is (ecosystem for safer/cheaper/verifiable AI-agent work); the public hierarchy exactly as: Arx → ATLAS (Doctor, Dossier, Rules, Evidence Auditor, Sessions, Handoff) with Vigil / AgentLab / Memory Firewall as future; the "build now vs future module" rule; the central pitch: "ATLAS gives Claude/Codex the right repo instructions before work, then verifies the diff after work — like CI for AI-agent work."

**`docs/arx/roadmap.md`** — Arx-level roadmap: ATLAS v0.2 shipped (summarize from `atlas/README.md`); v0.3 = continuity core (handoff, derived session records, Dossier hardening, Codex continuity validation); v0.4 = former ATLAS-ROADMAP v0.3 items (atlas update, CI matrix, skill linter) + gaps surfaced by v0.3; v0.5+ = optional live session capture hook (explicitly deferred); future modules with their preconditions (Vigil needs session records to exist; AgentLab needs fixtures design; Memory Firewall needs accumulated session logs). State that `atlas/ROADMAP.md` remains authoritative for the ATLAS product repo and this file is the ecosystem view.

**`docs/arx/decision-log.md`** — Table with columns: ID, Date, Decision, Why, Supersedes. Seed with these five entries dated 2026-07-09 (from the architect report's ratified decisions): D-001 keep the shipped copy model, compile pipeline is future-design-only; D-002 v0.3 = continuity core, ROADMAP v0.3 items slip to v0.4; D-003 Arx root is its own git repo, atlas/ nested and gitignored (anchored `/atlas/` pattern); D-004 sessions are derived records (schema v1 frozen in architect report §6), no live logging hook before v0.5+; D-005 session-schema additions require a new decision-log entry.

**`docs/arx/knowledgebase.md`** — The lightweight knowledgebase decision: what is deliberately NOT built (vector DB, embeddings, RAG server, graph DB, cloud sync); the file-backed version that IS the knowledgebase today (this decision log, these docs, `atlas` target-repo `.atlas/sessions/` + `.atlas/handoff/`); the future Context Graph concept (node/edge types copied from master prompt §6) marked "design sketch — no implementation planned"; the Dossier-vs-knowledgebase distinction (Dossier = per-task packet from `atlas context`; knowledgebase = long-term project memory).

**`docs/arx/glossary.md`** — One line each: Arx, ATLAS, Dossier (= the output of `atlas context`; note the naming collision with `atlas/docs/research/atlas-research-dossier.md`, which is an unrelated research document), Vigil, AgentLab, Memory Firewall, evidence artifact, session record, handoff summary, guard, governance files, layer, recipe, evidence gate.

**`docs/atlas/architecture.md`** — The shipped architecture in one page: copy-only install flow (`bin/atlas` → `install.sh` → backup → `manifest.lock.json` → auto-verify); the seven CLI commands + the planned `atlas handoff`; the layer anatomy (`.claude/`, `.codex/`, `.agents/`, `.atlas/scripts|evals`, governance files); the guard's three tiers with the `--allow-gated` vs `--require-evidence` distinction; the v0.3 continuity data flow (`context` → work → `evidence` (+ session record) → `handoff` → next agent's `context` embeds handoff); the two-docs-trees note (`Arx/docs/atlas/` = planning; `Arx/atlas/docs/atlas/` = shipped product docs — never merge).

## Step-by-step implementation plan

1. Read the four sources listed above; note any conflict between the master prompt and the architect report (report wins) for the decision-log "Why" column.
2. Write `docs/arx/glossary.md` first (it anchors terminology for the rest).
3. Write `docs/arx/vision.md`, then `docs/arx/roadmap.md`, then `docs/arx/decision-log.md`, then `docs/arx/knowledgebase.md`, each per the shapes above.
4. Write `docs/atlas/architecture.md` last, checking every CLI/command/path claim against `atlas/README.md` (and `docs/atlas/current-state.md` if present).
5. Re-read all six files once for cross-consistency (same version labels, same module names, no invented paths).

## Validation commands

```bash
# From C:\SideProjects\Arx
ls docs/arx/vision.md docs/arx/roadmap.md docs/arx/decision-log.md \
   docs/arx/knowledgebase.md docs/arx/glossary.md docs/atlas/architecture.md
git -C atlas status --short   # must show atlas untouched (only the pre-existing rules.yml edit)
```

## Definition of done

- [ ] All six files exist with the required content shapes.
- [ ] Decision log contains D-001 through D-005 dated 2026-07-09.
- [ ] No doc contradicts `atlas/README.md` about what v0.2 ships.
- [ ] No doc promises a daemon, server, dashboard, vector DB, cloud dependency, or subjective scoring.
- [ ] Every file is ≤ ~120 lines.
- [ ] Nothing under `atlas/` changed; no future-module implementation folders created.
- [ ] The two-docs-trees distinction is stated in `docs/atlas/architecture.md`.

## Evidence the builder must provide

At the end, the builder must report:

```text
Files changed:
Commands run:
Tests/checks passed:
Tests/checks not run and why:
Risks or assumptions:
Suggested next task:
```

## If something is unclear

Make the smallest safe assumption, write it at the top of the final output as:

```text
ASSUMPTION: ...
```

Then continue. Do not stall. Do not invent big new scope.
