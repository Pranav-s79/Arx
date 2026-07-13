# Arx roadmap: v0 → v1

Ordered build plan for the whole ecosystem. Only ATLAS is implemented; each
phase starts only when the one before is proven with real checks, not just
written. `atlas/ROADMAP.md` remains the product repo's own view; this file
is the ecosystem view and takes precedence on sequencing.

## Done

- **ATLAS v0** — base-only scaffold: copy-only install, Claude+Codex from
  one source, deterministic guard, token-budget checker, summarizers,
  evidence gate, `atlas verify`.
- **ATLAS v0.1** — hardening: CI (Windows+Ubuntu), backup-path test,
  public-repo dogfood, richer audit, repo hygiene.
- **ATLAS v0.2** — rules/evidence core: governance files + yaml-lite parser,
  `atlas doctor`, `atlas context` (Dossier), `atlas evidence` (+ diff-hash
  staleness), guard `--require-evidence`.

## Phase A — ATLAS v0.3: continuity core (in progress)

Derived session records (`.atlas/sessions/*.json`, schema 0.1), `atlas
handoff` → `.atlas/handoff/latest.md`, Dossier embeds latest handoff +
doneDefinition + excluded-context, continuity docs/tests. No hooks.
**Acceptance**: a fresh agent reads the Dossier (with embedded handoff) and
knows what happened, what is missing, and what to do next — proven by a
cold-start test.

## Phase B — ATLAS v0.4: maintenance and hygiene

Doctor improvements, schema validation for session/handoff artifacts,
clearer errors, Windows-path robustness, CI matrix breadth, skill/docs
consistency checks, `atlas update` reconciliation only if it fits the copy
model cleanly. **Acceptance**: ATLAS is easier to update and harder to break.

## Phase C — ATLAS v0.5: Codex portability

Codex workflow docs, doctor agent-awareness (e.g. `--agents claude,codex`),
Codex Dossier kickoff prompt, trust-mode limitation docs, proof that
evidence/handoff output is identical after Codex work. Built against stable
surfaces (AGENTS.md, config, git, artifacts) — never a specific model name.
**Acceptance**: Claude→Codex switch requires no manual re-explanation.

## Phase D — ATLAS v0.6: validation fixtures (AgentLab seed)

Minimal fixtures inside `atlas/tests/` (no agentlab/ folder): missing-test,
scope-creep, risky-file, malicious-instruction-file, unsupported-claim (if
deterministic). **Acceptance**: ATLAS behavior is validated against expected
findings deterministically.

## Phase E — ATLAS v0.7: evidence auditor hardening

Better required-test detection, changed-file classification, policy-warning
clarity, deterministic unsupported-claim checks, factual verification
statuses (verified / partially verified / not verified / missing required
evidence). No subjective scores. **Acceptance**: evidence reports are
trustworthy enough to gate real pushes.

## Phase F — ATLAS v1.0: stable release

CLI freeze (init/doctor/context/evidence/handoff/sessions + rules check /
update if clean), complete docs set (install, workflows for both agents,
Dossier/evidence/handoff/sessions, limitations), examples, all tests green,
no critical TODOs. **Acceptance**: the 10-point v1 checklist in the
implementation blueprint passes end-to-end.

## Phase G+ — future modules (after ATLAS v1, blueprints first)

| Module | Precondition | MVP shape |
|--------|--------------|-----------|
| Vigil | stable schema + 10–20 real sessions | `atlas sessions list/show/timeline`, filters, no scoring |
| AgentLab | v0.6 fixtures proven | fixture schema + manual runner docs, then `atlas lab run` |
| Memory Firewall | 20+ sessions | warnings-only scan + Dossier warning injection |
| Context Graph | docs prove the shape | `.atlas/graph/nodes.yml`/`edges.yml`, Dossier lookup |
| Arx v1 integration | all above | versioned contracts, end-to-end demo, release checklist |

## Standing constraints (all phases)

Local-first; no daemon/server/dashboard/vector DB/cloud; no live hook
telemetry without explicit approval; no subjective scoring; ATLAS stays
narrow; future modules consume artifacts, never widen ATLAS.
