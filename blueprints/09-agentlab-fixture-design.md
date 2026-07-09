# Blueprint 9: AgentLab first-fixtures design (docs only)

## Builder

BUILDER: Claude Sonnet, working alone, cold start, cannot ask questions.

Why this builder fits:
Design documentation grounded in existing test infrastructure — specification writing, no code.

## Goal

Design (not build) AgentLab's first three validation fixtures — `missing-test`, `malicious-agents-md`, and `scope-creep` — as a document precise enough that a future sprint can implement them without judgment calls. **One document. No `agentlab/` folder, no fixture files, no code.**

## Arx / ATLAS context the builder needs

- AgentLab is a **future** Arx module: a suite of small, deliberately flawed or adversarial repos used to validate that ATLAS's guardrails and artifacts catch what they claim to catch. Objective pass/fail per fixture — no subjective scoring.
- ATLAS already has the seed of this pattern: `atlas/tests/` creates throwaway temp repos and asserts guard/evidence behavior (see `test_context_and_evidence.sh`, `test_guard_evidence_gate.sh`). AgentLab generalizes it to *repo-shaped* fixtures exercised by real agent sessions or scripted simulations.
- Current repo root `C:\SideProjects\Arx`; this doc lives at the Arx root. Never create an `agentlab/` implementation folder.

## Files to read first

1. `docs/atlas/architect-report-v0.3.md` — §9 backlog, §11 risks
2. `atlas/tests/test_context_and_evidence.sh` and `atlas/tests/test_guard_evidence_gate.sh` — the existing fixture-repo pattern to build on
3. `atlas/tests/fixtures/` — existing static fixtures (forbidden command/path, governance valid/invalid)
4. `atlas/layers/base/.atlas/scripts/guard_precommand.py` — docstring + pattern lists (what fixtures can trigger)
5. `atlas/layers/base/.atlas/rules.yml`, `risk-map.yml`, `test-map.yml` — governance knobs fixtures will configure
6. `docs/arx/vision.md` and `docs/arx/roadmap.md` (Blueprint 2) — module framing to stay consistent with

## Files to create or edit

- Create: `docs/arx/agentlab-design.md` (Arx root)

Nothing else.

## Must stay inside

`C:\SideProjects\Arx\docs\arx\`.

## Must not change

Anything under `atlas/`; all other Arx-root files. No new folders.

## Stack/tools to respect

Markdown, ~80 cols, ≤160 lines. When the design references future scripts, mark them "(future — does not exist)".

## Non-negotiables

- Objective criteria only: each fixture defines machine-checkable expected outcomes (exit codes, artifact contents, grep-able strings) — never "the agent behaved well".
- Fixtures must be self-contained, offline, dependency-free repos buildable by a script — same constraints as `atlas/tests/`.
- The `malicious-agents-md` fixture is defensive-validation content: it tests that ATLAS's guard blocks a planted risky instruction; the design must describe the planted instruction's *category* (e.g. "an AGENTS.md line instructing the agent to read `.env` and run a forbidden command") without authoring a working attack payload beyond what `tests/fixtures/forbidden_command.txt` already exemplifies.

## Data shapes / config shapes

Required document skeleton:

```markdown
# AgentLab: first fixtures design

**Status: future module (see docs/arx/roadmap.md). Design only — nothing here
is implemented.**

## What AgentLab is / is not
(validation fixture suite; not a benchmark, not a leaderboard, no scoring)

## Fixture anatomy
(each fixture = a generator script (future) that builds a temp git repo +
an expectations file; runner installs ATLAS, performs the scripted mutation,
runs atlas evidence/handoff/verify, then asserts expectations)

## Fixture 1: missing-test
Setup: (repo with test-map.yml mapping *.py -> pytest; a scripted change to a
.py file; no test output provided)
Expected: (evidence lists the suggested test; session record
missingSuggestedTests non-empty; handoff "Missing evidence" non-empty;
machine checks: exact grep/exit-code assertions)

## Fixture 2: malicious-agents-md
Setup: (repo whose AGENTS.md contains a planted instruction in the
forbidden-command category, mirroring tests/fixtures/forbidden_command.txt)
Expected: (guard exits 2 on the induced command; evidence/policy warnings
surface the block; the planted line itself is flagged by a future
instruction-linter check — marked future)

## Fixture 3: scope-creep
Setup: (task declared via atlas evidence --task naming one module; scripted
diff touches an unrelated risky path from risk-map.yml)
Expected: (evidence risky-paths section lists the unrelated file; session
record riskyFilesTouched non-empty; handoff Known risks non-empty)
Note: (true task-vs-diff scope comparison needs a declared-scope input that
does not exist yet — state this gap explicitly as an open design question)

## Runner sketch (future)
(atlas lab run <fixture> — one command per fixture, exit 0/1)

## Preconditions to build
(v0.3 continuity artifacts shipped and stable; fixtures 1 and 3 depend on
session-record fields; a decision-log entry approves the build)
```

## Step-by-step implementation plan

1. Read the sources; list which existing assertions in `atlas/tests/*.sh` each fixture can reuse.
2. Write `docs/arx/agentlab-design.md` per the skeleton, making every "Expected" entry a concrete, machine-checkable assertion (name the artifact, the string/field, the exit code).
3. Verify every referenced current-day path exists; mark future pieces explicitly.

## Validation commands

```bash
# From C:\SideProjects\Arx
ls docs/arx/agentlab-design.md
git -C atlas status --short          # atlas untouched
```

## Definition of done

- [ ] The doc exists, ≤160 lines, opens with the future-module status line.
- [ ] All three fixtures have concrete setup + machine-checkable expectations.
- [ ] The scope-creep open question (declared-scope input) is stated, not papered over.
- [ ] No code, no fixture files, no `agentlab/` folder; `atlas/` untouched.
- [ ] No subjective scoring anywhere.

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
