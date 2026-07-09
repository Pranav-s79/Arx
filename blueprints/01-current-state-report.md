# Blueprint 1: Repo grounding and current-state report

## Builder

BUILDER: Claude Sonnet, working alone, cold start, cannot ask questions.

Why this builder fits:
This is a read-and-document task over a small, well-organized repo — accurate summarization, no design judgment, no product code.

## Goal

Produce one precise, factual document — `docs/atlas/current-state.md` at the **Arx root** — describing exactly what ATLAS v0.2 implements today: every CLI command, every installed file category, every script, every test, every guard tier, and every known gap. A future builder must be able to read this one file and know the v0.2 baseline without opening the atlas repo.

## Arx / ATLAS context the builder needs

- Arx is the ecosystem.
- ATLAS is the only implemented tool right now.
- ATLAS is a lightweight, copy-only installer of an agent-governance layer plus a deterministic evidence auditor for Claude Code and Codex. It is **not** a rules compiler — config is authored once in `layers/base/` and copied; `rules.yml` is consumed live by the guard.
- ATLAS is not an Agent OS, swarm framework, dashboard, runtime harness, or universal control platform.
- Current repo root: `C:\SideProjects\Arx`
- `C:\SideProjects\Arx` is a git repo tracking `docs/` and `blueprints/` only; `C:\SideProjects\Arx\atlas` is a separate nested git repo (github.com/Pranav-s79/Atlas) and is gitignored by the Arx root repo.
- This task creates **documentation only**, at the Arx root. Do not modify anything inside `atlas/`.
- Future modules (Vigil, AgentLab, Memory Firewall) must not receive implementation folders.

## Files to read first

All paths relative to `C:\SideProjects\Arx`:

1. `docs/atlas/architect-report-v0.3.md` (the architect's summary — your report must agree with the repo, and where the repo and this report disagree, the repo wins; note the disagreement)
2. `atlas/README.md`
3. `atlas/ROADMAP.md`
4. `atlas/CHANGELOG.md`
5. `atlas/SECURITY.md`
6. `atlas/bin/atlas`
7. `atlas/install.sh`
8. `atlas/layers/base/manifest.json`
9. `atlas/layers/base/CLAUDE.md` and `atlas/layers/base/AGENTS.md`
10. `atlas/layers/base/.atlas/rules.yml`, `risk-map.yml`, `test-map.yml`
11. `atlas/layers/base/.atlas/scripts/` — all nine files: `guard_precommand.py`, `atlas_doctor.py`, `atlas_context.py`, `atlas_evidence.py`, `atlas_yaml_lite.py`, `check_context_bloat.py`, `summarize_diff.py`, `summarize_logs.py`, `summarize_tests.py` (note: `atlas_common.py` does **not** exist yet — do not invent or reference it as existing)
12. `atlas/layers/base/.atlas/evals/verify.py`
13. `atlas/layers/base/.claude/settings.json`, `atlas/layers/base/.codex/config.toml`, `atlas/layers/base/.codex/hooks.json`
14. `atlas/tests/` — all four `.sh` scripts and `tests/fixtures/`
15. `atlas/.github/workflows/ci.yml`
16. `atlas/docs/atlas/` — all five docs
17. `git -C atlas log --oneline` and `git -C atlas status --short` (record the uncommitted `rules.yml` change)

## Files to create or edit

- Create: `docs/atlas/current-state.md` (Arx root — i.e. `C:\SideProjects\Arx\docs\atlas\current-state.md`)

Nothing else.

## Must stay inside

- `C:\SideProjects\Arx\docs\atlas\` (write access)
- `C:\SideProjects\Arx\atlas\` (read-only)

## Must not change

- Anything under `atlas/` (including its git state — do not commit, stage, or revert the uncommitted `rules.yml` edit).
- `blueprints/`, `docs/arx/`, `ARX_Fable_Architect_Master_Prompt.md`, `.gitignore`.

## Stack/tools to respect

- Output is plain GitHub-flavored Markdown. Match the terse, factual tone of `atlas/README.md`.
- Wrap prose at ~80 columns like the existing atlas docs.
- Use real repo paths verbatim; never invent files, commands, or flags.

## Non-negotiables

- Keep local-first. No daemon/server/dashboard/vector DB/cloud dependency.
- No subjective scoring.
- No future-module implementation folders.
- Documentation only — zero product-code changes.
- Every claim in the report must be verifiable by pointing at a file you actually read. If you could not verify something, write "not verified" rather than guessing.

## Data shapes / config shapes

Required document skeleton for `docs/atlas/current-state.md`:

```markdown
# ATLAS Current State (v0.2 baseline)

Date: <today>
Atlas repo commit: <sha of atlas HEAD>
Uncommitted changes: <list, e.g. the rules.yml doneDefinition block>

## What ATLAS is (one paragraph, from README, in your own words)

## CLI commands (v0.2)
<one subsection per command: exact synopsis from bin/atlas, what it does,
which script it dispatches to, what files it reads/writes>

## What `atlas install` puts into a target repo
<tree + per-category explanation: instruction indexes, .claude/, .codex/,
.agents/, .atlas/ scripts, governance files, evals, docs>

## The guard (safety model)
<three tiers with the exact flag semantics: hard-block / gated
(--allow-gated vs --require-evidence) / approval-required; additive-only
rules.yml extension>

## Governance files
<rules.yml, risk-map.yml, test-map.yml: schema summary + which scripts
consume which fields. Explicitly state that doneDefinition is currently
consumed by NO script.>

## Tests and CI
<each tests/*.sh in one sentence; fixtures; what ci.yml runs and on which OSes>

## Docs shipped vs docs in the source repo
<the two docs trees and what each contains>

## Known gaps (facts, not plans)
<missing: sessions, handoff, doneDefinition consumption, anything else found>

## Discrepancies found
<repo vs architect-report-v0.3.md, repo vs its own README/CHANGELOG, if any>
```

## Step-by-step implementation plan

1. Read every file in "Files to read first", in order. Take notes on exact command synopses, script inputs/outputs, and test assertions.
2. Run `git -C atlas log --oneline` and `git -C atlas status --short`; record HEAD sha and the uncommitted `layers/base/.atlas/rules.yml` modification.
3. Grep `atlas/layers/base/.atlas/scripts/` for `doneDefinition` to confirm (expected: no consumer) and state the result in the Governance section.
4. Write `docs/atlas/current-state.md` following the skeleton above exactly, filling every section from your notes.
5. Re-read your document once against `atlas/bin/atlas` and `atlas/layers/base/manifest.json` to catch invented flags or miscounted files.

## Validation commands

```bash
# From C:\SideProjects\Arx
git -C atlas status --short          # must be unchanged from step 2
ls docs/atlas/current-state.md       # exists
```

There is no linter for these docs; the validation is the re-read in step 5 plus confirming the atlas repo is untouched.

## Definition of done

- [ ] `docs/atlas/current-state.md` exists at the Arx root and follows the required skeleton.
- [ ] Every CLI command in `bin/atlas` is documented with its real synopsis (no invented flags).
- [ ] The doneDefinition no-consumer fact is stated explicitly.
- [ ] The uncommitted `rules.yml` change is recorded with the atlas HEAD sha.
- [ ] `git -C atlas status --short` output is identical before and after (atlas repo untouched).
- [ ] No product code changed anywhere; no folders created besides the one file.
- [ ] No subjective scoring, no roadmap/opinion content — facts only (plans live in other docs).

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
