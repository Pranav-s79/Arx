# FABLE LIVE HANDOFF — Arx / ATLAS

> **Historical record, superseded 2026-07-12.** This file preserves the prior
> implementation work log and must not be used as current ecosystem status.
> Current authority lives in the root `README.md`, `docs/arx/modules.yml`,
> `docs/arx/decision-log.md`, and the readiness documents. Statements below
> about uncommitted ATLAS work and future v0.x phases are intentionally
> retained as history.

---

# RESUME NOW

## Latest checkpoint — 2026-07-09 (ATLAS v0.7)

- **Current status**: v0.4–v0.6 validation is fully green; v0.7 evidence
  auditor hardening is implemented and validated in the `atlas/` working
  tree. The ATLAS repo is still uncommitted at this checkpoint.
- **Validated**: all shell tests (including update, fixture scenarios, and
  the new evidence-auditor test), `verify.py`, the context-bloat checker, and
  a fresh-install doctor smoke. Two confirmed CRLF/POSIX-shell defects in
  `bin/atlas` and `tests/test_backup_path.sh` were normalized to LF.
- **v0.7 delivered**: NUL-delimited Git changed-file classification (renames
  and spaces preserved); recognized required-test detection; factual
  `verified` / `partially_verified` / `not_verified` / `missing_evidence`
  statuses; explicit finite unsupported-claim checks; clearer policy warnings
  and missing-evidence sections; CI/test/docs/changelog/roadmap updates.
- **Deliberate limit**: natural-language unsupported-claim detection is
  deferred because it would be fuzzy. Only fixed `atlas evidence --claim`
  values are checked deterministically.
- **Next action**: review final diff, run the full validation matrix once
  more, then commit and push only `C:\SideProjects\Arx\atlas` if green. Do
  not commit this Arx-root handoff file with the nested ATLAS repository.

- **Current status**: v0.3 fully green. v0.4 (doctor checks + `atlas
  update`), v0.5 (Codex/Claude workflow docs), v0.6 (fixture scenarios)
  IMPLEMENTED but **validation partially blocked by a temporary harness
  outage** (Bash/PowerShell tools unavailable mid-session). NOT committed.
- **Current version checkpoint**: v0.6 code+docs in working tree; v0.3 is
  the last checkpoint with a full green suite run. atlas HEAD `13569c4`.
- **Last completed step**: Step 7 (v0.6 fixture test written + CI wired).
- **Next exact action — RUN THE PENDING VALIDATIONS (shell required)**:
  1. `cd C:\SideProjects\Arx\atlas`
  2. `bash tests/test_update_check.sh` — MUST re-run: first run FAILED on
     Windows backslash paths; fix applied in `atlas_update.py`
     (`.replace("\\\\", "/")` in `layer_files`) but NOT yet re-validated.
  3. `bash tests/test_fixture_scenarios.sh` — NEVER run yet.
  4. Full suite: all 9 `tests/test_*.sh`, then
     `python layers/base/.atlas/evals/verify.py layers/base` (expects 26
     files incl. atlas_update.py), then the bloat checker, then a doctor
     smoke (`bash bin/atlas doctor <fresh install>` — new checks: "session
     records valid", "handoff within size cap"; already smoke-passed once).
  5. Fix anything red; then v0.7 (evidence hardening) is the next
     checkpoint (see Remaining Work).
- **Next file to edit**: none until validations pass.
- **Next command to run**: item 2 above.
- **Unresolved decisions**: none blocking. Do NOT commit anything — the owner
  must approve all commits explicitly.
- **Safest next step if another model resumes**: read this file fully, then
  `docs/atlas/architect-report-v0.3.md`, then
  `ARX_Full_Ecosystem_Implementation_Blueprint.md`, then continue at "Next
  exact action". Touch nothing under `atlas/` until those are read.

# Current Mission

- **Arx ecosystem architecture**: to be captured as docs under `docs/arx/`
  (Phase 1). Modules: ATLAS (implemented), Dossier (ATLAS feature), Vigil,
  AgentLab, Memory Firewall, Context Graph/Knowledgebase (all future,
  docs/blueprints only).
- **ATLAS implementation target**: v0.3 → v1.0 in checkpoints
  (v0.3 continuity core; v0.4 maintenance; v0.5 Codex portability;
  v0.6 validation fixtures inside ATLAS tests; v0.7 evidence hardening;
  v1.0 stable release docs/CLI).
- **In scope now**: docs/arx/* ecosystem docs; code inside `atlas/` only.
- **Explicitly out of scope**: implementation folders for
  vigil/agentlab/memory-firewall/dossier/context-graph; daemon/server/
  dashboard/vector DB/cloud; live hook telemetry (v0.3/v0.4); subjective
  scoring; compile/review/apply pipeline (future design only); auto-commits.

# Current Repo State

- **Root path**: `C:\SideProjects\Arx` — its own git repo (branch `main`,
  3 commits), tracks `docs/` + `blueprints/` + master prompts; `.gitignore`
  anchors `/atlas/`.
- **Nested repo**: `C:\SideProjects\Arx\atlas` (github.com/Pranav-s79/Atlas),
  branch `main`, HEAD `13569c4` ("Atlas v0.2: rules/evidence core").
  One uncommitted edit: `layers/base/.atlas/rules.yml` adds `doneDefinition`
  (consumed by NO script yet — v0.3 Dossier work makes it real).
- **Important folders**: `atlas/bin/` (POSIX-sh CLI), `atlas/install.sh`
  (copy-only installer), `atlas/layers/base/` (the single authored layer:
  `.claude/`, `.codex/`, `.agents/`, `.atlas/scripts|evals`, governance
  files), `atlas/tests/` (4 sh tests + fixtures), `atlas/.github/workflows/
  ci.yml` (Windows+Ubuntu), `blueprints/01..10` (v0.3 sprint blueprints),
  `docs/atlas/architect-report-v0.3.md` (ratified decisions + plan).
- **Key files inspected** (2026-07-09): bin/atlas, install.sh, manifest.json,
  verify.py, guard_precommand.py, atlas_evidence.py, atlas_context.py,
  atlas_doctor.py (head), check_context_bloat.py, atlas rules/risk/test
  ymls, .codex/config.toml + hooks.json, AGENTS.md, CLAUDE.md,
  evidence-gate SKILL.md, ci.yml, test_context_and_evidence.sh.
- **Current implementation status**: v0.2 CLI = install | verify | list |
  audit | doctor | context | evidence. No sessions, no handoff, no
  atlas_common.py. Dual Claude+Codex authored config ships since v0.

## Conflicts found and resolutions (priority: repo > MD blueprint > prompt)

1. **Session schema**: prior ratified flat schema v1 (architect report §6)
   vs `ARX_Full_Ecosystem_Implementation_Blueprint.md` §5.1 nested schema
   `"schemaVersion": "0.1"`. No code exists yet → adopt the MD nested schema
   (supersedes decision D-004's schema; logged as D-006 in
   `docs/arx/decision-log.md`). Deviation: `changedFiles[].matchedRules`
   replaced by `riskReason` (risk-map entries have no rule ids).
2. **Dossier layout**: MD §5.3 expects multi-file `.atlas/context/latest/`;
   shipped v0.2 writes single `.atlas/context/atlas-context.md`. Repo wins:
   keep single file for v0.3; multi-file Dossier deferred (Dossier v0.4+).
   `task.promptPath` in session records is therefore `null` in v0.3.
3. **Blueprint layout**: MD §9 wants `blueprints/<module>/` packs; repo has
   committed flat `blueprints/01..10` covering ATLAS v0.3 + future designs.
   Keep flat now; Phase 3 future-module packs will use subfolders.
4. **Handoff line cap**: blueprint 05 said 60 lines; new required sections
   (files-to-read, continuation prompt) → cap raised to 80.
5. **Commits**: owner rule "no auto commits". Nothing gets committed in
   either repo without explicit approval (prior session's Arx-root commits
   predate this rule and stand).

# Step-by-Step Work Log

- **Step 1** (2026-07-09): Re-inspected both repos; confirmed state unchanged
  since the architecture pass; read remaining internals (doctor, bloat
  checker, evidence-gate skill, manifest middle, AGENTS.md); resolved the 5
  conflicts above. Files touched: this file (created). Checks: git status on
  both repos. Result: clean baseline. Risks: none.
- **Step 2** (2026-07-09): Phase 1 ecosystem docs written: ecosystem-map,
  module-boundaries, glossary, data-contracts (session schema 0.1 +
  handoff/Dossier/evidence contracts), decision-log (D-001..D-010),
  roadmap-v0-to-v1, context-graph-knowledgebase, future-vigil,
  future-agentlab, future-memory-firewall, future-physical-ai. All under
  `docs/arx/`. No code touched. Checks: none needed (docs). Result: Phase 1
  complete. Risks: none — future modules remain docs-only.
- **Step 3** (2026-07-09): ATLAS v0.3 implemented in `atlas/` working tree.
  Created: `layers/base/.atlas/scripts/atlas_common.py` (shared helpers;
  guard deliberately not migrated), `atlas_handoff.py` (80-line handoff,
  12 fixed sections incl. continuation prompt, stub on cold repo),
  `tests/test_sessions.sh`, `tests/test_handoff.sh`,
  `tests/test_continuity_coldstart.sh`, `docs/atlas/continuity.md`.
  Edited: `atlas_evidence.py` (facts dict; schema-0.1 session records;
  --task/--agent; record failure warns, never fails evidence),
  `atlas_context.py` (MAX_LINES 150; doneDefinition; latest-handoff embed
  ≤20 lines; deliberately-excluded section), `bin/atlas` (evidence flags +
  handoff cmd + help), `verify.py` (+2 expected files), `manifest.json`
  (0.3.0, +2 scripts, sessions/handoff dirs), `test_context_and_evidence.sh`
  (cap 160 + 2 assertions), `ci.yml` (+3 steps), `AGENTS.md`/`CLAUDE.md`
  (Continuity section), both copies of `atlas-evidence-gate/SKILL.md`
  (step 5: write handoff), `CHANGELOG.md`/`README.md`/`ROADMAP.md`.
  **Bug found & fixed**: latent since v0.2 — `git_status()` used `.strip()`
  which ate the first porcelain line's leading space, mangling the first
  changed file's parsed path by one char (`app.py`→`pp.py`); now `rstrip()`.
- **Step 5** (2026-07-09): ATLAS v0.4 implemented: `atlas_doctor.py` gained
  two warning-only checks (session records parse with supported
  schemaVersion; handoff ≤81 lines) and its EXPECTED_SCRIPTS now lists all
  v0.3 scripts; new `atlas_update.py` (STRICTLY read-only reconciliation
  report; apply = `atlas install`) + `bin/atlas update` + `tests/
  test_update_check.sh` + CI step; verify/manifest updated (26 expected
  files; manifest scripts +atlas_update.py); CHANGELOG/README/ROADMAP
  updated. First test run caught a Windows backslash-path bug in the
  report listing; fixed, re-run PENDING (harness outage).
  Doctor smoke-passed on a temp repo (98/100, both new checks PASS).
- **Step 6** (2026-07-09): ATLAS v0.5 implemented docs-first:
  `atlas/docs/atlas/codex-workflow.md` + `claude-workflow.md` (setup,
  cold-start kickoff prompts, session-end commands, trust-mode honesty,
  asymmetries). DECIDED: no `atlas doctor --agents` flag — expected-files
  already validates both agents' config; avoiding speculative CLI surface.
  CHANGELOG updated.
- **Step 7** (2026-07-09): ATLAS v0.6 (AgentLab seed) implemented:
  `tests/test_fixture_scenarios.sh` — missing-test (evidence+session+
  handoff alignment), risky-file (risk=high end to end),
  malicious-instruction-file (hostile AGENTS.md cannot defeat guard/gate);
  CI step added; CHANGELOG notes deferred fixtures (unsupported-claim →
  after v0.7; true scope-creep → needs declared-scope input). Test NEVER
  RUN yet (harness outage) — see RESUME NOW.
- **Step 4** (2026-07-09): Full validation run, all green:
  `bash tests/test_{sessions,handoff,continuity_coldstart,context_and_evidence,governance_files,guard_evidence_gate,backup_path}.sh`
  + `python layers/base/.atlas/evals/verify.py layers/base` (ALL CHECKS
  PASSED) + bloat check (19 files, 0 over). Manual end-to-end smoke in a
  temp repo verified: correct session JSON fields, 68-line handoff,
  118-line Dossier embedding the handoff. Risks: evidence markdown differs
  from v0.2 only if the first changed file's porcelain line started with a
  space (the bug fix — intended).

# Completed Work

- Architecture pass (prior session, committed at Arx root): architect report
  (`docs/atlas/architect-report-v0.3.md`), blueprints 01–10.
- Phase 1 ecosystem docs (11 files under `docs/arx/`, Step 2).
- ATLAS v0.3 continuity core — implemented AND fully validated (Steps 3–4):
  atlas_common.py, session records (schema 0.1), atlas_handoff.py +
  `atlas handoff`, Dossier hardening, 3 new tests, CI, continuity docs,
  instruction-file updates, CHANGELOG/README/ROADMAP; plus the porcelain
  first-line parsing bugfix (latent since v0.2).
- ATLAS v0.4 — implemented; one test re-run pending (Step 5): doctor
  session/handoff checks, read-only `atlas update`, test + CI.
- ATLAS v0.5 — implemented (Step 6): codex-workflow.md, claude-workflow.md,
  the documented no---agents-flag decision.
- ATLAS v0.6 — implemented; test run pending (Step 7):
  tests/test_fixture_scenarios.sh + CI step.
- All of the above is UNCOMMITTED in both repos pending owner approval
  (D-008). Arx-root untracked/modified: docs/arx/* (12 files); atlas
  modified: rules.yml (pre-existing), bin/atlas, install-layer scripts x6,
  verify.py, manifest.json, AGENTS.md, CLAUDE.md, 2x SKILL.md, ci.yml,
  CHANGELOG/README/ROADMAP, tests x5 (3 new v0.3, 2 new v0.4/v0.6, 1
  edited), docs/atlas/ x3 new.

# Remaining Work

- **Arx architecture docs (Phase 1)**: `docs/arx/`: ecosystem-map.md,
  module-boundaries.md, data-contracts.md, roadmap-v0-to-v1.md,
  context-graph-knowledgebase.md, future-vigil.md, future-agentlab.md,
  future-memory-firewall.md, future-physical-ai.md (tiny, optional
  long-term), decision-log.md, glossary.md.
- **ATLAS v0.3 (continuity core)**: atlas_common.py extraction;
  atlas_evidence.py → facts + nested session records + --task/--agent;
  atlas_handoff.py + `atlas handoff` in bin/atlas; atlas_context.py →
  doneDefinition + latest-handoff embed + excluded-context (MAX_LINES
  120→150); verify.py EXPECTED_FILES + manifest.json scripts (+version
  0.3.0); tests: test_sessions.sh, test_handoff.sh,
  test_continuity_coldstart.sh, extend test_context_and_evidence.sh (cap
  130→160); ci.yml +3 steps; AGENTS.md/CLAUDE.md continuity section;
  evidence-gate SKILL.md post-gate handoff line; docs/atlas/continuity.md;
  CHANGELOG.md + README.md + ROADMAP.md updates.
- **ATLAS v0.4**: DONE except the pending `test_update_check.sh` re-run
  (see RESUME NOW). Deferred to later: CI matrix breadth, skill linter.
- **ATLAS v0.5**: DONE (docs-first; no core changes were needed).
- **ATLAS v0.6**: DONE except the pending first run of
  `test_fixture_scenarios.sh` (see RESUME NOW). Deferred fixtures:
  unsupported-claim (needs v0.7), true scope-creep (needs declared-scope
  input — design in docs/arx/future-agentlab.md).
- **ATLAS v0.7**: evidence auditor hardening (required-test detection,
  changed-file classification, deterministic unsupported-claim checks,
  verification statuses: verified/not_verified/partially/missing).
- **ATLAS v1.0**: CLI surface freeze (init/doctor/context/evidence/handoff/
  sessions [+rules check/update if clean]), full docs set, example
  workflows, limitations doc, all tests green.
- **Future Arx modules (Phase 3, after v1)**: planning blueprints only for
  Vigil MVP, AgentLab MVP, Memory Firewall MVP, Context Graph MVP, Arx v1
  integration. (Seeds already exist: blueprints/08–10.)

# Resume Instructions For Next Model

- **Files to read first**: this file; `docs/atlas/architect-report-v0.3.md`;
  `ARX_Full_Ecosystem_Implementation_Blueprint.md`; `atlas/README.md`;
  `blueprints/03-shared-helpers-extraction.md` through
  `blueprints/07-codex-continuity-validation.md` (implementation recipes —
  apply the schema conflict-resolution above when they disagree with the MD
  file).
- **Commands to run first**:
  `git status --short` (Arx root) and `git -C atlas status --short`;
  `python atlas/layers/base/.atlas/evals/verify.py atlas/layers/base`.
- **Task to continue**: whatever "Next exact action" says at the top.
- **What not to change**: `guard_precommand.py` gated/hard-block semantics
  and the evidence artifact's diff-hash marker line; the copy/install model;
  `--allow-gated` v0.1 compatibility; anything outside `atlas/` + `docs/` +
  `blueprints/`.
- **Active assumptions**: Windows host, Git Bash available for POSIX tests;
  Python 3 on PATH as `python`; owner approves commits explicitly, never
  auto-commit.
