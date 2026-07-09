# Blueprint 6: Dossier hardening (`atlas context`)

## Builder

BUILDER: Claude Sonnet, working alone, cold start, cannot ask questions.

Why this builder fits:
Three additive sections in an existing, well-structured script, with exact content rules and an existing test to extend.

## Goal

`atlas context` (the Dossier) gains the three things an incoming agent still lacks: the repo's definition of done (from `rules.yml` `doneDefinition`), the latest handoff summary (embedded, if present), and an explicit excluded-context note (what was deliberately left out and why). Also resolves the currently dangling, uncommitted `doneDefinition` edit in `rules.yml` by making it real.

**Depends on Blueprints 3 and 5** (imports `atlas_common`; embeds Blueprint 5's handoff). If either is absent, stop and report that.

## Arx / ATLAS context the builder needs

- The Dossier is ATLAS's token-efficiency feature: the smallest sufficient context for a session, ~disposable, read once. Every added line must answer "what does the next agent actually need?" — hence the hard line cap and the excluded-context section.
- Dossier ≠ knowledgebase: it is a per-task packet compiled from repo + governance + latest handoff. It never reads `.atlas/sessions/*.json`.
- Implementation lives in `C:\SideProjects\Arx\atlas`.

## Files to read first

All paths relative to `C:\SideProjects\Arx\atlas`:

1. `layers/base/.atlas/scripts/atlas_context.py` — whole file. Key facts: `MAX_LINES = 120` (line ~30); `build_context()` assembles sections; `truncate()` caps output; governance already loaded via `load_governance()` (rules.yml included, `doneDefinition` currently unread)
2. `layers/base/.atlas/rules.yml` — the working tree already contains an **uncommitted** `doneDefinition:` block (4 list items + comment). This blueprint makes it real and commits it.
3. `layers/base/.atlas/scripts/atlas_handoff.py` and `docs/atlas/handoff.md` (Blueprint 5) — handoff location and section names
4. `tests/test_context_and_evidence.sh` — note the line-cap assertion `n_lines -gt 130` (line ~59) and the `--task` grep; you will extend this file
5. `docs/atlas/context-command.md`, `docs/atlas/governance-files.md` — shipped docs to update
6. `layers/base/.atlas/scripts/check_context_bloat.py` — confirm the Dossier output file is not among its checked inputs (it checks instruction/skill files); if it does check `.atlas/context/`, respect its limits

## Files to create or edit

- Edit: `layers/base/.atlas/scripts/atlas_context.py`
- Edit (commit as-is): `layers/base/.atlas/rules.yml` — the uncommitted `doneDefinition` block becomes intended behavior with this blueprint; adjust its comment to say "Surfaced in the Dossier (atlas context)" only if the implementation below actually does so (it will)
- Edit: `tests/test_context_and_evidence.sh` (new assertions + cap bump)
- Edit: `docs/atlas/context-command.md` (document the three new sections)
- Edit: `docs/atlas/governance-files.md` (document `doneDefinition`: advisory, surfaced by `atlas context`, not enforced)
- Edit: `CHANGELOG.md` (v0.3 "Added"/"Changed" entries)

## Must stay inside

The paths above, inside `C:\SideProjects\Arx\atlas`.

## Must not change

- Existing Dossier sections' content/order (new sections are inserted per the plan; nothing existing is reworded or removed).
- `atlas_evidence.py`, `atlas_handoff.py`, `guard_precommand.py`, `bin/atlas` (no new CLI flags in this blueprint), `verify.py`, `manifest.json`.
- The secret-hygiene guarantees: never read secret-like files; handoff embedding must reuse `read_head()`-style bounded reading.

## Stack/tools to respect

Python 3 stdlib only; match the existing `out.append(...)` section style; POSIX-sh test conventions already in the file.

## Non-negotiables

- Line budget: raise `MAX_LINES` from 120 to **150** (the three new sections need ~25 lines worst-case) and the test's tolerance from 130 to **160**. Do not exceed these — the Dossier's value is its smallness.
- Handoff embed is bounded: at most the first 20 non-blank lines of `latest.md`, then `(handoff truncated -- read .atlas/handoff/latest.md)`.
- `doneDefinition` is advisory: surfaced verbatim, never enforced, never editorialized.
- Deterministic; no new dependencies; no session-archive reading.

## Data shapes / config shapes

Three new sections in `build_context()` output:

```markdown
## Definition of done (from rules.yml)
- <one line per doneDefinition list item, verbatim>
(or: "rules.yml has no doneDefinition -- add one to tell agents the acceptance bar")

## Latest handoff (from .atlas/handoff/latest.md)
<first ≤20 non-blank lines of latest.md, indented as-is>
(handoff truncated -- read .atlas/handoff/latest.md)        # only if truncated
(or: "no handoff found -- this may be the first session in this repo")

## Deliberately excluded from this pack
- raw diffs and logs (run .atlas/scripts/summarize_*.py on demand)
- session archive .atlas/sessions/ (machine memory -- not for agent context)
- secret-like files (never read; see .claude/rules/safety.md)
- full instruction/skill bodies (indexes above; open only what the task needs)
```

Placement, in the existing section order: "Definition of done" directly after
"## Governance summary"; "Latest handoff" directly after "## Git status" (and
after the optional diff-summary section); "Deliberately excluded" last, after
the optional "## Task" section (so the exclusion note is the final thing read).

`rules.yml` `doneDefinition` schema (already in the working tree):

```yaml
doneDefinition:
  - "the change is covered by a test that actually runs"
  - "no forbidden or secret file was read or written"
  - "the evidence artifact was generated before any push/deploy"
  - "docs/comments updated if behavior changed"
```

## Step-by-step implementation plan

1. `atlas_context.py` → set `MAX_LINES = 150`.
2. `atlas_context.py` → in `build_context()`, after the governance-summary block: read `gov.get("rules.yml")`; if it is a dict with a non-empty `doneDefinition` list, emit the section with one `- ` line per item; handle the not-found/parse-error/absent-key cases with the fallback line above.
3. `atlas_context.py` → new helper `handoff_head(root, max_lines=20)`: returns first ≤20 non-blank lines of `.atlas/handoff/latest.md` plus a `truncated` bool, `None` if missing/unreadable; emit the "Latest handoff" section after the git/diff sections.
4. `atlas_context.py` → append the static "Deliberately excluded" section after the optional Task section.
5. `layers/base/.atlas/rules.yml` → keep the working-tree `doneDefinition` block; its comment may now truthfully say it is surfaced by `atlas context`.
6. `tests/test_context_and_evidence.sh` → change the cap check from `-gt 130` to `-gt 160`; add assertions: context output contains `Definition of done` and `the change is covered by a test`; contains `Deliberately excluded`; then run `atlas evidence` + `atlas handoff` (both exist by dependency) and re-run `atlas context`, asserting it now contains `Latest handoff`.
7. `docs/atlas/context-command.md` → document the three sections and the 150-line cap; `docs/atlas/governance-files.md` → document `doneDefinition`; `CHANGELOG.md` → entries.
8. Run validation; commit **including** the `rules.yml` change (this blueprint is what makes that edit truthful).

## Validation commands

```bash
# From C:\SideProjects\Arx\atlas (Git Bash)
bash tests/test_context_and_evidence.sh
bash tests/test_handoff.sh
bash tests/test_sessions.sh
python layers/base/.atlas/evals/verify.py layers/base
python layers/base/.atlas/scripts/check_context_bloat.py layers/base
```

## Definition of done

- [ ] Dossier shows doneDefinition items verbatim when present, helpful fallback when absent.
- [ ] Dossier embeds ≤20 non-blank handoff lines when `latest.md` exists; clear note when not.
- [ ] "Deliberately excluded" section always present, last.
- [ ] Output ≤150 lines; extended test passes with the 160 tolerance; secret-leak assertions still pass.
- [ ] The `rules.yml` `doneDefinition` edit is committed and its comment is now accurate.
- [ ] Existing sections byte-identical; no CLI changes; docs + changelog updated.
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
