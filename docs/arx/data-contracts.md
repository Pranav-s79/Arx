# Arx shared artifact contracts

This document records the artifact expectations ATLAS currently implements.
Future modules may consume them only after their own readiness gates. Session
JSON is explicitly versioned; evidence, handoff, and Dossier Markdown are
documented formats but are not self-versioned as of ATLAS `1.0.0rc2`. That is
a contract-readiness gap, not permission to guess a version. Changes require
a `decision-log.md` entry (D-005).

## 1. Session record — `.atlas/sessions/<timestamp>.json`

Purpose: machine-readable factual memory of one work session. Derived from
deterministic repo state (Git + evidence), with no live hooks, transcript
capture, or subjective scores. The session record does not persist raw file
contents or full transcripts. Evidence generation still processes the Git
diff and caller-supplied test output, so this is not a secrecy guarantee.
Records persist repository roots, file paths, branches, and caller-supplied
task/agent/note text without redaction. Callers must not put secrets or
unnecessary personal data in those inputs, and must protect artifacts with
ordinary repository access controls.

Schema `0.1` (adopted 2026-07-09, decision D-006; supersedes the earlier
flat draft; checkpoint evolution ratified by D-013):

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

Current schema-0.1 field rules (originated in ATLAS v0.3):
- Evidence-derived records omit `recordType`. A manual checkpoint record has
  `recordType: "checkpoint"`. These are the two shapes current producers
  write. The current ATLAS session reader does not validate this field, and
  the handoff reader treats any non-`checkpoint` value as evidence; strict
  record-type rejection is therefore an open validation gap (D-013).
- `sessionId` = filename stem (UTC `%Y-%m-%dT%H-%M-%SZ`, `-2`/`-3` suffix on
  collision). Records are append-only; never modified or deleted.
- `git.commitBefore` = `git rev-parse HEAD` (the diff base);
  `git.commitAfter` and `git.dirtyAfter` are currently always `null`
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
  files. `detectedCommands` contains only recognizable pytest, npm-family
  (Jest/Mocha/Vitest), Go, Cargo, or Python `unittest` output; `missing` lists
  required commands not so observed.
  `tests.status` and `evidence.status` use the four factual states.
  `verified` requires passing output for every required command; it never
  replaces the human approval checklist.
- `evidence.missingEvidence` gives exact absent or unusable evidence.
  `unsupportedClaims` contains only failed checks for explicit finite
  `atlas evidence --claim` values; natural-language claim detection is
  deliberately deferred.
- `evidence.policyViolations` is not an approved consumer signal. The current
  evidence producer copies all `warnings` into it, including conditions that
  are not policy violations, while generated synthetic records may leave it
  empty. Consumers must ignore this field until producer behavior, fixtures,
  reader validation, and a D-005 decision align it (D-018).
- `evidence.reportPath` is a repo-relative string for evidence-derived
  records and `null` for manual checkpoints, because a checkpoint explicitly
  makes no verification claim.
- `handoff.created` = whether `latest.md` existed when the record was
  written (evidence usually runs before handoff, so typically `false` for
  the current session and `true` when a prior handoff exists).

Compatibility rule (D-017): the current ATLAS reader validates a bounded
subset of required structure and verification-status fields, not this entire
documented shape, and accepts additional fields. Synthetic records use that
behavior for labeled provenance such as `synthetic`, `fixtureId`, and
`generatorVersion`. Unknown fields have no shared meaning; consumers may
preserve or ignore them but must not interpret them without a D-005 decision.
Rejecting every additional field would be incompatible with current ATLAS
records. Full strict schema validation remains an open readiness gap.

Deviation from the ecosystem blueprint (documented): `matchedRules` is
`riskReason` — risk-map entries carry reasons, not rule ids.

## 2. Handoff — `.atlas/handoff/latest.md`

Purpose: compact human/agent-readable bridge to the next session. Up to 80
content lines, plus one deterministic truncation-notice line when needed
(81 total; D-013). Always atomically overwritten (history lives in
`sessions/`). Sections, in order:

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
explicitly; small enough for Dossier embedding. `--note` is the only free-text
input for an ordinary evidence-derived handoff. An explicit manual checkpoint
also accepts `--task` and `--agent` and records itself as non-verifying.

Format identity: the Markdown artifact does not embed a schema or format
version as of ATLAS `1.0.0rc2`. A consumer may bind exact expectations to a
declared compatible ATLAS version, but must not invent or infer an artifact
version. This is an open AgentLab readiness gate.

## 3. Dossier — `.atlas/context/atlas-context.md`

Single file in current behavior (repo behavior wins over the historical
multi-file `.atlas/context/latest/` design, which remains deferred).
The current output retains at most 150 lines before its truncation suffix. It
includes definition of done (from `rules.yml doneDefinition`), the latest
handoff head (first ≤20 non-blank lines), and a deliberately-excluded-context
note. No LLM relevance or vector DB. A truncated Dossier contains 150 retained
lines, one blank separator, and one deterministic notice: 152 physical lines,
151 non-blank at most (D-013).

## 4. Evidence artifact — `.atlas/evidence/evidence-latest.md`

The artifact includes Git status, diff and test summaries, risky paths,
suggested tests, warnings, the requested command, and an approval checklist.
Its diff-hash marker is load-bearing and unchanged through the current ATLAS
`1.0.0rc2` checkpoint:
`<!-- atlas-evidence-diff-sha256: ... -->`. The guard's staleness check depends
on that exact marker shape.

The evidence Markdown does not embed a schema or format version as of ATLAS
`1.0.0rc2`. The diff hash is a staleness marker, not a version identifier.
Consumers must bind documented expectations to an explicit compatible ATLAS
version or stop; they must not guess a format version.

## 5. Decision log — `docs/arx/decision-log.md`

Entry shape: ID, date, decision, reason, and the decision or source it
supersedes. Locked decisions listed there govern all modules.

## 6. Context Graph (future, docs-only)

Historical node/edge sketches are preserved in repository history. No
machine-readable graph files are approved unless repeated real Dossier misses,
deterministic replay, and a new decision prove and version the smallest shape.

## 7. Fixture manifests

ATLAS's `tests/fixtures/synthetic/manifest.json` is an internal synthetic-test
manifest with `schemaVersion: "1"`. It is not an approved AgentLab fixture
contract and does not establish a cross-module schema. A future AgentLab
manifest requires its own explicit decision, strict parser, compatibility
rule, and provenance requirements.
