# AgentLab (future module)

**Status: research. A clean local documentation-only repository exists at
`agentlab/`; it has no remote and no implementation. The formal readiness
assessment is the implementation gate.**

## Purpose

AgentLab would validate public ATLAS behavior and approved artifact contracts
against deterministic fixture repositories. It would answer whether a known
workflow produced the required exit code, files, fields, warnings, and failure
details. It would never run or rank an agent.

The separate boundary is useful only if a black-box consumer can reduce the
current coupling between contract validation and ATLAS's internal test
implementation. Moving or importing ATLAS business logic would fail that
test.

## Evidence already available

- Multiple labeled synthetic categories cover runner output, diffs, sessions,
  handoffs, commands, malformed records, future schemas, and lifecycle cases.
- Disposable-repository workflows exist inside ATLAS tests.
- The validated ATLAS checkpoint passes Ubuntu and Windows CI.
- Session JSON has explicit schema `0.1` and strict unsupported-version
  behavior.

This evidence proves mechanical testability. It does not prove adoption,
production reliability, another implemented module's need, or standalone
product demand.

## Open contract and ownership gaps

1. Evidence and handoff Markdown do not embed a format version. AgentLab must
   not invent one or treat the diff-hash marker as a version.
2. The session reader validates only a subset of the documented schema, and
   `evidence.policyViolations` is inconsistent between the real producer and
   generated synthetic records.
3. The current ATLAS fixture runner imports internal modules. A standalone
   runner must use the public `atlas` executable and artifacts only.
4. No second implemented Arx module consumes the contracts today.
5. The local AgentLab repository has no remote or pull-request target.
6. An AgentLab fixture-manifest and report contract is not yet approved.

## Preconditions before implementation

1. `agentlab-readiness-assessment.md` records `GO` or an exact
   `CONDITIONAL GO` subset.
2. Every validated artifact has truthful version discrimination, with unknown
   versions rejected rather than guessed.
3. The assessment demonstrates that separate black-box ownership reduces
   coupling and does not merely duplicate ATLAS tests.
4. D-011's separate-repository rule and hard product boundaries remain in
   force.
5. The repository/branch can be reviewed independently; lack of a remote is
   reported rather than worked around inside Arx.

## Smallest permissible Phase 0 shape

If the gate passes, Phase 0 may provide only deterministic `list`, `verify`,
and `run` commands, closed fixture actions, one disposable Git repository per
fixture, public-CLI invocation, strict contract checks, and deterministic
JSON/Markdown reports. The exact manifest is defined only in the approved
implementation milestone.

## Must avoid

Agents, model calls, scoring, benchmarks, leaderboards, dashboards, cloud
runners, arbitrary command execution, ATLAS-internal imports, persistent user
state, network claims stronger than the runner can enforce, and real-adoption
claims based on synthetic inputs.
