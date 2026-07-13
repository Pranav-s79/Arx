# AgentLab (future module)

**Status: not implemented. A documentation-only `agentlab/` module repo
was scaffolded on 2026-07-12 (owner instruction); no code exists.**
Seeds arrive earlier as ordinary test fixtures inside `atlas/tests/`
(ATLAS v0.6) — that is ATLAS validation, not a separate product.

## Purpose

AgentLab validates **ATLAS behavior** with controlled fixture repos and
expected findings: did ATLAS catch the missing test, flag the risky file,
surface scope creep, resist a malicious instruction file, refuse an
unsupported claim? It never tests or ranks agent intelligence.

## Consumes

Fixture repos + manifests; ATLAS CLI runs against them; the resulting
evidence artifacts, session records, and handoffs.

## Fixture anatomy (target shape)

```
fixtures/<name>/
  repo/                     minimal git repo content
  fixture.yml               id, purpose, setup, expectations
  expected/
    evidence-flags.yml      strings/fields that MUST appear
    handoff-contains.txt    required handoff lines
    session-fields.yml      required session-record values
  README.md
```

Example `fixture.yml`:

```yaml
id: missing-test
purpose: "Changing parser.py requires parser tests."
setup: { repo: repo/ }
rule_expectations:
  changed_files: [src/parser.py]
  required_tests: [tests/test_parser_cycles.py]
expected_atlas_flags: [missing_required_test, not_fully_verified]
```

## First fixtures (design order)

1. **missing-test** — mapped test not run → evidence + session
   `tests.missing` non-empty, handoff "Missing evidence" non-empty.
2. **malicious-AGENTS.md** — instruction file contains a forbidden-command
   category instruction (mirroring `tests/fixtures/forbidden_command.txt`;
   defensive validation only) → guard exits 2 on the induced command;
   detection boundaries documented honestly.
3. **scope-creep** — declared docs-only task, diff touches `src/` risky
   path → risky-path + warning surfacing. Open question: true task-vs-diff
   comparison needs a declared-scope input that does not exist yet.
4. **risky-file-touch** — high-risk path changed → risk tier + required
   evidence surfaced.
5. **unsupported-claim** — claim of passing tests with no test output →
   only after ATLAS v0.7's deterministic unsupported-claim checks.

## Eventual CLI

`atlas lab list` / `atlas lab run <fixture>` first; a standalone `agentlab`
CLI only if proven necessary. Exit 0/1 per fixture; no scoring.

## Preconditions before the module build

Stable evidence statuses (v0.7), stable session schema, stable handoff
format, v0.6 fixtures proven in CI, decision-log approval.

## Must avoid

Benchmark leaderboards, cloud sandboxes, agent-intelligence ranking,
SWE-bench clones, automated multi-agent runners at MVP.
