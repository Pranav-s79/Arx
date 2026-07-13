# Arx shared artifact contracts

These contracts are the foundation of every Arx tool. ATLAS produces them;
future modules (Vigil, AgentLab, Memory Firewall, Context Graph) consume
them. Every contract is versioned; consumers must check the version before
reading. Changes require a `decision-log.md` entry (D-005).

## 1. Session record — `.atlas/sessions/<timestamp>.json`

Purpose: machine-readable factual memory of one work session. Derived from
deterministic repo state (git + evidence) — no live hooks, no transcripts,
no secret values, no subjective scores.

Schema `0.1` (adopted 2026-07-09, decision D-006; supersedes the earlier
flat draft):

```json
{
  "schemaVersion": "0.1",
  "sessionId": "2026-07-09T18-52-00Z",
  "timestamp": "2026-07-09T18:52:00Z",
  "repoRoot": "C:/path/to/repo",
  "git": {
    "branch": "main",
    "commitBefore": "sha-or-null",
    "commitAfter": null,
    "dirtyBefore": true,
    "dirtyAfter": null
  },
  "task": { "title": "text-or-null", "source": "manual | unknown",
            "promptPath": null },
  "agent": { "name": "text-or-null", "adapter": "claude | codex | none | unknown" },
  "changedFiles": [
    { "path": "src/x.py", "status": "modified | added | deleted | renamed | copied | unmerged",
      "riskTier": "low | medium | high | unknown", "riskReason": "" }
  ],
  "tests": { "detectedCommands": ["pytest -q"], "required": ["pytest -q"],
             "missing": [], "status": "verified | partially_verified | not_verified | missing_evidence",
             "result": "passed | failed | unknown" },
  "evidence": { "status": "verified | partially_verified | not_verified | missing_evidence",
                "reportPath": ".atlas/evidence/evidence-latest.md",
                "warnings": [], "missingEvidence": [], "policyViolations": [],
                "unsupportedClaims": [] },
  "handoff": { "path": ".atlas/handoff/latest.md", "created": false },
  "assumptions": [], "notes": []
}
```

Deterministic v0.3 field rules:
- `sessionId` = filename stem (UTC `%Y-%m-%dT%H-%M-%SZ`, `-2`/`-3` suffix on
  collision). Records are append-only; never modified or deleted.
- `git.commitBefore` = `git rev-parse HEAD` (the diff base);
  `git.commitAfter` and `git.dirtyAfter` are always `null` in v0.3
  (reserved for future tooling once work is committed).
- `task.source` = `"manual"` when `--task` was given, else `"unknown"`;
  `task.promptPath` = `null` (single-file Dossier has no task-brief file).
- `agent.adapter` derived from `agent.name` (contains "claude" → `claude`,
  "codex" → `codex`, other → `none`, absent → `unknown`).
- `changedFiles[].status` mapped from NUL-delimited `git status --porcelain`
  XY codes; rename/copy destinations and paths containing spaces are retained;
  `riskTier`/`riskReason` from `risk-map.yml` match (no match → `low` with
  empty reason; risk-map unreadable → `unknown`).
- `tests.required` = suggested tests from `test-map.yml` for the changed
  files. `detectedCommands` contains only recognizable pytest, npm/Jest, Go,
  or Cargo output; `missing` lists required commands not so observed.
  `tests.status` and `evidence.status` use the four factual v0.7 states.
  `verified` requires passing output for every required command; it never
  replaces the human approval checklist.
- `evidence.missingEvidence` gives exact absent or unusable evidence.
  `unsupportedClaims` contains only failed checks for explicit finite
  `atlas evidence --claim` values; natural-language claim detection is
  deliberately deferred.
- `handoff.created` = whether `latest.md` existed when the record was
  written (evidence usually runs before handoff, so typically `false` for
  the current session and `true` when a prior handoff exists).

Deviation from the ecosystem blueprint (documented): `matchedRules` is
`riskReason` — risk-map entries carry reasons, not rule ids.

## 2. Handoff — `.atlas/handoff/latest.md`

Purpose: compact human/agent-readable bridge to the next session. Hard cap
80 lines. Always fully overwritten (history lives in `sessions/`). Sections,
in order:

```
# Atlas handoff        (+ generated timestamp, source session id)
## Task                ## Agent
## Completed           (the outgoing agent's --note, else "(no note provided)")
## Files changed       (path — status — risk, capped list)
## Evidence            (artifact path/presence, evidence.status, tests.status)
## Missing evidence    (missing required tests, key warnings)
## Known risks         (risky files + policy warnings, capped)
## Next recommended task   (deterministic rule from missing tests/risks)
## Do not do next      (gate rules + rules.yml approvalRequired items)
## Read first          (files the next agent should open, in order)
## Useful commands     (atlas commands + suggested tests)
## Continuation prompt (fenced, paste-ready for Claude/Codex)
```

Rules: never pretends unverified work is verified; states missing evidence
explicitly; small enough for Dossier embedding; `--note` is the only
free-text input.

## 3. Dossier — `.atlas/context/atlas-context.md`

Single file in v0.2/v0.3 (repo behavior wins over the multi-file
`.atlas/context/latest/` design, which is deferred to Dossier v0.4+).
Hard cap 150 lines. v0.3 sections added to the v0.2 base: definition of
done (from `rules.yml doneDefinition`), latest handoff embed (first ≤20
non-blank lines), deliberately-excluded-context note. No LLM relevance, no
vector DB.

## 4. Evidence artifact — `.atlas/evidence/evidence-latest.md`

The diff-hash marker line is load-bearing and unchanged through v0.7
(`<!-- atlas-evidence-diff-sha256: ... -->` — load-bearing for the guard's
staleness check; never alter its format), git status, diff summary, test
summary, risky paths, suggested tests, warnings, requested command,
approval checklist.

## 5. Decision log — `docs/arx/decision-log.md`

Entry shape: ID, date, decision, reason, rejected alternatives, impact.
Locked decisions listed there govern all modules.

## 6. Context Graph (future, docs-only)

Node/edge YAML sketches live in `context-graph-knowledgebase.md`. No
machine-readable graph files until the docs prove the shape.
