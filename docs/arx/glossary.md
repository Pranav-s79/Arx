# Arx glossary

- **Arx** — the whole ecosystem (this repo root).
- **ATLAS** — the first/current implemented tool: a lightweight, local-first
  repo governance compiler + deterministic evidence auditor for Claude Code
  and Codex. Lives in `atlas/` (its own git repo).
- **Layer** — an authored set of files (`atlas/layers/base/`) copied verbatim
  into a target repo by `atlas install`.
- **Recipe** — a named selection of layers; v0–v0.3 has only `base`.
- **Guard** — `.atlas/scripts/guard_precommand.py`: deterministic PreToolUse
  check with three tiers (hard-block / gated / approval-required).
- **Governance files** — `.atlas/rules.yml` (additive guard patterns,
  approval actions, doneDefinition), `.atlas/risk-map.yml` (risky path →
  tier + reason), `.atlas/test-map.yml` (changed path → suggested test).
- **Evidence artifact** — `.atlas/evidence/evidence-latest.md`: diff summary,
  test summary, risky paths, suggested tests, warnings, approval checklist,
  plus a sha256 diff hash the guard uses for staleness checking.
- **Evidence gate** — the mandatory stop before push/deploy/publish/release;
  enforced mechanically by the guard (`--allow-gated` / `--require-evidence`).
- **Dossier** — the context bundle written by `atlas context`
  (`.atlas/context/atlas-context.md`): smallest sufficient task context.
  (Unrelated: `atlas/docs/research/atlas-research-dossier.md` is a research
  document that predates this naming.)
- **Session record** — `.atlas/sessions/<timestamp>.json`: flat, derived,
  machine-readable facts about one work session (schema in
  `data-contracts.md`). Raw factual memory; agents don't read it by default.
- **Handoff** — `.atlas/handoff/latest.md`: compact, agent-neutral bridge to
  the next session; the only memory an agent loads by default.
- **Doctor** — `atlas doctor`: PASS/WARN/FAIL readiness report with a 0–100
  score (diagnostic only, never blocks).
- **Vigil** — future objective session/evidence reader. No subjective scores.
- **AgentLab** — future fixture-based validation suite for ATLAS behavior.
- **Memory Firewall** — future frequency-based repeated-failure warning layer
  over session records.
- **Context Graph / Knowledgebase** — future local node/edge repo memory map
  feeding the Dossier; docs-only today.
- **Copy model** — the shipped v0.2 architecture: config authored once in
  `layers/base/`, copied at install, `rules.yml` consumed live. The
  compile → `.atlas/generated/` → review/apply pipeline is a documented
  future design only.
