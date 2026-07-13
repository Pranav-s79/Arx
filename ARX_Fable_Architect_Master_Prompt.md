# ARX / ATLAS — Fable Architect Master Prompt

> **Historical planning input, superseded 2026-07-12.** Preserve this file for
> architectural provenance. Its references to ATLAS as a rules compiler and
> its proposed compile/apply pipeline do not override tested repository
> behavior or locked decision D-001. Current ecosystem authority starts at
> `README.md` and `docs/arx/decision-log.md`.

**Purpose:** Give this file to Fable 5 as the architect/planning model for Arx. Fable should not build product code during the architecture pass. Its job is to inspect the real repo, validate scope, and produce sprint-ready blueprints that cheaper/faster builder models can execute later with minimal judgment calls.

**Current repo root:** `C:\SideProjects\Arx`

**Current implementation state:** only `atlas/` exists as implemented code.

**Core rule:** Arx is the ecosystem. ATLAS is the first/current tool. Do not turn ATLAS into the whole ecosystem.

---

## 0. How to use this file

Run Fable from the Arx root:

```powershell
cd C:\SideProjects\Arx
claude
```

Place this file at:

```text
C:\SideProjects\Arx\ARX_Fable_Architect_Master_Prompt.md
```

Then paste the **FABLE ARCHITECT PROMPT** section into Fable. Tell it to read this file and the repo before asking questions.

Recommended root layout for now:

```text
C:\SideProjects\Arx
│
├── atlas/                                  # only implemented tool right now
│
├── blueprints/                             # Fable-created sprint/task blueprints
│
├── docs/
│   ├── arx/
│   │   ├── vision.md
│   │   ├── roadmap.md
│   │   ├── decision-log.md
│   │   ├── knowledgebase.md
│   │   └── glossary.md
│   │
│   └── atlas/
│       ├── architecture.md
│       ├── v0.2-plan.md
│       ├── handoff-format.md
│       ├── evidence-format.md
│       ├── rules-format.md
│       └── dossier-format.md
│
└── ARX_Fable_Architect_Master_Prompt.md
```

Do **not** create implementation folders for future modules yet:

```text
vigil/
agentlab/
memory-firewall/
dossier/
```

Those should exist only as docs or blueprints until ATLAS is stable.

---

## 1. Locked naming and product hierarchy

```text
Arx = whole ecosystem
ATLAS = first/current tool inside Arx
Dossier = context bundle created by atlas context
Vigil = future objective session/evidence recorder, not subjective scoring
AgentLab = future validation fixture suite
Memory Firewall = future repeated-failure prevention layer
```

### Public-facing hierarchy

```text
Arx
│
├── ATLAS        # build now
│   ├── Doctor
│   ├── Dossier
│   ├── Rules Compiler
│   ├── Evidence Auditor
│   ├── Sessions
│   └── Handoff Summary
│
├── Vigil        # future: objective evidence/session viewer
├── AgentLab     # future: validation fixtures and adversarial repos
└── Memory Firewall
    # future: repeated-failure prevention from accumulated session logs
```

### Current rule

Only ATLAS is being implemented right now.

Future Arx tools should be planned, but not implemented, unless explicitly requested later.

---

## 2. Locked ATLAS scope

ATLAS is **not**:

```text
Agent OS
swarm framework
runtime harness
live agent dashboard
Claude/Codex replacement
universal control platform
auto-agent marketplace
MCP catalog
cloud agent service
```

ATLAS **is**:

```text
A lightweight, local-first repo governance compiler + deterministic evidence auditor for Claude Code and Codex.
```

### Central pitch

```text
ATLAS gives Claude/Codex the right repo instructions before work,
then verifies the diff after work like CI for AI-agent work.
```

### ATLAS responsibilities

1. **Generate and maintain repo instructions**
   - `AGENTS.md`
   - `CLAUDE.md`
   - generated agent-specific config where useful

2. **Compile one `.atlas/rules.yml` into native agent formats**
   - Claude Code hooks/settings/config
   - Codex config / AGENTS.md-compatible instructions
   - future adapter targets only after core stabilizes

3. **Build Dossiers / context packs**
   - compact task context
   - relevant files
   - risky files
   - required tests
   - done-definition
   - excluded context / token-waste reduction
   - latest handoff summary when useful

4. **Audit evidence after agent work**
   - git diff
   - files changed
   - tests run/missing
   - risky files touched
   - unsupported claims
   - scope creep
   - policy warnings

5. **Store flat local session logs**
   - JSON/YAML records
   - future input for Vigil and Memory Firewall

6. **Write compact handoff summaries**
   - what was done
   - what changed
   - what was verified
   - what remains unfinished
   - what the next agent should know

---

## 3. Non-negotiable constraints

ATLAS must stay lightweight.

### Do not add for MVP

```text
daemon
server
dashboard
vector DB
cloud dependency
background watcher
runtime harness
live collaboration
subjective scoring
swarm orchestration
heavy memory graph
large local model requirement
```

### Prefer for MVP

```text
local files
YAML/JSON/Markdown
git diff
shell command logs
ripgrep/file tree heuristics
static repo inspection
flat session records
human-reviewable generated config
explicit apply step for generated settings/hooks
```

### Compute/token-cost principle

ATLAS should reduce waste before agent execution.

Every context/Dossier feature should answer:

```text
What does the next agent actually need?
What can be excluded?
What tests prove success?
What risky files matter?
What prior handoff matters?
```

Do not build context features that increase token load without clear value.

---

## 4. Critical safety rule

Generated hooks, settings, and instructions can be security-sensitive.

ATLAS should never silently activate risky generated config.

Required pattern:

```text
atlas rules compile
→ writes to .atlas/generated/
→ user reviews generated output
→ atlas rules apply
→ only then copies/activates target config
```

For example:

```text
.atlas/generated/claude/settings.json
.atlas/generated/codex/config.toml
.atlas/generated/AGENTS.md.preview
.atlas/generated/CLAUDE.md.preview
```

Generated files should be:

```text
plain text
git-diffable
human-readable
reviewable before activation
```

---

## 5. The Arx continuity model

The value of Arx is that Claude and Codex should not depend on private chat memory.

They hand work off through repo-local artifacts:

```text
git state
ATLAS Dossier
ATLAS evidence report
ATLAS session log
ATLAS handoff summary
AGENTS.md / CLAUDE.md
.atlas/rules.yml
```

### Claude → Codex handoff

```text
Claude completes v0.2 work
→ atlas evidence records changed files/tests/risks
→ atlas handoff writes latest.md
→ Codex reads AGENTS.md + Dossier + latest handoff
→ Codex continues v0.3 without user re-explaining everything
```

### Codex → Claude handoff

```text
Codex implements a task
→ atlas evidence records objective facts
→ Claude reads latest evidence/handoff
→ Claude reviews architecture or plans next sprint
```

### Two memory types

1. **Raw factual memory**

```text
atlas/.atlas/sessions/*.json
```

Machine-readable archive.

2. **Compact agent memory**

```text
atlas/.atlas/handoff/latest.md
```

Short enough for the next agent to load.

Do not make agents read all old session logs by default.

---

## 6. Knowledgebase / Context Graph decision

The knowledgebase idea is included, but only in a lightweight form for now.

### Do not build now

```text
vector database
embedding pipeline
RAG server
graph database
cloud sync
semantic search daemon
```

### Build/design now as docs and local artifacts

```text
docs/arx/knowledgebase.md
docs/arx/decision-log.md
docs/arx/roadmap.md
docs/atlas/architecture.md
atlas/.atlas/sessions/
atlas/.atlas/handoff/
atlas/.atlas/context/
```

### Conceptual model

The future knowledgebase should be a local **Context Graph**.

It should store project memory as nodes/edges, not as one giant text blob.

Potential future node types:

```text
repo
module
file
test
command
rule
risk
session
decision
failure
handoff
agent
sprint
```

Potential edges:

```text
file requires test
file belongs to module
session changed file
session ran command
session missed test
rule applies to path
failure repeated in file
handoff recommends task
decision supersedes decision
```

But for now, implement only the file-backed version:

```text
Decision log + knowledgebase docs + session logs + handoff summaries.
```

### Relationship to Dossier

Dossier is not the knowledgebase.

```text
Knowledgebase = long-term local project memory
Dossier = task-specific packet compiled from repo + rules + knowledgebase + handoff
```

Future goal:

```text
atlas context "task"
→ reads repo facts, rules, test map, risk map, latest handoff, selected knowledgebase entries
→ emits smallest sufficient Dossier
```

---

## 7. ATLAS v0.2 target

v0.2 should harden ATLAS and prepare it for Codex support later.

Do not add random features.

### v0.2 goals

1. Inspect current `atlas/` implementation.
2. Document what v0.1 already supports.
3. Identify anything too Claude-specific.
4. Refactor toward clean architecture boundaries.
5. Solidify Claude support without blocking Codex later.
6. Add Codex adapter placeholders/interfaces only if useful.
7. Improve evidence audit reliability.
8. Improve Dossier/context output.
9. Add or design handoff summary output.
10. Create clear docs and blueprints for v0.3 Codex adapter.

### v0.2 should not build

```text
full Codex adapter if it causes scope creep
Memory Firewall
full AgentLab
Vigil UI
Vigil score
dashboard
watch mode
server
vector DB
runtime harness
swarm system
```

### v0.2 core architecture target

ATLAS core should not know whether Claude or Codex is used.

Recommended conceptual separation:

```text
atlas-core/
  rules
  dossier
  evidence
  sessions
  handoff
  doctor

adapters/
  claude
  codex-placeholder
```

Actual paths should match the current codebase conventions after repo inspection. Fable must not invent paths before reading the repo.

---

## 8. Expected ATLAS CLI surface

Keep CLI simple and boring.

### MVP / near-term

```text
atlas init
atlas doctor
atlas context "<task>"
atlas rules check
atlas rules compile
atlas rules review
atlas rules apply
atlas evidence
atlas sessions list
atlas handoff
```

### Later

```text
atlas run claude "<task>"
atlas run codex "<task>"
atlas lab run <fixture>
atlas memory suggest
```

Do not add:

```text
atlas serve
atlas start
atlas dashboard
atlas swarm
atlas autopilot
```

---

## 9. Expected ATLAS local file structure

This is the conceptual target. Fable should adjust based on the actual repo.

```text
atlas/
│
├── .atlas/
│   ├── atlas.yml
│   ├── rules.yml
│   ├── test-map.yml
│   ├── risk-map.yml
│   ├── evidence-rules.yml
│   ├── context-rules.yml
│   │
│   ├── context/
│   │   └── latest/
│   │       ├── task-brief.md
│   │       ├── relevant-files.md
│   │       ├── risky-files.md
│   │       ├── required-tests.md
│   │       ├── done-definition.md
│   │       ├── excluded-context.md
│   │       └── handoff.md
│   │
│   ├── generated/
│   │   ├── claude/
│   │   │   └── settings.json
│   │   ├── codex/
│   │   │   └── config.toml
│   │   ├── AGENTS.md.preview
│   │   └── CLAUDE.md.preview
│   │
│   ├── evidence/
│   │   └── latest.md
│   │
│   ├── handoff/
│   │   └── latest.md
│   │
│   └── sessions/
│       └── <timestamp>-<agent>-<slug>.json
│
├── AGENTS.md
├── CLAUDE.md
└── ... actual source files
```

If this conflicts with current v0.1 structure, Fable should document the conflict and propose the smallest migration.

---

## 10. Evidence report requirements

Evidence report should be factual, not vibes-based.

It should answer:

```text
What task was attempted?
Which agent ran?
What files changed?
What commands ran?
What tests ran?
Which required tests were missing?
Were risky files touched?
Were generated/config/security files touched?
Was there scope creep?
Did the final claim match actual evidence?
What remains unverified?
What should the next agent do?
```

Example output:

```text
# ATLAS Evidence Report

Task: Add Codex adapter placeholder
Agent: Claude Code
Session: 2026-07-09T14-03-22

Status: NOT FULLY VERIFIED

Changed files:
- src/adapters/base.py
- src/adapters/claude.py
- tests/test_adapters.py

Commands observed:
- pytest tests/test_adapters.py

Required evidence:
- [x] adapter tests ran
- [ ] atlas doctor ran
- [x] no generated config silently applied

Risk flags:
- None

Unsupported claims:
- Agent claimed "all tests pass" but only adapter tests were observed.

Next recommended action:
- Run full test suite or update final claim to say only adapter tests passed.
```

---

## 11. Handoff summary requirements

ATLAS should generate a compact handoff summary after evidence.

Path:

```text
atlas/.atlas/handoff/latest.md
```

or session-specific:

```text
atlas/.atlas/sessions/<session-id>/handoff.md
```

Required sections:

```text
# ATLAS Handoff

Task
Agent
Completed
Files changed
Evidence
Missing evidence
Known risks
Next recommended task
Do not do next
Useful commands
```

Example:

```text
# ATLAS Handoff

Task:
Refactor ATLAS core so Claude and Codex support can live behind adapters.

Agent:
Claude Code

Completed:
- Added adapter interface.
- Moved Claude-specific logic into a Claude adapter.
- Updated run path to call adapter abstraction.

Files changed:
- src/core/run.py
- src/adapters/base.py
- src/adapters/claude.py
- tests/test_adapters.py

Evidence:
- pytest tests/test_adapters.py passed.

Missing evidence:
- No Codex adapter implementation yet.
- No integration test for `atlas run codex`.

Next recommended task:
Implement Codex adapter using the base adapter interface.

Do not do next:
- Do not modify Evidence Auditor unless required.
- Do not silently apply generated Codex config.
```

---

## 12. Fable operating rules

Fable should be used as an architect, not a builder.

The source Blueprint Vault method is useful because it tells the expensive planning model to ground itself in real files, ask clarifying questions first, produce cold-start blueprints, and create definitions of done so cheaper models can execute later without guessing.

### Fable should not

```text
write product code during architecture pass
create future implementation folders
invent repo paths
invent libraries
invent config formats without checking current code
silently expand scope
turn ATLAS into Agent OS
add heavy infra
write 20 blueprints in one dump
skip clarifying questions
```

### Fable should

```text
inspect the repo first
summarize current state
ask QUESTIONS FIRST
produce sprint-level plans
produce build-ready blueprints
name exact files after inspecting repo
state assumptions explicitly
choose smallest safe architecture
preserve lightweight/local-first constraints
make blueprints cold-start for future builder models
```

---

# FABLE ARCHITECT PROMPT

Paste everything from here down into Fable.

---

You are my architect/planning model for Arx.

You are not the builder for this session.

Your job is to inspect the current repo and produce sprint-ready, implementation-ready blueprints for cheaper/faster builder models to execute later. Do not write product code unless I explicitly ask in a separate implementation session.

## Project identity

Arx is the ecosystem.

ATLAS is the first/current tool inside Arx.

Current repo root:

```text
C:\SideProjects\Arx
```

Current repo state:

```text
Only atlas/ exists as implemented code right now.
```

Do not create implementation folders for future modules such as:

```text
vigil/
agentlab/
memory-firewall/
dossier/
```

Those are future Arx modules and should only exist as docs/blueprints for now.

## Locked ATLAS scope

ATLAS is not an Agent OS, swarm framework, runtime harness, dashboard, or universal control platform.

ATLAS is a lightweight, local-first repo governance compiler + deterministic evidence auditor for Claude Code and Codex.

ATLAS gives Claude/Codex the right repo instructions before work, then verifies the diff after work like CI for AI-agent work.

ATLAS responsibilities:

1. Generate/maintain repo instructions:
   - AGENTS.md
   - CLAUDE.md
   - generated agent-specific config where useful

2. Compile one `.atlas/rules.yml` into native agent formats:
   - Claude Code hooks/settings/config
   - Codex config / AGENTS.md-compatible instructions later

3. Build Dossier/context packs:
   - compact task context
   - relevant files
   - risky files
   - required tests
   - done-definition
   - excluded context / token-waste reduction
   - latest handoff if relevant

4. Audit evidence after agent work:
   - git diff
   - files changed
   - tests run/missing
   - risky files touched
   - unsupported claims
   - scope creep
   - policy warnings

5. Store flat local session logs:
   - JSON/YAML session records
   - future input for Vigil and Memory Firewall

6. Generate compact handoff summaries:
   - what was done
   - what changed
   - what evidence exists
   - what remains unverified
   - what the next agent should know

## Hard constraints

Keep ATLAS lightweight.

Do not add:

```text
daemon
server
dashboard
vector DB
cloud dependency
background watcher
runtime harness
live collaboration
subjective Vigil score
swarm orchestration
heavy memory graph
large model dependency
```

Prefer:

```text
local files
YAML/JSON/Markdown
git diff
shell command logs
ripgrep/file tree heuristics
static repo inspection
flat session records
human-reviewable generated config
explicit apply step for generated settings/hooks
```

## Ground yourself before planning

First read the repo.

Minimum inspection checklist:

```text
- root folder structure
- atlas/ folder structure
- README files
- pyproject/package/config files
- CLI entrypoints
- tests
- current .atlas files if any
- existing AGENTS.md / CLAUDE.md if any
- 3 to 5 representative source files
- current sprint/version docs if any
```

Do not invent files, modules, commands, or libraries.

If something does not exist, say it does not exist.

If current implementation conflicts with this architecture, document the conflict and propose the smallest migration.

## Interview me first

Before writing architecture or blueprints, ask clarifying questions.

Open your first response with exactly:

```text
QUESTIONS FIRST
```

Ask only questions whose answers would change what gets built:

```text
- current v0.1 state ambiguity
- target v0.2 acceptance criteria
- language/framework/tooling uncertainty
- where ATLAS should store generated files
- how current evidence/session capture works
- how Claude support currently works
- what Codex support should be deferred to v0.3
- whether docs/blueprints folders already exist
- which tests/checks are available
```

Ask the smallest high-value set of questions. Do not ask a survey.

Then stop and wait for my answers.

## After I answer

Produce an architect report and then sprint blueprints.

The report should include:

1. Current repo state
2. What v0.1 already implements
3. Gaps against locked ATLAS scope
4. What is too Claude-specific
5. What must be refactored before Codex v0.3
6. Lightweight architecture recommendation
7. Proposed folder/file structure
8. Proposed CLI surface
9. v0.2 sprint plan
10. v0.3 Codex-readiness plan
11. Risks / scope creep warnings
12. Validation strategy

Then produce blueprints one at a time using the template below.

---

# SPRINT BLUEPRINT TEMPLATE

Save each blueprint to:

```text
./blueprints/<short-slug>.md
```

If you cannot write files, print the full blueprint so I can save it.

Use this exact structure.

---

# Blueprint [n]: [short sprint/task name]

## Builder

BUILDER: [Claude Sonnet | Codex | another builder], working alone, cold start, cannot ask questions.

Why this builder fits:
[One sentence explaining why this model should execute this task.]

## Goal

[One or two sentences describing the finished result. State it as an outcome, not a vague task.]

## Arx / ATLAS context the builder needs

- Arx is the ecosystem.
- ATLAS is the only implemented tool right now.
- ATLAS is a lightweight repo governance compiler + deterministic evidence auditor.
- ATLAS is not an Agent OS, swarm framework, dashboard, runtime harness, or universal control platform.
- Current repo root: `C:\SideProjects\Arx`
- Implementation should remain inside `atlas/` unless this blueprint explicitly says to create docs/blueprints.
- Future modules such as Vigil, AgentLab, and Memory Firewall should not receive implementation folders yet.

## Files to read first

[List exact repo paths. Fable must fill these with real paths after inspecting the repo.]

## Files to create or edit

[List exact repo paths. Fable must fill these with real paths after inspecting the repo.]

## Must stay inside

[Exact files/folders the builder is allowed to touch.]

## Must not change

[Exact files/folders/APIs/behaviors that must remain unchanged.]

## Stack/tools to respect

[Language, package manager, test runner, CLI framework, formatting style, existing architecture conventions.]

## Non-negotiables

- Keep local-first.
- No daemon/server/dashboard/vector DB/cloud dependency.
- No subjective scoring.
- No future-module implementation folders unless explicitly required.
- Generated configs must be human-reviewable before activation.
- Do not silently apply hooks/settings.
- Preserve current working behavior unless explicitly changing it.

## Data shapes / config shapes

[Exact YAML/JSON/Markdown/CLI shapes needed for the task. Include sample input/output when relevant.]

## Step-by-step implementation plan

1. [Exact file] — [Exact change]
2. [Exact file] — [Exact change]
3. [Exact file] — [Exact change]

Every step must be concrete. If there are two possible designs, pick one and state why.

## Validation commands

[List exact commands/tests/checks the builder must run.]

Example:

```bash
pytest
atlas doctor
atlas rules check
atlas evidence
```

Use only commands that actually exist in the repo or are explicitly part of the task.

## Definition of done

- [ ] [Observable behavior is true]
- [ ] [Exact test/command passes]
- [ ] [No forbidden scope was touched]
- [ ] [Generated files, if any, are written to `.atlas/generated/` first]
- [ ] [Docs updated if the behavior changed]
- [ ] [No subjective scoring or dashboard/watch mode added]
- [ ] [Handoff note or session record updated if relevant]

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

---

# INITIAL SPRINT BACKLOG FOR FABLE TO BLUEPRINT

These are starting candidates. After inspecting the repo, revise the ordering if necessary, but do not expand scope without explaining why.

## Blueprint 1 — Repo grounding and current-state report

Goal:
Create a precise report of what currently exists in `C:\SideProjects\Arx\atlas`, what v0.1 already supports, what commands exist, what tests exist, and what files form the current architecture.

Expected output:

```text
docs/atlas/current-state.md
```

No product code changes.

## Blueprint 2 — Arx/ATLAS docs scaffold

Goal:
Create or update docs so the repo has a stable source of truth for Arx and ATLAS scope.

Expected docs:

```text
docs/arx/vision.md
docs/arx/roadmap.md
docs/arx/decision-log.md
docs/arx/knowledgebase.md
docs/arx/glossary.md
docs/atlas/architecture.md
```

Only create these if they do not already exist or if current docs are missing the locked scope.

## Blueprint 3 — ATLAS v0.2 architecture hardening

Goal:
Refactor or document ATLAS core boundaries so rules, Dossier, evidence, sessions, handoff, doctor, and adapters are clearly separated.

No Codex implementation yet unless it is only a placeholder/interface.

## Blueprint 4 — Generated config review/apply flow

Goal:
Ensure rules compilation writes generated agent config to `.atlas/generated/` first, and only activates it through an explicit review/apply command or documented manual step.

## Blueprint 5 — Evidence auditor hardening

Goal:
Improve `atlas evidence` so it reports objective facts: changed files, tests run/missing, risky files touched, unsupported claims where detectable, and verification status.

No subjective scoring.

## Blueprint 6 — Dossier/context pack hardening

Goal:
Improve `atlas context` so it creates compact task context with relevant files, risky files, required tests, done-definition, excluded context, and token-waste notes.

No vector DB or LLM context generation.

## Blueprint 7 — Handoff summary

Goal:
Add or blueprint a compact `atlas handoff` or `atlas evidence --write-handoff` feature that writes `.atlas/handoff/latest.md` for Claude/Codex continuity.

## Blueprint 8 — v0.3 Codex adapter preparation

Goal:
Prepare a build-ready blueprint for adding Codex adapter support in v0.3 using the adapter boundaries from v0.2.

This blueprint should not implement Codex unless explicitly requested.

## Blueprint 9 — Tiny AgentLab validation design

Goal:
Design the first 2–3 validation fixtures for later:

```text
missing-test fixture
malicious-AGENTS.md fixture
scope-creep fixture
```

Do not build full AgentLab yet.

## Blueprint 10 — Memory Firewall future design

Goal:
Design the future Memory Firewall as a lightweight frequency/rule-based layer over session logs.

Do not implement it yet.

---

# BLUEPRINT BATCH LOOP FOR FABLE

After answering clarifying questions, run this loop:

1. Pick the next backlog item that does not yet have a blueprint file in `./blueprints/`.
2. Write exactly one blueprint using the sprint blueprint template.
3. Ground it in real repo files and current architecture.
4. Save it to `./blueprints/<short-slug>.md` if you can.
5. Show me the blueprint.
6. Tell me:
   - which item you finished
   - how many remain
   - which item is next
7. Wait for me to type `continue`, `revise`, or `skip`.
8. If you are missing something for the current item, ask only for that item.
9. When done, give a summary table:
   - item
   - builder model
   - blueprint file
   - assumptions
   - skipped/flagged items

Do not write all blueprints silently in one dump. One at a time prevents quality drift.

---

# RESUME LINE

If the session dies, resume with:

```text
Resume the Arx/ATLAS blueprint loop from my backlog. Skip any item that already has a file in ./blueprints/. Continue one blueprint at a time using the same template, grounded in the real repo, addressed to the builder model by name, cold-start, and confirm after each before waiting for `continue`.
```

---

## Final instruction to Fable

Start by reading this repo and grounding yourself.

Then open with exactly:

```text
QUESTIONS FIRST
```

Ask only the minimum high-value clarifying questions needed before you can produce sprint blueprints with no builder judgment calls.

Stop after asking questions.
