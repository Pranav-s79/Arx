# ATLAS v0.3 Architect Report

> **Historical architecture checkpoint.** This report accurately records the
> 2026-07-09 v0.3 planning decision, but it is not current ATLAS or Arx status.
> Current ecosystem authority starts at `../../README.md` and
> `../arx/decision-log.md`; actual tested ATLAS repository behavior wins.

Date: 2026-07-09
Author: Fable 5 (architect pass — no product code written)
Scope decisions ratified by the project owner on 2026-07-09:

1. **Keep the shipped copy model.** v0.3 builds on the validated v0.2
   architecture (authored `layers/base/` copied at install; `rules.yml`
   consumed live by the guard). The `compile → .atlas/generated/ →
   review/apply` pipeline from the original planning prompt is a documented
   future design only.
2. **v0.3 = continuity core.** `atlas handoff`, `.atlas/handoff/latest.md`,
   flat derived session records under `.atlas/sessions/`, evidence→handoff
   generation, Claude↔Codex continuity docs/tests. The repo ROADMAP's
   previous v0.3 items (atlas update, CI matrix, skill linter) move to v0.4.
3. **Arx root is its own git repo** tracking `docs/` and `blueprints/`;
   nested `atlas/` keeps its own repo and is gitignored here.
4. **Sessions are derived, not captured live.** `atlas evidence` also emits a
   flat JSON session record from deterministic repo state. No PostToolUse
   logging hook before v0.5+ at the earliest.

---

## 1. Current repo state

```
C:\SideProjects\Arx            ← Arx root (this repo; ecosystem docs + blueprints)
├── .gitignore                 ignores atlas/ (own repo)
├── ARX_Fable_Architect_Master_Prompt.md
├── blueprints/                sprint blueprints (this architect pass)
├── docs/
│   ├── arx/                   ecosystem docs (to be written — Blueprint 2)
│   └── atlas/                 ATLAS planning docs (this report, current-state)
└── atlas/                     ← nested git repo, github.com/Pranav-s79/Atlas
    ├── bin/atlas              POSIX-sh CLI dispatcher (7 subcommands)
    ├── install.sh             copy-only installer
    ├── layers/base/           the single authored layer (v0.2.0)
    │   ├── CLAUDE.md AGENTS.md manifest.json
    │   ├── .claude/           settings.json, rules/ (2), skills/ (5), agents/ (3)
    │   ├── .codex/            config.toml, hooks.json, rules/ (2)
    │   ├── .agents/skills/    portable skill source (5)
    │   ├── .atlas/            rules.yml, risk-map.yml, test-map.yml,
    │   │                      scripts/ (9 stdlib-only .py), evals/verify.py,
    │   │                      context/, evidence/
    │   └── docs/atlas/        audit.md, safety-policy.md, what-was-installed.md
    ├── tests/                 4 shell tests + fixtures (incl. governance valid/invalid)
    ├── scripts/dogfood_repos.ps1
    ├── .github/workflows/ci.yml   Windows + Ubuntu
    └── docs/                  research dossier, validation plans, test plan,
                               ecosystem-boundaries, governance/evidence/context docs
```

Atlas git: 4 commits, v0.2 committed (`13569c4`). One uncommitted edit:
`layers/base/.atlas/rules.yml` adds a `doneDefinition` block whose comment
claims it is "surfaced in the Dossier (atlas context)" — **no script reads
`doneDefinition` yet**. Dangling config; resolved by Blueprint 6.

## 2. What v0.1/v0.2 already implements

- Copy-only install with timestamped backups + `manifest.lock.json`.
- Dual-target Claude Code + Codex from one authored source (since v0).
- Deterministic guard (`guard_precommand.py`): hard-block (secrets,
  destructive commands) / gated (push/deploy/publish, `--require-evidence`
  validates a sha256-diff-stamped artifact) / approval-required tiers;
  additive-only extension via `rules.yml`.
- Governance files (`rules.yml`, `risk-map.yml`, `test-map.yml`) parsed by
  stdlib-only `atlas_yaml_lite.py`.
- `atlas doctor` (0–100 readiness report), `atlas context` (~120-line
  disposable context pack ≈ proto-Dossier), `atlas evidence`
  (`.atlas/evidence/evidence-latest.md` with diff hash, risky paths,
  suggested tests, approval checklist).
- `atlas verify` setup evals (7 checks), `atlas audit`, token-budget checker,
  3 output summarizers, 5 loop skills, 3 read-only reviewer agents.
- Real validation: 4 shell tests, 17-step CI on Windows+Ubuntu, dogfood
  against 5 public repos.

## 3. Gaps against locked ATLAS scope

| Locked responsibility | Status |
|---|---|
| Generate/maintain repo instructions | Static authored copies; fine for now |
| Compile rules → native agent formats | **Deferred by decision** (future design doc only) |
| Dossier / context packs | Partial: `atlas context` exists; lacks doneDefinition, required-tests-for-task, excluded-context notes, latest-handoff section |
| Evidence audit | Solid core; lacks session-record emission and unsupported-claims/scope-creep surfacing |
| Flat local session logs | **Missing** — v0.3 |
| Handoff summaries | **Missing** — v0.3 |

## 4. What is too Claude-specific

Less than the planning prompt assumed. Remaining asymmetries:

- Reviewer subagents exist only as `.claude/agents/` (Codex has no direct
  equivalent; acceptable, document it).
- Hook enforcement parity on Codex (`.codex/hooks.json`) is asserted but its
  real-world firing is less validated than Claude's; Codex also ignores
  project `.codex/` in untrusted projects (already documented in SECURITY.md).
- Continuity artifacts must be plain Markdown/JSON so both agents (and
  humans) consume them identically — the v0.3 designs below are agent-neutral
  by construction.

## 5. What must be refactored before deeper Codex work

Minimal. The only shared-logic concern: `atlas_context.py` and
`atlas_evidence.py` each re-derive git state and governance data. v0.3 adds a
third consumer (`atlas_handoff.py`). Rather than a big refactor, extract one
small shared helper module (`atlas_common.py`, stdlib-only) for: git facts
(branch, HEAD, status, diff summary), governance loading, and artifact paths.
No package restructure, no adapters/ tree — the copy model doesn't need one.

## 6. Lightweight architecture recommendation (v0.3)

Three additions, all inside `layers/base/.atlas/scripts/`, all stdlib-only:

1. `atlas_common.py` — shared git/governance/paths helpers (extraction, not
   new behavior).
2. `atlas_evidence.py` gains session-record emission: every run also writes
   `.atlas/sessions/<UTC-timestamp>.json` (schema in §9/Blueprint 4).
3. `atlas_handoff.py` + `atlas handoff` CLI subcommand — reads the latest
   session record + evidence artifact, writes `.atlas/handoff/latest.md`
   (fixed section skeleton, hard line cap, agent-neutral).

Consumption path: next agent reads `CLAUDE.md`/`AGENTS.md` → runs
`atlas context` (which now embeds the latest handoff if present) → works →
runs `atlas evidence` (which emits the session record) → runs
`atlas handoff`. No daemon, no watcher, no state beyond flat files.

Session record schema (v1, per owner decision):

```json
{
  "schemaVersion": 1,
  "timestamp": "2026-07-09T21-14-03Z",
  "task": "<--task string or null>",
  "agent": "<--agent string or null>",
  "gitBranch": "main",
  "commitBefore": "<sha or null>",
  "commitAfter": "<sha or null>",
  "changedFiles": ["..."],
  "evidenceResult": "generated | warnings",
  "missingSuggestedTests": ["..."],
  "riskyFilesTouched": [{"path": "...", "risk": "high", "reason": "..."}],
  "policyWarnings": ["..."],
  "evidencePath": ".atlas/evidence/evidence-latest.md",
  "handoffPath": ".atlas/handoff/latest.md | null"
}
```

## 7. Proposed folder/file structure (target repo after v0.3 install)

Unchanged from v0.2 except two new directories and their outputs:

```
.atlas/
├── sessions/                 flat derived records, one JSON per evidence run
│   └── <timestamp>.json
└── handoff/
    └── latest.md             compact agent-neutral handoff (hard line cap)
```

Arx-root docs to create (Blueprint 2): `docs/arx/{vision,roadmap,
decision-log,knowledgebase,glossary}.md`, `docs/atlas/architecture.md`.
Note the deliberate namespace split: `Arx/docs/atlas/` = planning/architecture
docs about ATLAS; `Arx/atlas/docs/atlas/` = product docs shipped with the
tool. Do not merge them.

## 8. Proposed CLI surface (v0.3)

```
atlas install --recipe base [--target DIR]      (unchanged)
atlas verify [DIR]                               (unchanged)
atlas list                                       (unchanged)
atlas audit [DIR]                                (unchanged)
atlas doctor [DIR]                               (unchanged)
atlas context [DIR] [--task T] [--out PATH]      (+ embeds latest handoff, doneDefinition)
atlas evidence [DIR] [--command C] [--out P]
               [--task T] [--agent A]            (+ emits session record)
atlas handoff [DIR] [--out PATH]                 NEW
```

Explicitly not added: `serve`, `start`, `dashboard`, `swarm`, `autopilot`,
`sessions list` (deferred — `ls .atlas/sessions/` suffices until Vigil).

## 9. v0.3 sprint plan (blueprint order)

| # | Blueprint file | Content | Builder |
|---|---|---|---|
| 1 | `01-current-state-report.md` | Precise v0.2 current-state doc (`docs/atlas/current-state.md`) | Claude Sonnet |
| 2 | `02-arx-docs-scaffold.md` | Arx ecosystem docs scaffold | Claude Sonnet |
| 3 | `03-shared-helpers-extraction.md` | `atlas_common.py` extraction, zero behavior change | Claude Sonnet |
| 4 | `04-evidence-session-records.md` | Session-record emission from `atlas evidence` | Claude Sonnet |
| 5 | `05-handoff-command.md` | `atlas_handoff.py` + CLI + tests | Claude Sonnet |
| 6 | `06-dossier-hardening.md` | `atlas context`: doneDefinition, handoff embed, excluded-context notes | Claude Sonnet |
| 7 | `07-codex-continuity-validation.md` | Claude↔Codex continuity docs + tests (no new adapter code) | Claude Sonnet |
| 8 | `08-future-compile-pipeline-design.md` | Docs-only: the deferred generated/apply design | Claude Sonnet |
| 9 | `09-agentlab-fixture-design.md` | Docs-only: first 2–3 validation fixtures | Claude Sonnet |
| 10 | `10-memory-firewall-design.md` | Docs-only: frequency/rule-based future design | Claude Sonnet |

## 10. Codex-readiness plan (v0.3 → v0.4)

v0.3 (Blueprint 7): prove, with a repeatable test, that a Codex session can
cold-start from `AGENTS.md` + `atlas context` output + `handoff/latest.md`
alone; document `.codex/hooks.json` enforcement reality and its trust-mode
limits. v0.4: `atlas update` reconciliation, broader CI matrix, skill
linter (former ROADMAP v0.3), plus any Codex gaps Blueprint 7 surfaces.

## 11. Risks / scope-creep warnings

- **Session schema creep** → Vigil temptation. v1 schema is frozen above;
  additions require a decision-log entry.
- **Handoff becoming a memory system.** `latest.md` is hard-capped; agents
  never read `sessions/*.json` by default.
- **Docs-tree confusion** (two `docs/atlas/` trees — see §7 note).
- **Version-label confusion**: the planning prompt's "v0.2" is the repo's
  v0.3. All blueprints say "v0.3".
- **Dangling config**: uncommitted `doneDefinition` in `rules.yml` references
  unimplemented behavior; Blueprint 6 implements it, and the edit should not
  be committed to the Atlas repo before that (or commit with an honest
  "advisory, not yet surfaced" comment).
- **Hidden compile-pipeline resurrection**: Blueprint 8 is docs-only; any
  builder writing `.atlas/generated/` code is off-blueprint.

## 12. Validation strategy

- New `tests/test_handoff_and_sessions.sh`: run evidence → assert session
  JSON exists and parses (python -m json.tool), run handoff → assert
  `latest.md` exists with required sections and under the line cap; re-run →
  assert deterministic overwrite behavior.
- Extend `verify.py` with an 8th check only if handoff/sessions dirs ship in
  the layer (they do, as empty dirs) — otherwise keep verify at 7.
- Extend `tests/test_context_and_evidence.sh` for doneDefinition + handoff
  embedding in `atlas context`.
- CI: add the new test script to `.github/workflows/ci.yml` on both OSes.
- Dogfood: re-run `scripts/dogfood_repos.ps1` and manual continuity walkthrough
  (Claude session → evidence → handoff → fresh Codex session) logged in
  `docs/validation/atlas-v0.3-validation-plan.md`.
