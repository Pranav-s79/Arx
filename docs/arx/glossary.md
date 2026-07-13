# Arx glossary

- **Arx** — the ecosystem and this documentation-first control repository.
- **Module** — an independently versioned Arx product boundary with its own
  repository. A documentation-only repository is not an implementation.
- **ATLAS** — the first implemented module: local-first repository governance,
  context, evidence, continuity, and bounded session inspection. Version
  observed here: `1.0.0rc2`, release/publishing pending.
- **Dossier** — the bounded task-context file written by `atlas context` at
  `.atlas/context/atlas-context.md`; an ATLAS feature, not a module.
- **Layer** — an authored set of files under ATLAS `layers/base/`, copied into
  a target repository by install/init.
- **Recipe** — a named selection of ATLAS layers; the current product ships
  the base recipe.
- **Copy model** — the shipped architecture: project-local files are authored
  in the ATLAS layer and copied with backups. The historical
  compile/review/apply pipeline is deferred by D-001.
- **Guard** — ATLAS's deterministic pre-command/path policy check with
  hard-blocked, gated, and approval-required behavior.
- **Governance files** — `rules.yml`, `risk-map.yml`, and `test-map.yml` in an
  ATLAS-managed repository.
- **Evidence artifact** — `.atlas/evidence/evidence-latest.md`; factual
  Markdown with a load-bearing diff-hash marker. The marker proves staleness
  relative to the visible diff, not truth, review, or a format version.
- **Evidence gate** — the required stop before push/deploy/publish/release;
  scripts can validate freshness, but cannot certify human review.
- **Session record** — append-only `.atlas/sessions/<timestamp>.json`, schema
  `0.1`. Evidence records omit `recordType`; manual checkpoints use
  `recordType: "checkpoint"`.
- **Checkpoint** — an explicitly non-verifying session snapshot whose
  `evidence.reportPath` is `null` and status is `missing_evidence`.
- **Handoff** — atomically replaced `.atlas/handoff/latest.md`; compact agent-
  neutral continuity pointer. History remains in session records.
- **Synthetic fixture** — labeled, generated or hand-authored test input used
  for deterministic mechanics. It is never real adoption or field evidence.
- **Vigil** — deferred standalone objective session-analysis module. Its
  original Phase 0 reader already ships inside ATLAS.
- **AgentLab** — research boundary for a possible deterministic black-box
  fixture runner. No implementation or remote exists yet.
- **Memory Firewall** — deferred advisory recurrence detector over real
  session history; no implementation exists.
- **Context Graph** — deferred separate repository-mapping concept. It is not
  the Dossier, and no graph/index implementation or approved schema exists.
- **Readiness gate** — evidence-backed conditions that must pass before a
  module implementation begins. Synthetic mechanics never substitute for a
  gate that requires real usage.
