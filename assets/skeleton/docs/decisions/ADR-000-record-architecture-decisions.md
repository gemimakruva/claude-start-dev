# ADR-000: Record architecture decisions

**Status:** Accepted
**Date:** {{DATE}}

## Context

{{PROJECT_NAME}} will accumulate significant architectural choices. Without a
record, the reasoning behind decisions is lost and gets re-litigated.

## Decision

We will keep Architecture Decision Records (ADRs) in `docs/decisions/`, one
markdown file per decision, using `_ADR_TEMPLATE.md`.

## Consequences

- New contributors can understand *why*, not just *what*.
- Decisions become reviewable and reversible with context.
- Small ongoing cost: write an ADR for each significant choice.
