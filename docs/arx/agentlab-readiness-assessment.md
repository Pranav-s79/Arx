# AgentLab readiness assessment

Assessment date: 2026-07-13

Decision: **NO-GO — preserve the fixtures inside ATLAS and collect stronger
contract and ownership evidence.**

This decision concerns AgentLab Phase 0 only. It does not weaken the separate
repository boundary in [D-011](decision-log.md), and it does not authorize an
AgentLab implementation inside Arx or ATLAS.

## Proposed responsibility

AgentLab would be a deterministic, black-box fixture runner for validating
public module behavior and approved artifact contracts. It would not run or
score agents, judge model intelligence, host a dashboard, provide a cloud
service, replace module tests, or define governance policy.

## Evidence inspected

Repository state was inspected at these local commits:

- Arx foundation: `0bf4c1a`
- ATLAS: `bfe2df6`, version `1.0.0rc2`
- documentation-only AgentLab repository: `2f8aafa`

The ATLAS corpus contains 34 hand-authored manifest cases across runner output,
diff, session, handoff, and command categories. Running
`python tests/test_synthetic_fixtures.py` on 2026-07-13 exercised the real
ATLAS scripts and produced 136 passing assertions with no failures. The
generated corpus contains 146 files and its checked-in generator supports a
deterministic `--check` mode. ATLAS CI runs on Ubuntu and Windows and exercises
native Python, POSIX-shell, Windows PowerShell 5.1, and PowerShell 7 paths.

All of that is synthetic mechanical evidence. No schema-valid, non-synthetic
`.atlas/sessions` records were found in the workspace, and the corpus manifest
explicitly prohibits presenting its cases as dogfood or field data.

## Preconditions

| Precondition | Result | Evidence |
|---|---|---|
| Multiple deterministic fixture categories exist | Met | 34 cases in five categories; 136 assertions pass through ATLAS behavior. |
| Cross-platform mechanics exist | Met | ATLAS CI has Ubuntu and Windows jobs, including both Windows PowerShell generations. |
| Artifact contracts are stable enough for an independent consumer | **Not met** | Sessions identify schema `0.1`, but the reader validates only a subset, accepts extensions, and does not discriminate evidence sessions from checkpoints by `recordType`. Evidence, handoff, and Dossier Markdown have no embedded contract version. |
| Validation logic is outgrowing ATLAS-specific tests | **Not met** | The corpus validates ATLAS internals and imports `atlas_common`, `atlas_doctor`, and `atlas_evidence` from the shipped layer. No second implemented module consumes these contracts. |
| Cross-module contract testing has a clear owner | **Not met** | Arx names the proposed boundary, but there is no approved provider/consumer compatibility process or second provider/consumer pair. |
| Separation reduces coupling | **Not proven** | A runner built today would either copy ATLAS rules or depend on non-public ATLAS scripts, increasing coupling while duplicating a passing cross-platform suite. |
| A locked decision approves implementation | **Not met** | D-011 requires an explicit readiness GO or CONDITIONAL GO; this assessment records NO-GO. |

## Blocking contract findings

1. `atlas_cli.sessions.validate` checks schema `0.1` and selected nested fields,
   but does not reject unknown fields or require `recordType`. A separate
   validator cannot safely invent stricter semantics than the provider.
2. Evidence-created session records omit `recordType`; checkpoints use
   `recordType: "checkpoint"` and may set `evidence.reportPath` to `null`.
   These variants are tested behavior but not a discriminated contract family.
3. Evidence, handoff, and Dossier Markdown formats do not carry an embedded
   version. Treating their current shape as a versioned cross-module contract
   would contradict D-016.
4. `evidence.policyViolations` has no approved cross-module meaning: the real
   producer derives it from broad warnings while generated synthetic records
   may leave it empty. D-018 therefore forbids semantic interpretation.
5. The existing synthetic runner reaches into ATLAS implementation modules.
   Moving it unchanged would not be black-box validation and would make
   AgentLab depend on ATLAS internals.

## What synthetic fixtures prove

They prove deterministic parsing, warning and failure recognition, malformed
input handling, path handling, bounded artifact checks, and current CLI/script
behavior under the tested operating systems. They can later seed a black-box
compatibility suite after contracts are approved.

They do not prove real adoption, field reliability, cross-module demand,
recurring user failures, or that a separate repository lowers maintenance
cost.

## Re-entry gate

Reassess AgentLab only after all of the following are true:

1. ATLAS publishes truthful version/type discrimination for every artifact
   AgentLab would consume, including evidence and handoff variants.
2. Provider tests define required fields, optional fields, extension behavior,
   and unsupported-version behavior without ambiguous `policyViolations`
   semantics.
3. A second implemented consumer or provider demonstrates a concrete
   cross-repository compatibility need that ATLAS-local tests cannot own.
4. A black-box prototype can invoke only public CLI behavior and approved
   artifacts; it must not import ATLAS internals.
5. Arx records a new locked GO or narrowly scoped CONDITIONAL GO decision.

Until then, the smallest valid step is to keep the corpus in ATLAS, fix
contracts through separate ATLAS changes only when independently justified,
and collect real usage evidence. AgentLab Phase 0 is not implemented.

## Innovation budget

One candidate was considered: a canonical SHA-256 reproducibility fingerprint
over a future fixture manifest, inputs, and tool versions. It is **deferred**.
There is no independent runner or approved manifest contract today, so adding
the fingerprint would solve no current repository problem and would fail the
innovation gate. No original improvement is implemented in this milestone.
