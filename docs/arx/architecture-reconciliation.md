# Architecture source reconciliation

Date: 2026-07-12

The imported architecture source was preserved unchanged at commit
`742359b` before normalization. This record explains each material conflict
and applies the repository's authority order: tested behavior, locked
decisions, versioned contracts, module boundaries, roadmap, current module
documentation, historical handoffs/blueprints, then new proposals.

| Conflict | Resolution | Authority |
|---|---|---|
| Older documents say future module folders must not exist; four local repositories now exist. | Keep the clean, one-commit repositories as documentation-only boundaries. They contain no implementation, have no remotes, and are not tracked by Arx. Arx owns current ecosystem policy. | Actual repository state plus 2026-07-12 owner direction |
| Roadmap and handoff call ATLAS v0.3-v1 future work. | Record tested ATLAS `1.0.0rc2` as implemented and release-pending. Do not deploy, tag, publish, or reopen release work. | ATLAS `pyproject.toml`, current code/tests, and release-readiness docs |
| D-009 required future capability to begin inside ATLAS. | D-011 preserves narrow/no-scoring constraints but supersedes the universal placement rule: major modules use separate repositories after explicit readiness approval. | New owner direction, recorded rather than silently replacing D-009 |
| AgentLab preconditions differ across old blueprint, roadmap, root design, nested snapshot, and new brief. | The readiness assessment is the sole current gate. Multiple fixtures and CI prove mechanics; they do not prove adoption or a separate owner. Evidence/handoff version discrimination remains unresolved. | Tested behavior, current contracts, and new brief |
| Schema 0.1 docs omit checkpoint `recordType` and nullable evidence path; current readers do not reject unknown record types. | D-013 records the producer shape and nullable path without inventing a new version, while preserving strict record-type validation as an explicit gap. | Tested ATLAS behavior and D-005 process |
| Schema 0.1 docs do not define additional-field behavior; current readers accept fields used for synthetic provenance. | D-017 makes the core shape extension-tolerant while withholding shared meaning from unknown fields unless D-005 approves it. | Tested ATLAS reader and generated corpus |
| `evidence.policyViolations` sounds strict, but the real producer copies broad warnings into it while generated synthetic records may leave it empty. | D-018 makes the field non-consumable until a separate ATLAS fix and contract decision align behavior and fixtures. | Actual producer and deterministic generator |
| D-010 says handoffs are capped at 80 lines; implementation may append a truncation notice, and Dossier truncation appends a blank plus notice. | D-013 records the tested physical maxima: 81 handoff lines and 152 Dossier lines. | Tested ATLAS implementation and doctor check |
| Memory Firewall drafts use `partial`/`unknown` status values and disagree on history threshold. | Use schema 0.1 values exactly and the stricter 20-real-session minimum. Do not claim a per-file missing-test relation without a defined governance join. | Versioned contract plus conservative readiness rule |
| `FABLE_LIVE_HANDOFF.md` calls itself current but has duplicate stale checkpoints and a missing-document reference. | Preserve the work log and add a superseded banner. Current state lives in this repository's README, registry, decisions, and readiness documents. | Current repository state |
| The master prompt calls ATLAS a rules compiler, contrary to D-001 and shipped behavior. | Preserve it as historical planning input and add a banner; D-001 and actual copy-model behavior govern. | D-001 and tested repository behavior |

## Duplicate ownership rule

Nested future-module `docs/design.md` files are scaffold-time snapshots. They
must not be edited as part of the Arx foundation commit. Before any module is
implemented, its repository may deliberately take ownership of module-level
implementation documentation, while Arx retains ecosystem status,
cross-module contracts, readiness gates, and build order.

## Operational limits found

- The Arx local repository initially had no configured remote.
- `https://github.com/Pranav-s79/Arx` exists but has no branches or commits,
  so it cannot serve as a pull-request base yet.
- The future module repositories have no remotes; no repository URL is
  invented in `modules.yml`.
- No non-synthetic `.atlas/sessions/*.json` history and no documented real
  Dossier miss were found in the scoped workspace.
