# Blueprint 7: Claude ↔ Codex continuity validation

## Builder

BUILDER: Claude Sonnet, working alone, cold start, cannot ask questions.

Why this builder fits:
Documentation plus a scripted end-to-end walkthrough of features that already exist — verification work, no new product surface.

## Goal

Prove and document that the v0.3 continuity chain works agent-agnostically: a session ends with `atlas evidence` + `atlas handoff`, and a *fresh* session (Claude Code or Codex, or a human) can cold-start from `AGENTS.md`/`CLAUDE.md` + `atlas context` output alone — with the handoff embedded — without chat history. Deliverables: one shipped continuity doc, small pointer additions to the instruction indexes, and one end-to-end test.

**Depends on Blueprints 4, 5, 6.** If `atlas handoff` or the Dossier's handoff embedding is absent, stop and report that.

## Arx / ATLAS context the builder needs

- The Arx continuity model: Claude → Codex and Codex → Claude handoffs happen through repo-local artifacts only. ATLAS does not run either agent; it prepares what they read.
- Codex reality (already documented in `layers/base/.codex/config.toml` header and `SECURITY.md`): Codex **ignores project `.codex/` layers in untrusted projects**, so guard hooks may not fire there — but the continuity artifacts are plain files read as ordinary context, which works regardless of trust mode. The doc must state this distinction plainly.
- No new adapter code, no `atlas run codex`, no agent execution — validation and documentation only, plus the minimal instruction-index edits below.
- Implementation lives in `C:\SideProjects\Arx\atlas`.

## Files to read first

All paths relative to `C:\SideProjects\Arx\atlas`:

1. `layers/base/AGENTS.md` and `layers/base/CLAUDE.md` — the instruction indexes both agents load; you will add one short continuity pointer to each
2. `layers/base/.codex/config.toml` and `layers/base/.codex/hooks.json` — the trust-mode caveat and the shared-guard hook
3. `SECURITY.md` — existing trust-mode language to stay consistent with
4. `layers/base/.atlas/scripts/atlas_handoff.py`, `docs/atlas/handoff.md` (Blueprint 5)
5. `layers/base/.atlas/scripts/atlas_context.py` (Blueprint 6 shape) and `docs/atlas/context-command.md`
6. `tests/test_handoff.sh` — scaffold to extend
7. `layers/base/.atlas/scripts/check_context_bloat.py` — the instruction indexes have hard size budgets; run it after editing them
8. `layers/base/.claude/skills/atlas-evidence-gate/SKILL.md` — where "run handoff after the gate" naturally belongs; read to place one pointer line

## Files to create or edit

- Create: `docs/atlas/continuity.md` (source-repo doc, not shipped in the layer)
- Edit: `layers/base/AGENTS.md` (add a short "Continuity" subsection, ≤6 lines)
- Edit: `layers/base/CLAUDE.md` (same ≤6 lines, mirrored)
- Edit: `layers/base/.claude/skills/atlas-evidence-gate/SKILL.md` (one line: after the gate passes and the command runs, generate the handoff — `atlas handoff <root> --note "<one line>"`)
- Create: `tests/test_continuity_coldstart.sh`
- Edit: `.github/workflows/ci.yml` (one new step)
- Edit: `CHANGELOG.md` (v0.3 entry)

## Must stay inside

The paths above, inside `C:\SideProjects\Arx\atlas`.

## Must not change

- Any Python script, `bin/atlas`, `install.sh`, `verify.py`, `manifest.json`, governance files.
- `.codex/config.toml` / `.codex/hooks.json` (documenting their limits, not changing them).
- Instruction files must stay within `check_context_bloat.py` budgets — if a pointer edit breaks the budget, shorten the pointer, not the budget.

## Stack/tools to respect

POSIX sh tests; Markdown docs at ~80 cols; instruction-index edits must match the terse index style ("Procedures live in skills; constraints live in rules and hooks").

## Non-negotiables

- No new CLI commands, no adapter code, no agent execution in tests (the test simulates the *artifact* chain, not a live model).
- The continuity doc must be honest about the Codex trust-mode limitation and about what is/is not enforced vs advisory.
- Docs-and-test scope only; ≤6-line instruction edits are the entire product-file footprint.

## Data shapes / config shapes

Instruction-index addition (both `AGENTS.md` and `CLAUDE.md`, adapt one line to each file's voice):

```markdown
## Continuity
Before starting work: read `.atlas/context/atlas-context.md` if fresh, or run
`atlas context` -- it embeds the latest handoff. Before ending a session:
`atlas evidence` (records the session) then `atlas handoff --note "<what you
did>"`. Never rely on chat memory; the repo artifacts are the handoff.
```

`docs/atlas/continuity.md` required sections:

```markdown
# Claude <-> Codex continuity
## The model            (artifacts, not chat memory; the two memory types)
## End-of-session       (evidence -> session record -> handoff, exact commands)
## Cold-start           (what a fresh agent reads, in order)
## Claude -> Codex walkthrough   (concrete command sequence)
## Codex -> Claude walkthrough   (same, reversed)
## What is enforced vs advisory  (guard-gated vs doneDefinition/handoff)
## Codex trust-mode limitation   (untrusted projects: hooks/config ignored;
                                  context/handoff/evidence files still readable)
```

## Step-by-step implementation plan

1. `docs/atlas/continuity.md` → write per the section shape (≤120 lines), commands copied exactly from `bin/atlas --help` behavior.
2. `layers/base/AGENTS.md` + `layers/base/CLAUDE.md` → add the Continuity subsection; run `check_context_bloat.py`; trim to budget if needed.
3. `layers/base/.claude/skills/atlas-evidence-gate/SKILL.md` → add the single post-gate handoff line in the skill's existing step style.
4. `tests/test_continuity_coldstart.sh` → temp-repo scaffold (as in `test_handoff.sh`), then simulate two sessions: **Session A** — make a diff, `atlas evidence --task "add feature X" --agent "claude-code"`, `atlas handoff --note "implemented feature X"`; **Session B (cold start)** — run `atlas context "$TMP" --task "continue feature X"`, then assert the context file contains: `Latest handoff`, `implemented feature X`, `add feature X` (task recorded in handoff), and `Definition of done`; assert AGENTS.md in the temp repo contains `Continuity`; assert no `.env` leak.
5. `.github/workflows/ci.yml` → step "Continuity cold-start" running the new test.
6. `CHANGELOG.md` → entry.

## Validation commands

```bash
# From C:\SideProjects\Arx\atlas (Git Bash)
bash tests/test_continuity_coldstart.sh
python layers/base/.atlas/scripts/check_context_bloat.py layers/base
python layers/base/.atlas/evals/verify.py layers/base
bash tests/test_handoff.sh
bash tests/test_context_and_evidence.sh
```

## Definition of done

- [ ] `docs/atlas/continuity.md` exists with all seven sections, including the honest trust-mode limitation.
- [ ] Both instruction indexes point to the continuity flow in ≤6 lines each and pass the bloat checker.
- [ ] The evidence-gate skill mentions post-gate handoff generation in one line.
- [ ] `tests/test_continuity_coldstart.sh` proves a cold session's Dossier contains the prior session's task and note; CI step added.
- [ ] No Python/CLI/config changes; all existing tests pass.
- [ ] Committed in the `atlas` repo.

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
