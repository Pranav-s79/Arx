# Blueprint 5: `atlas handoff` — compact agent-neutral handoff summary

## Builder

BUILDER: Claude Sonnet, working alone, cold start, cannot ask questions.

Why this builder fits:
New script assembled from already-computed facts with a fixed section skeleton and hard line cap — deterministic templating, no design latitude.

## Goal

Add `atlas handoff [DIR] [--note TEXT] [--out PATH]`: reads the newest session record (Blueprint 4) plus the current evidence artifact and writes `.atlas/handoff/latest.md` — a compact (≤60 lines), agent-neutral summary that a fresh Claude Code or Codex session can load instead of chat history. This is the "compact agent memory" half of the Arx continuity model.

**Depends on Blueprints 3 and 4.** If `atlas_common.py` or session-record emission is absent, stop and report that.

## Arx / ATLAS context the builder needs

- Arx continuity model: agents hand off through repo-local artifacts (git state, Dossier, evidence, session records, handoff), never through private chat memory. Two memory types: raw factual (`.atlas/sessions/*.json`, machine archive) and compact (`.atlas/handoff/latest.md`, the only one agents load by default).
- ATLAS is copy-only + deterministic. Implementation lives in `C:\SideProjects\Arx\atlas`.
- The handoff is generated from facts, not vibes: every line traceable to a session record field, the evidence artifact, or governance files.

## Files to read first

All paths relative to `C:\SideProjects\Arx\atlas`:

1. `layers/base/.atlas/scripts/atlas_evidence.py` — post-Blueprint-4 shape (facts dict, `write_session_record`)
2. `layers/base/.atlas/scripts/atlas_common.py`
3. `layers/base/.atlas/scripts/atlas_context.py` — style/structure template for the new script (argparse, `build_*` returning lines, `truncate`, out-path handling)
4. `bin/atlas` — `cmd_context()` as the dispatcher pattern to copy; the usage header comment and `--help` line
5. `layers/base/.atlas/rules.yml` — `approvalRequired` entries (feed "Do not do next")
6. `tests/test_sessions.sh` (from Blueprint 4) — temp-repo scaffold to reuse
7. `layers/base/.atlas/evals/verify.py` (`EXPECTED_FILES`), `layers/base/manifest.json` (`provides`)
8. `docs/atlas/evidence-gate.md`, `CHANGELOG.md`

## Files to create or edit

- Create: `layers/base/.atlas/scripts/atlas_handoff.py`
- Edit: `bin/atlas` (new `cmd_handoff()` + dispatch case + usage/help lines)
- Create: `layers/base/.atlas/handoff/.gitkeep`
- Edit: `layers/base/.atlas/evals/verify.py` (add `.atlas/scripts/atlas_handoff.py` to `EXPECTED_FILES`)
- Edit: `layers/base/manifest.json` (add `"atlas_handoff.py"` to `provides.scripts`, `"handoffDir": ".atlas/handoff"` under `provides`)
- Create: `tests/test_handoff.sh`
- Edit: `.github/workflows/ci.yml` (one new step after the sessions step)
- Create: `docs/atlas/handoff.md` (shipped doc: what the handoff is, when to run it, section meanings, the two-memory-types rule "agents read latest.md, never the sessions archive, by default")
- Edit: `CHANGELOG.md` (v0.3 "Added" entry)

## Must stay inside

The paths listed above, inside `C:\SideProjects\Arx\atlas`.

## Must not change

- `atlas evidence` / `atlas context` behavior (except: Blueprint 4's `handoffPath` field now finds a file — that is data, not code).
- `guard_precommand.py`, `install.sh`, skills/agents/rules/settings.
- The uncommitted `rules.yml` edit — leave as found.

## Stack/tools to respect

Python 3 stdlib only; POSIX sh; match `atlas_context.py`'s structure (docstring → constants → helpers → `build_handoff()` returning a list of lines → `main()` with argparse and the same out-path/`os.makedirs` handling).

## Non-negotiables

- Hard cap: 60 lines. Truncate with a final `(truncated -- see .atlas/evidence/evidence-latest.md and .atlas/sessions/)` marker.
- Agent-neutral: never says "you are Claude/Codex"; plain Markdown; no tool-specific syntax.
- Deterministic: same inputs → same output. No prose generation, no summarization heuristics beyond fixed truncation rules.
- Exit 0 with a stub handoff (sections present, values "(no session record found -- run atlas evidence first)") when no session record exists — never crash a cold repo.
- Always overwrite `latest.md` in full (it is the "latest" pointer; history lives in `sessions/`).

## Data shapes / config shapes

`.atlas/handoff/latest.md` — exactly these sections, in this order:

```markdown
# Atlas handoff

- generated: <UTC timestamp>
- session: <session record filename, or "(none)">

## Task
<session.task, or "(not recorded)">

## Agent
<session.agent, or "(not recorded)">

## Completed
<--note TEXT if provided, else "(no note provided)">
- branch: <session.gitBranch>
- changed files (<N>): <first 8 paths, then "... (+K more)">

## Evidence
- artifact: <session.evidencePath> (<"present" | "missing">)
- result: <session.evidenceResult>

## Missing evidence
<one "- " line per session.missingSuggestedTests entry; "none recorded" if empty>

## Known risks
<one "- <path> -- <risk> -- <reason>" line per session.riskyFilesTouched entry,
max 6 then "... (+K more)"; "none recorded" if empty>
<one "- warning: <text>" line per session.policyWarnings entry, max 4>

## Next recommended task
<deterministic rule: if missingSuggestedTests non-empty ->
"Run: <first missing test command>, then regenerate evidence (atlas evidence)."
elif riskyFilesTouched non-empty ->
"Review the risky paths above, then proceed to the evidence gate."
else -> "Proceed to the evidence gate (atlas-evidence-gate skill) or start the
next task with a fresh atlas context.">

## Do not do next
- Do not push/deploy/publish without a fresh evidence artifact.
- Do not weaken or bypass the guard; report blocks instead.
<one "- Requires approval: <action> (<reason>)" line per rules.yml
approvalRequired entry, max 4>

## Useful commands
- atlas context <root> --task "<next task>"
- atlas evidence <root> --command "<gated command>"
- atlas verify <root>
<one "- <cmd>" line per suggested test command in the latest evidence, max 3>
```

CLI: `atlas handoff [DIR] [--note TEXT] [--out PATH]`. `--note` is the only
free-text input (the outgoing agent's one-line "what I did"); everything else
is derived. Default out: `.atlas/handoff/latest.md` under DIR.

Newest session record = lexicographically greatest filename in
`.atlas/sessions/*.json` (timestamps sort correctly in the `%Y-%m-%dT%H-%M-%SZ`
format; `-2` collision suffixes sort after their base, which is correct).
Parse with `json`; a record missing keys or failing to parse → treat as absent
and use the stub path, printing a stderr warning naming the bad file.

## Step-by-step implementation plan

1. `layers/base/.atlas/scripts/atlas_handoff.py` → create: `find_latest_session(root)`, `build_handoff(root, session, note)` returning lines per the skeleton, 60-line cap via a `truncate` copied from `atlas_context.py` (cap constant `MAX_LINES = 60`), `main()` with `root`/`--note`/`--out`.
2. `bin/atlas` → add `cmd_handoff()` copying `cmd_context()`'s arg loop (`--note`, `--out`); add `handoff)` dispatch case; update the header comment and `--help` string to include `atlas handoff [DIR] [--note TEXT] [--out PATH]`.
3. `layers/base/.atlas/handoff/.gitkeep` → create.
4. `verify.py` → add `".atlas/scripts/atlas_handoff.py"` to `EXPECTED_FILES`.
5. `manifest.json` → additions listed above.
6. `tests/test_handoff.sh` → temp-repo scaffold from `tests/test_sessions.sh`, then: (a) `atlas handoff "$TMP"` with no session → exits 0, file exists, contains "(no session record found"; (b) run `atlas evidence "$TMP" --task "t1" --agent "codex"`; (c) `atlas handoff "$TMP" --note "did the thing"` → file contains `## Task`, `t1`, `codex`, `did the thing`, and every required section header; (d) line count ≤ 60; (e) re-run → file overwritten (single `latest.md`); (f) no `.env` leak.
7. `.github/workflows/ci.yml` → step "Handoff command" running `bash tests/test_handoff.sh "${RUNNER_TEMP}/atlas-ci-handoff"`.
8. `docs/atlas/handoff.md` + `CHANGELOG.md` → write per shapes above (doc ≤80 lines).

## Validation commands

```bash
# From C:\SideProjects\Arx\atlas (Git Bash)
python layers/base/.atlas/evals/verify.py layers/base
bash tests/test_handoff.sh
bash tests/test_sessions.sh
bash tests/test_context_and_evidence.sh
python layers/base/.atlas/scripts/check_context_bloat.py layers/base
```

## Definition of done

- [ ] `atlas handoff` produces `.atlas/handoff/latest.md` with all 10 sections in order, ≤60 lines, agent-neutral.
- [ ] Works with zero sessions (stub, exit 0) and with real session data.
- [ ] `--note` is the only free text; all other content derived from record/evidence/governance.
- [ ] `tests/test_handoff.sh` passes; CI step added; existing tests pass unmodified.
- [ ] `verify.py` and `manifest.json` updated; `bin/atlas --help` shows the new command.
- [ ] `docs/atlas/handoff.md` states the two-memory-types rule.
- [ ] No hooks/daemon/future-module folders. Committed in the `atlas` repo.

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
