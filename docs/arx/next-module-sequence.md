# Evidence-backed next-module sequence

Decision date: 2026-07-13

AgentLab Phase 0 is formally NO-GO, and Vigil, Memory Firewall, Context Graph,
and an internal repository index all lack their required real evidence. The
next milestone is therefore evidence collection through ordinary ATLAS use,
not another implementation.

## Sequence

| Order | Action | Exit evidence | What remains prohibited |
|---|---|---|---|
| 1 | Review the Arx foundation and readiness PRs. | Coherent control documents accepted by the owner; no self-merge. | Direct pushes to `main`; ATLAS deployment, tag, PyPI publication, or release work. |
| 2 | Use ATLAS during ordinary repository tasks and retain truthful repo-local artifacts. | At least 20 schema-valid, explicitly non-synthetic sessions; provenance distinguishes ordinary work from fixtures. | Manufacturing sessions, relabeling fixtures, centralized conversation collection, or adoption claims. |
| 3 | Record unmet session-inspection questions and Dossier misses as they occur. | Two distinct objective queries not served by ATLAS for Vigil; separately, two independent real Dossier misses of the same causal class for an index. | Designing outputs or schemas before a real observation; treating absence of evidence as a feature request. |
| 4 | Reassess AgentLab only when its contract and ownership gate changes. | Version/type discrimination for consumed artifacts, provider contract tests, and a second implemented provider or consumer needing black-box compatibility validation. | Importing ATLAS internals into AgentLab or moving the corpus merely to create a repository. |
| 5 | Reassess Vigil. | The 20-session floor, two unserved objective questions, and a comparison showing a separate boundary beats a small ATLAS query/export. | Scores, dashboards, monitoring, or duplicated session commands. |
| 6 | Reassess Memory Firewall. | The 20-session floor, two human-confirmed harmful recurrences, exact rule contracts, and a disposition-complete shadow evaluation. | Synthetic necessity claims, invented joins, model inference, persistent agent memory, or blocking behavior. |
| 7 | Reassess a small internal index, then Context Graph only if needed. | Two qualifying Dossier misses and deterministic replay first; stable released ATLAS, broader real history, and proof the helper is insufficient before a separate module. | Graph/database/vector/embedding systems, universal memory, or calling the helper Context Graph. |

The gates are independent: 20 sessions alone does not approve Vigil or Memory
Firewall, and the session count does not substitute for Dossier misses.

## Evidence handling

- Keep ordinary-use artifacts repo-local unless the owner explicitly chooses
  a narrower, reviewed export.
- Never capture secrets or conversations to satisfy a threshold.
- Preserve schema versions, session IDs, repository/commit provenance, and the
  distinction between synthetic and non-synthetic inputs.
- Treat malformed or unsupported records as excluded evidence with a visible
  reason, not as silently coerced data.
- Record observations before proposing the rule or index intended to solve
  them.

## Innovation budget

No original improvement is selected for implementation. The AgentLab
reproducibility fingerprint remains deferred, and no recurrence detector or
repository index has repository evidence sufficient to pass the innovation
gate. This preserves the budget for a later milestone with real acceptance
evidence.
