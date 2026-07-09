# Blueprint 10: Memory Firewall design (docs only)

## Builder

BUILDER: Claude Sonnet, working alone, cold start, cannot ask questions.

Why this builder fits:
Design documentation over a frozen data schema — specification writing, no code.

## Goal

Design (not build) the Memory Firewall: a lightweight, frequency/rule-based layer that reads accumulated `.atlas/sessions/*.json` records and surfaces repeated failure patterns to the next session before work starts. **One document. No implementation, no `memory-firewall/` folder.**

## Arx / ATLAS context the builder needs

- Memory Firewall is a **future** Arx module. Its entire input is the session-record schema v1 shipped by ATLAS v0.3 (Blueprint 4) — this design must consume only fields that schema actually has.
- It is counting and rules, not intelligence: no vector DB, no embeddings, no LLM calls, no learning. "The same suggested test has been missing in 3 of the last 5 sessions" is the level of inference allowed.
- Output surfaces through the existing Dossier (`atlas context`) — one bounded section — never a new agent-facing channel.
- Current repo root `C:\SideProjects\Arx`; the doc lives at the Arx root.

## Files to read first

1. `docs/atlas/architect-report-v0.3.md` — §6 frozen session schema v1 (the only input fields available), decision D-004/D-005
2. `blueprints/04-evidence-session-records.md` — field semantics (especially the deterministic `missingSuggestedTests` rule and always-null `commitAfter`)
3. `atlas/layers/base/.atlas/scripts/atlas_context.py` — the Dossier's line-cap discipline the output section must respect
4. `docs/arx/roadmap.md` and `docs/arx/knowledgebase.md` (Blueprint 2) — module framing
5. `ARX_Fable_Architect_Master_Prompt.md` — section on Memory Firewall intent (repeated-failure prevention)

## Files to create or edit

- Create: `docs/arx/memory-firewall-design.md` (Arx root)

Nothing else.

## Must stay inside

`C:\SideProjects\Arx\docs\arx\`.

## Must not change

Anything under `atlas/`; all other Arx-root files. No new folders.

## Stack/tools to respect

Markdown, ~80 cols, ≤140 lines. Future commands marked "(future — does not exist)".

## Non-negotiables

- Consumes only schema-v1 fields; if a desired signal needs a new field, list it under "Schema requests" as input to a future decision-log entry (D-005 governs schema changes) — do not assume it exists.
- Frequency/rule-based only: the doc must explicitly forbid vector DBs, embeddings, model calls, and background processes for this module.
- Advisory only: it warns; it never blocks (blocking stays the guard's job).

## Data shapes / config shapes

Required document skeleton:

```markdown
# Memory Firewall: design

**Status: future module (see docs/arx/roadmap.md). Design only — nothing here
is implemented.**

## Problem
(agents repeat failures across sessions because each session starts cold;
session records now exist but nothing reads them across time)

## Principle
(counting over flat JSON; advisory warnings; zero runtime footprint;
no vector DB / embeddings / model calls / daemons)

## Inputs
(the schema-v1 fields actually available: missingSuggestedTests,
riskyFilesTouched, policyWarnings, changedFiles, task, agent, timestamps)

## Detection rules (v-future, exhaustive initial set)
R1 repeated-missing-test: same missingSuggestedTests entry in >=N of last M
   sessions -> warn "this test keeps being skipped"
R2 repeated-risky-path: same riskyFilesTouched.path in >=N of last M
   sessions -> warn "this risky file keeps changing; consider a rule"
R3 repeated-policy-warning: same policyWarnings string in >=N of last M
   sessions -> warn with the string
R4 churn-file: same path in changedFiles in >=N of last M sessions ->
   warn "possible repeated rework"
(N=3, M=5 as illustrative defaults; thresholds configurable in a future
.atlas/memory-firewall.yml — schema sketched here, marked future)

## Output
(future `atlas memory suggest [DIR]` prints warnings; optionally a bounded
"## Recurring patterns" section (<=8 lines) embedded by atlas context —
respecting the Dossier line cap)

## Schema requests (for a future decision-log entry)
(anything the rules above genuinely need that v1 lacks — e.g. a stable task
identifier for cross-session task matching; keep this list honest and short)

## Preconditions to build
(>=1 real repo with >=10 accumulated session records; v0.3 shipped; a
decision-log entry approves the build and any schema change)

## What this is not
(not memory injection, not a knowledge graph, not scoring, not enforcement)
```

## Step-by-step implementation plan

1. Read the sources; list exactly which schema-v1 fields each detection rule reads.
2. Write `docs/arx/memory-firewall-design.md` per the skeleton, every rule stated as a mechanical condition over named fields.
3. Verify no rule references a field absent from schema v1; move any such need to "Schema requests".

## Validation commands

```bash
# From C:\SideProjects\Arx
ls docs/arx/memory-firewall-design.md
git -C atlas status --short          # atlas untouched
```

## Definition of done

- [ ] The doc exists, ≤140 lines, opens with the future-module status line.
- [ ] Every detection rule is a mechanical condition over schema-v1 fields only.
- [ ] The vector-DB/embeddings/model-call/daemon prohibition is explicit.
- [ ] Advisory-only stance stated; blocking remains the guard's job.
- [ ] No code, no folders; `atlas/` untouched.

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
