# Agent validation landscape

Research date: 2026-07-13

This review is intentionally narrow: deterministic software validation,
fixture isolation, artifact contracts, and provenance relevant to the proposed
AgentLab boundary. Findings are facts from primary sources unless marked as an
Arx inference. No external code or schema was copied.

| Source | Primary finding | Relevance to Arx | Decision |
|---|---|---|---|
| [SWE-bench evaluation harness](https://github.com/SWE-bench/SWE-bench) and [runner source](https://github.com/SWE-bench/SWE-bench/blob/main/swebench/harness/run_evaluation.py) | The MIT-licensed project isolates repository evaluations in reproducible environments and emits per-instance/run reports. Its full design includes Docker, datasets, predictions, and model evaluation. | Isolation and deterministic reports support the proposed fixture-runner shape. The benchmark, model-scoring, leaderboard, cloud, and Docker-heavy scope do not fit Phase 0. | Adopt the isolation/reporting lesson only; reject benchmark and agent-evaluation scope. |
| [pytest temporary-path fixtures](https://docs.pytest.org/en/stable/how-to/tmp_path.html) | pytest gives each test a unique temporary directory and documents retention and concurrency behavior. pytest is MIT licensed. | A future runner should give each fixture an isolated repository and test cleanup explicitly, including Windows behavior. | Adopt as a testing pattern; do not make pytest part of a future runtime solely for fixture isolation. |
| [Python `tempfile`](https://docs.python.org/3/library/tempfile.html) and [`subprocess`](https://docs.python.org/3/library/subprocess.html) | The standard library provides cross-platform temporary directories with automatic cleanup and argument-vector subprocess execution with explicit working directory, environment, timeout, and captured results. Documentation is PSF-licensed; examples are Zero-Clause BSD. | These APIs are sufficient for a minimal local runner and avoid shell-string quoting and global Git configuration. | Adopt for a future implementation after GO; no dependency added now. |
| [JSON Schema 2020-12 core](https://json-schema.org/draft/2020-12/json-schema-core) and [schema identification guidance](https://json-schema.org/understanding-json-schema/reference/schema) | JSON Schema distinguishes dialect identification through `$schema` and document identity through schema identifiers. Validation behavior must be selected deliberately rather than inferred from an unlabeled shape. | This reinforces Arx D-005 and D-016: AgentLab must not assign invented versions to current Markdown artifacts or guess unsupported variants. | Adopt the explicit-discrimination principle; reject adding JSON Schema or a validator dependency before provider contracts exist. |
| [Pact provider verification](https://docs.pact.io/provider) and [how Pact works](https://docs.pact.io/getting_started/how_pact_works) | MIT-licensed Pact verifies a consumer-declared contract against a real provider in a controlled local/CI state. It separates consumer expectations from provider verification. | AgentLab would need a real provider/consumer compatibility relationship, not merely a relocated provider test suite. Arx currently has only ATLAS as an implemented module. | Adopt the ownership lesson; reject Pact itself because Arx artifacts are local files/CLI outputs and no second consumer exists. |
| [GitHub Actions job matrices](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations) | A matrix runs equivalent jobs across selected operating systems and versions. | ATLAS already validates Ubuntu and Windows mechanics. A future separate runner should preserve the same minimum OS coverage with versions justified by its own package metadata. | Adopt as a future acceptance criterion; no new workflow in this NO-GO milestone. |

## Synthesis

Comparable systems consistently separate test inputs, isolated execution, and
machine-readable results. Contract-testing systems also require an explicit
consumer expectation and provider verification boundary. The Arx inference is
that AgentLab's proposed architecture is plausible, but its present extraction
would be premature: the only implementation is ATLAS, its current corpus uses
ATLAS internals, and several proposed input formats are not independently
version-discriminated.

The research therefore supports the NO-GO in
[the readiness assessment](../arx/agentlab-readiness-assessment.md), not a
smaller substitute implementation.
