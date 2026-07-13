# Vigil (future standalone module)

**Status: deferred. A clean local documentation-only repository exists at
`vigil/`; it has no remote and no implementation.**

## Current behavior already owned by ATLAS

ATLAS implements the bounded read-only surface originally described as Vigil
Phase 0:

```text
atlas sessions list
atlas sessions show <session-id>
atlas sessions timeline
```

The reader validates schema `0.1`, rejects malformed or unsupported records,
provides objective filters, supports stable JSON, and bounds output. That is
implemented ATLAS behavior, not standalone Vigil.

## Potential standalone purpose

Vigil could exist only to answer objective cross-session questions or exports
that real users repeatedly need and that the existing reader cannot serve
without bespoke analysis. It never judges whether an agent was intelligent,
good, or productive.

## Preconditions before any standalone build

1. At least 20 schema-valid, non-synthetic sessions from ordinary work in at
   least one real repository.
2. Schema and verification semantics remain compatible during collection.
3. At least two documented objective questions cannot be answered by current
   `list`, `show`, `timeline`, filters, or JSON output.
4. A separate release boundary demonstrably reduces coupling. If one small
   ATLAS filter or export closes the need, standalone Vigil remains deferred.
5. A locked decision approves the split.

## Evidence boundary

Synthetic records can prove parsing, order, filters, limits, malformed-input
handling, and rendering. Only real sessions can prove practical schema
stability, repeated retrospective need, adoption, or a separate product
boundary. No qualifying real session archive was found in scope on
2026-07-12.

## Must avoid

Dashboards, watch mode, daemons, scoring, rankings, recommendations presented
as objective facts, databases, cloud services, trace capture, and reading the
session archive into agent context by default.
