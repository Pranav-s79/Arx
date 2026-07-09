# Blueprint 3: Shared-helpers extraction (`atlas_common.py`)

## Builder

BUILDER: Claude Sonnet, working alone, cold start, cannot ask questions.

Why this builder fits:
Mechanical extract-and-import refactor with an existing test suite to prove zero behavior change.

## Goal

Extract the git/governance helpers currently duplicated in `atlas_context.py` and `atlas_evidence.py` into one new stdlib-only module, `layers/base/.atlas/scripts/atlas_common.py`, with **zero behavior change**, so Blueprints 4–6 (session records, handoff, Dossier hardening) have one shared implementation to build on.

## Arx / ATLAS context the builder needs

- Arx is the ecosystem; ATLAS is the only implemented tool.
- ATLAS is a lightweight, copy-only installer + deterministic evidence auditor. Not an Agent OS/swarm/dashboard/runtime harness.
- Current repo root: `C:\SideProjects\Arx`; all implementation lives in the nested git repo `C:\SideProjects\Arx\atlas` (work there; commit there, not in the Arx root repo).
- Scripts in `layers/base/.atlas/scripts/` are stdlib-only Python 3, copied verbatim into target repos by `install.sh` (which copies every file in the layer, so a new script ships automatically) — but `manifest.json` and `verify.py` list scripts explicitly and must be updated.
- Scripts add their own directory to `sys.path` (`HERE = os.path.dirname(...)`; `sys.path.insert(0, HERE)`) and import siblings by bare name (see `import atlas_yaml_lite` in both files). Follow the same pattern for `atlas_common`.
- Future modules (Vigil/AgentLab/Memory Firewall) get no implementation folders.

## Files to read first

All paths relative to `C:\SideProjects\Arx\atlas`:

1. `layers/base/.atlas/scripts/atlas_evidence.py` — duplicated helpers: `run()` (line ~39), `py()` (~44), `git_branch()` (~48), `git_status()` (~53), `git_diff_raw()` (~60), `changed_files()` (~75), `load_yaml_governance()` (~88), `_glob_match()` (~99), `risky_paths_hit()` (~112), `suggested_tests_hit()` (~125)
2. `layers/base/.atlas/scripts/atlas_context.py` — its own `run()` (~39), `load_governance()` (~86), `git_status_summary()` (~116), `diff_summary()` (~136)
3. `layers/base/.atlas/scripts/atlas_yaml_lite.py` — the import pattern and `AtlasYamlError`
4. `layers/base/.atlas/scripts/atlas_doctor.py` — check whether it duplicates any of the same helpers; if yes, migrate it the same way; if its helpers differ in behavior, leave it untouched and note that
5. `layers/base/.atlas/evals/verify.py` — `EXPECTED_FILES` list (lines ~29–53)
6. `layers/base/manifest.json` — `provides.scripts` list
7. `tests/test_context_and_evidence.sh`, `tests/test_governance_files.sh`, `tests/test_guard_evidence_gate.sh` — the behavior lock
8. `.github/workflows/ci.yml` — how tests run

## Files to create or edit

- Create: `layers/base/.atlas/scripts/atlas_common.py`
- Edit: `layers/base/.atlas/scripts/atlas_evidence.py` (delete extracted functions, import from `atlas_common`)
- Edit: `layers/base/.atlas/scripts/atlas_context.py` (same)
- Edit: `layers/base/.atlas/evals/verify.py` (add `.atlas/scripts/atlas_common.py` to `EXPECTED_FILES`)
- Edit: `layers/base/manifest.json` (add `atlas_common.py` to `provides.scripts`)
- Edit (only if step 4 above found true duplicates): `layers/base/.atlas/scripts/atlas_doctor.py`

## Must stay inside

The six paths above, inside `C:\SideProjects\Arx\atlas`.

## Must not change

- `guard_precommand.py` (it has its own inlined logic on purpose — the guard must stay dependency-free of the other scripts' evolution; do not make it import `atlas_common`).
- Any CLI flag, output format, output path, exit code, or generated-artifact content. This blueprint is import-plumbing only.
- `bin/atlas`, `install.sh`, all skills/agents/rules/settings files, all tests (they must pass unmodified), `ci.yml`.
- The uncommitted `layers/base/.atlas/rules.yml` edit — leave it exactly as found (Blueprint 6 owns it).

## Stack/tools to respect

- Python 3 stdlib only. No new dependencies. Match existing style: module docstring, `snake_case`, ~80-col, minimal comments.
- POSIX-sh tests run via `bash tests/<name>.sh` on Windows (Git Bash) and Ubuntu.

## Non-negotiables

- Zero behavior change — byte-identical artifacts for identical inputs (timestamps excepted).
- Keep local-first; no daemon/server/etc.
- `atlas_common.py` holds only functions that already exist; do not add new capabilities "while you're in there".

## Data shapes / config shapes

`atlas_common.py` public surface (exactly this, extracted verbatim where possible):

```python
"""Shared helpers for the atlas_* scripts. Stdlib-only.
guard_precommand.py deliberately does NOT use this module."""

def run(cmd, cwd=None, input_text=None): ...      # from atlas_evidence.py
def py(): ...                                     # from atlas_evidence.py
def git_branch(root): ...
def git_status(root): ...                         # porcelain text or None
def git_diff_raw(root): ...
def changed_files(root): ...
def load_yaml_governance(root, name): ...         # -> (data|None, err|None)
def glob_match(path, pattern): ...                # rename of _glob_match
def risky_paths_hit(root, files): ...
def suggested_tests_hit(root, files): ...
```

Note: `atlas_context.py`'s `load_governance()` (dict-of-three-files, different error convention) and `git_status_summary()` (formatted lines) are *presentation* wrappers — keep them in `atlas_context.py` but reimplement them on top of `atlas_common` primitives only where the call is a strict subset (e.g. its `run()` is identical → use the common one). When in doubt, keep the wrapper local; only true duplicates move.

## Step-by-step implementation plan

1. `layers/base/.atlas/scripts/atlas_common.py` → create with the surface above, bodies moved verbatim from `atlas_evidence.py` (`_glob_match` renamed to `glob_match`, docstring kept).
2. `layers/base/.atlas/scripts/atlas_evidence.py` → delete the moved functions; add `import atlas_common` after the existing `sys.path.insert(0, HERE)`; replace call sites (`_glob_match` → `atlas_common.glob_match`, etc.). Keep `DIFF_HASH_PREFIX/SUFFIX`, `diff_summary_text()`, `test_summary_text()`, `build_evidence()`, `main()` in place.
3. `layers/base/.atlas/scripts/atlas_context.py` → replace its `run()` with `atlas_common.run`; where `load_governance()` re-does per-file loading, call `atlas_common.load_yaml_governance()` per file but preserve the exact `"PARSE ERROR: {e}"` string convention and return shape.
4. Inspect `atlas_doctor.py`; migrate only verbatim duplicates, preserving output exactly.
5. `layers/base/.atlas/evals/verify.py` → add `".atlas/scripts/atlas_common.py"` to `EXPECTED_FILES` (keeps install completeness provable).
6. `layers/base/manifest.json` → add `"atlas_common.py"` to `provides.scripts`.
7. Run the validation commands; fix until green.

## Validation commands

```bash
# From C:\SideProjects\Arx\atlas (Git Bash on Windows)
python layers/base/.atlas/evals/verify.py layers/base
bash tests/test_context_and_evidence.sh
bash tests/test_governance_files.sh
bash tests/test_guard_evidence_gate.sh
bash tests/test_backup_path.sh
python layers/base/.atlas/scripts/check_context_bloat.py layers/base
```

## Definition of done

- [ ] `atlas_common.py` exists; `atlas_evidence.py` and `atlas_context.py` import it; no function is defined in two files.
- [ ] All five test scripts pass unmodified.
- [ ] `verify.py` passes against `layers/base` (including the new expected file).
- [ ] `guard_precommand.py` is byte-identical to before.
- [ ] `git diff` shows no change to any CLI flag, output string, artifact path, or exit code.
- [ ] `manifest.json` lists `atlas_common.py`; no other manifest change.
- [ ] Committed in the `atlas` repo with a message noting "refactor, zero behavior change".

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
