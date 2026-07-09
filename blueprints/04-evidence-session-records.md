# Blueprint 4: Derived session records from `atlas evidence`

## Builder

BUILDER: Claude Sonnet, working alone, cold start, cannot ask questions.

Why this builder fits:
Additive feature with a frozen JSON schema, an existing script to extend, and a shell-test pattern to copy — no design latitude.

## Goal

Every run of `atlas evidence` additionally writes one flat, machine-readable session record to `.atlas/sessions/<timestamp>.json` in the target repo, derived entirely from deterministic repo state (git + governance + the evidence facts just computed). This is the raw factual memory that `atlas handoff` (Blueprint 5) and future Vigil / Memory Firewall consume. No live capture, no hooks.

**Depends on Blueprint 3** (`atlas_common.py` must exist). If it does not, stop and report that instead of proceeding.

## Arx / ATLAS context the builder needs

- Arx is the ecosystem; ATLAS is the only implemented tool. Vigil/AgentLab/Memory Firewall are future modules — no implementation folders for them.
- ATLAS is copy-only + deterministic; sessions here are **derived snapshots**, not telemetry. A PostToolUse logging hook was explicitly rejected for v0.3 (owner decision D-004, 2026-07-09).
- Implementation lives in the nested repo `C:\SideProjects\Arx\atlas`.
- `install.sh` copies every layer file automatically, but `manifest.json` (`provides.*`) and `verify.py` (`EXPECTED_FILES`) enumerate contents explicitly.

## Files to read first

All paths relative to `C:\SideProjects\Arx\atlas`:

1. `layers/base/.atlas/scripts/atlas_evidence.py` — whole file; you will refactor `build_evidence()` and `main()`
2. `layers/base/.atlas/scripts/atlas_common.py` — from Blueprint 3
3. `bin/atlas` — `cmd_evidence()` (arg-forwarding pattern, lines ~142–158) — you will add `--task`/`--agent` passthrough exactly like `--command`/`--out`
4. `tests/test_context_and_evidence.sh` — the test pattern to extend
5. `layers/base/manifest.json`, `layers/base/.atlas/evals/verify.py`
6. `docs/atlas/governance-files.md` and `docs/atlas/evidence-gate.md` (shipped docs that must gain a short "session records" mention)
7. `C:\SideProjects\Arx\docs\atlas\architect-report-v0.3.md` §6 — the frozen schema (authoritative copy below)

## Files to create or edit

- Edit: `layers/base/.atlas/scripts/atlas_evidence.py`
- Edit: `bin/atlas` (`cmd_evidence`: forward `--task` and `--agent`)
- Create: `layers/base/.atlas/sessions/.gitkeep` (so the dir ships; `install.sh` copies files, not empty dirs)
- Edit: `layers/base/.atlas/evals/verify.py` (no new check number; extend check 1 by adding nothing — sessions dir is created on demand — **do not** add `.gitkeep` to `EXPECTED_FILES`; see plan step 6)
- Edit: `layers/base/manifest.json` (bump nothing yet; add `"sessionsDir": ".atlas/sessions"` under `provides`)
- Create: `tests/test_sessions.sh`
- Edit: `.github/workflows/ci.yml` (one new step running `tests/test_sessions.sh`)
- Edit: `docs/atlas/evidence-gate.md` (add a short "Session records" section: what, where, schema version)
- Edit: `CHANGELOG.md` (new `[Unreleased] — v0.3` section, "Added" entry)

## Must stay inside

The paths listed above, inside `C:\SideProjects\Arx\atlas`.

## Must not change

- The evidence artifact's markdown content, path, or diff-hash marker (guard staleness checking depends on it — `DIFF_HASH_PREFIX` line format is load-bearing).
- `guard_precommand.py`, `atlas_context.py`, skills/agents/rules, `install.sh`.
- Existing CLI behavior: `atlas evidence [DIR] [--command C] [--out P]` with no new flags must behave exactly as today, plus the new session file.
- The uncommitted `layers/base/.atlas/rules.yml` edit — leave as found.

## Stack/tools to respect

Python 3 stdlib only; POSIX sh for `bin/atlas` and tests (no bash-isms — match existing `while [ $# -gt 0 ]` arg loops); JSON via `json.dump(..., indent=2, sort_keys=True)`.

## Non-negotiables

- Schema v1 below is **frozen** (owner decision D-005: additions need a decision-log entry). Emit exactly these keys, all of them, every time — use `null`/`[]` when unknown.
- Records are append-only: never modify or delete an existing session file.
- Deterministic: same repo state (excluding clock) → same record content.
- No hooks, no daemon, no background anything.

## Data shapes / config shapes

Session record — `.atlas/sessions/<UTC timestamp, %Y-%m-%dT%H-%M-%SZ>.json`
(colons replaced with `-` for Windows-safe filenames):

```json
{
  "schemaVersion": 1,
  "timestamp": "2026-07-09T21:14:03Z",
  "task": null,
  "agent": null,
  "gitBranch": "main",
  "commitBefore": "abc1234...",
  "commitAfter": null,
  "changedFiles": ["app.py", "requirements.txt"],
  "evidenceResult": "warnings",
  "missingSuggestedTests": ["pytest -q"],
  "riskyFilesTouched": [
    {"path": "requirements.txt", "risk": "medium", "reason": "changes dependency versions"}
  ],
  "policyWarnings": ["no test output available -- ..."],
  "evidencePath": ".atlas/evidence/evidence-latest.md",
  "handoffPath": null
}
```

Field semantics (implement exactly; no judgment):
- `task` / `agent`: the `--task` / `--agent` CLI strings, else `null`.
- `timestamp`: same instant used inside the evidence artifact.
- `gitBranch`: `atlas_common.git_branch(root)`, else `null`.
- `commitBefore`: `git rev-parse HEAD` (the diff base), `null` if unavailable.
- `commitAfter`: always `null` in v0.3 (reserved: filled by future tooling once the session's work is committed).
- `changedFiles`: `atlas_common.changed_files(root)`.
- `evidenceResult`: `"generated"` if the warnings list is empty, else `"warnings"`.
- `missingSuggestedTests`: if no test summary was available, the full suggested-tests list; if a test summary was available, `[]`. (Deterministic rule; do not attempt to parse which tests ran.)
- `riskyFilesTouched`: the `risky_paths_hit` tuples as objects.
- `policyWarnings`: the same `warnings` list written into the artifact.
- `evidencePath`: repo-relative path of the artifact just written (usually `.atlas/evidence/evidence-latest.md`; if `--out` was used, the repo-relative or absolute path actually written).
- `handoffPath`: `".atlas/handoff/latest.md"` if that file exists at write time, else `null`.

## Step-by-step implementation plan

1. `atlas_evidence.py` → refactor `build_evidence()` to return `(content, facts)` where `facts` is a dict carrying: `timestamp`, `branch`, `files`, `risky`, `suggested`, `warnings`, `test_summary_available` (bool). Keep the markdown output byte-identical.
2. `atlas_evidence.py` → add `--task` and `--agent` to `argparse` (default `None`).
3. `atlas_evidence.py` → new function `write_session_record(root, facts, task, agent, evidence_out_path)` implementing the schema above; get `commitBefore` via `atlas_common.run(["git", "rev-parse", "HEAD"], cwd=root)`; create `.atlas/sessions/` with `os.makedirs(..., exist_ok=True)`; on filename collision (same second) append `-2`, `-3`, ….
4. `atlas_evidence.py` `main()` → after writing the artifact, call `write_session_record(...)` and print `atlas evidence: wrote <session path>` as a second line. Session-write failure prints a warning to stderr but does **not** change the exit code (evidence remains the primary artifact).
5. `bin/atlas` `cmd_evidence()` → add `--task`/`--agent` cases mirroring the existing `--command`/`--out` cases, and update the usage comment at the top of the file plus the `--help` line.
6. `layers/base/.atlas/sessions/.gitkeep` → create (empty file). Do not touch `verify.py`'s `EXPECTED_FILES` for it: the dir is guaranteed by `os.makedirs` at runtime, and check 1 should keep asserting only load-bearing files.
7. `layers/base/manifest.json` → add `"sessionsDir": ".atlas/sessions"` under `provides`.
8. `tests/test_sessions.sh` → copy the temp-repo scaffold from `tests/test_context_and_evidence.sh` (git init, config, install, small diff), then assert: (a) `atlas evidence "$TMP" --task "t1" --agent "claude-code"` exits 0; (b) exactly one `*.json` exists in `$TMP/.atlas/sessions/`; (c) it parses (`"$PY" -m json.tool`); (d) it contains `"schemaVersion": 1`, `"task": "t1"`, `"agent": "claude-code"`, `"commitAfter": null` (grep is fine); (e) running evidence again produces a second, distinct file; (f) no `.env` content leaked (`! grep -q do-not-leak-me`).
9. `.github/workflows/ci.yml` → add step "Session records" running `bash tests/test_sessions.sh "${RUNNER_TEMP}/atlas-ci-sessions"` after the "Context and evidence" step.
10. `docs/atlas/evidence-gate.md` + `CHANGELOG.md` → document the addition (≤15 lines each).

## Validation commands

```bash
# From C:\SideProjects\Arx\atlas (Git Bash)
python layers/base/.atlas/evals/verify.py layers/base
bash tests/test_sessions.sh
bash tests/test_context_and_evidence.sh     # must still pass unmodified
bash tests/test_guard_evidence_gate.sh      # evidence artifact unchanged => still passes
python layers/base/.atlas/scripts/check_context_bloat.py layers/base
```

## Definition of done

- [ ] `atlas evidence` writes the artifact exactly as before AND one schema-v1 session JSON per run.
- [ ] `--task`/`--agent` flow from `bin/atlas` into the record; omitted → `null`.
- [ ] All keys present in every record; `commitAfter` always `null`.
- [ ] Repeat runs append new files; nothing is overwritten or deleted.
- [ ] `tests/test_sessions.sh` passes on Git Bash; CI step added.
- [ ] Existing tests pass unmodified; evidence markdown byte-identical for identical input.
- [ ] No hooks, no daemon, no future-module folders; docs + changelog updated.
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
