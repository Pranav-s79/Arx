# Blueprint 8: Future compile-pipeline design (docs only)

## Builder

BUILDER: Claude Sonnet, working alone, cold start, cannot ask questions.

Why this builder fits:
Design documentation with the decision already made (deferred) — the task is recording the design faithfully, not making it.

## Goal

Write the design document for the deferred `atlas rules compile → .atlas/generated/ → review → apply` pipeline, so the idea survives as a roadmap item with its rationale and preconditions — and so no future builder resurrects it accidentally or half-way. **This blueprint produces one document. Zero code. Zero `.atlas/generated/` directories.**

## Arx / ATLAS context the builder needs

- Owner decision D-001 (2026-07-09): ATLAS keeps the shipped copy model (static config authored in `layers/base/`, copied at install; `rules.yml` consumed live by the guard). The compile pipeline is future-design-only, revisited when ATLAS actually derives meaningful per-repo native config.
- The safety rationale that survives regardless: generated hooks/settings are security-sensitive; nothing may silently activate them; generated output must be plain-text, git-diffable, human-reviewable, activated only by an explicit apply step.
- Current repo root `C:\SideProjects\Arx`; this doc lives at the Arx root (planning tree), not in the atlas repo.

## Files to read first

1. `docs/atlas/architect-report-v0.3.md` — D-001 context, §11 "Hidden compile-pipeline resurrection" risk
2. `ARX_Fable_Architect_Master_Prompt.md` — section 4 (the original compile/review/apply pattern and `.atlas/generated/` layout) — this is the raw material being preserved
3. `docs/arx/decision-log.md` (Blueprint 2) — D-001 entry to cross-reference
4. `atlas/layers/base/.atlas/rules.yml` and `atlas/docs/atlas/governance-files.md` — what rules.yml actually is today (the pipeline's hypothetical input)
5. `atlas/layers/base/.claude/settings.json`, `atlas/layers/base/.codex/config.toml` — the pipeline's hypothetical outputs

## Files to create or edit

- Create: `docs/atlas/future-compile-pipeline.md` (Arx root)

Nothing else.

## Must stay inside

`C:\SideProjects\Arx\docs\atlas\`.

## Must not change

Anything under `atlas/`; all other Arx-root files. Create no `.atlas/generated/` directory anywhere.

## Stack/tools to respect

Markdown, ~80 cols, terse factual tone; ≤130 lines.

## Non-negotiables

- The document's first section must state, in bold, that this is a deferred design (D-001) and name the preconditions for building it.
- No implementation steps, no sprint plan, no CLI stubs presented as existing. Every command shown must be marked "(future — does not exist)".

## Data shapes / config shapes

Required document skeleton:

```markdown
# Future design: the rules compile pipeline

**Status: deferred (decision D-001, 2026-07-09). Nothing here is implemented.**

## Why deferred
(shipped copy model works and is validated; today rules.yml is consumed live
by the guard; nothing is derived per-repo yet, so there is nothing to compile)

## Preconditions for building it
(ATLAS derives real per-repo native config — e.g. repo-specific hook args,
generated AGENTS.md/CLAUDE.md sections from governance data — such that
hand-authoring in layers/base/ no longer covers it; a second consumer beyond
the guard exists; a decision-log entry supersedes D-001)

## The design (as originally specified)
atlas rules compile   (future) -> writes only into .atlas/generated/
atlas rules review    (future) -> shows a diff: generated vs active
atlas rules apply     (future) -> copies generated -> active, with backup
Generated layout:
  .atlas/generated/claude/settings.json
  .atlas/generated/codex/config.toml
  .atlas/generated/AGENTS.md.preview
  .atlas/generated/CLAUDE.md.preview

## Safety invariants (binding even on the future implementation)
(never silently activate; plain text; git-diffable; explicit apply; backup
before overwrite reusing the existing .atlas/backups/ mechanism; additive-only
guard semantics preserved — compile may never weaken built-in patterns)

## Interaction with the copy model
(compile complements install: install ships the authored baseline; compile
would layer repo-derived deltas on top; apply must respect
manifest.json conflictPolicy: union-strictest for safety)

## What this is not
(not a config DSL, not a plugin system, not templating for its own sake)
```

## Step-by-step implementation plan

1. Read the five sources; extract the original design details from master prompt §4 and the current-reality constraints from the atlas files.
2. Write `docs/atlas/future-compile-pipeline.md` per the skeleton, filling parentheticals with full prose.
3. Verify every mentioned path/command against the real repo; mark all future commands "(future — does not exist)".
4. Cross-reference D-001 by ID.

## Validation commands

```bash
# From C:\SideProjects\Arx
ls docs/atlas/future-compile-pipeline.md
git -C atlas status --short          # atlas untouched
```

## Definition of done

- [ ] The doc exists, ≤130 lines, opens with the bold deferred-status line.
- [ ] Preconditions and safety invariants sections are present and concrete.
- [ ] Every future command is marked as non-existent; no implementation steps included.
- [ ] Nothing under `atlas/` changed; no `.atlas/generated/` created anywhere.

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
