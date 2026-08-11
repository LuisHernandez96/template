---
id: "<number>"
title: "<decision title>"
status: proposed
created: "<YYYY-MM-DD>"
updated: "<YYYY-MM-DD>"
deciders: "<people or roles>"
review_record: "../reviews/<adr-review-file>.md"
supersedes: null
---

# ADR-<number>: <Decision title>

## Context

State the forces, constraints, evidence, and problem that require a durable
decision.

## Decision

State one specific, actionable decision. Define its boundary.

## Alternatives considered

- **<alternative>**: <reason for rejection, deferral, or selection>.

## Consequences

- **Positive:** <benefit>.
- **Negative:** <cost or constraint>.
- **Follow-up:** <required work and tracking vehicle>.

## Security, privacy, performance, and operations

Describe the impact on these controls. Mark a control not applicable with a
reason.

## Related artifacts

- [<design>](<relative link>)
- [<implementation plan>](<relative link>)

## Revisit when

Name the measurable trigger, changed requirement, or new evidence that requires
this decision to be reviewed.

## Amendment or supersession notes

If this ADR amends or supersedes another ADR, link the prior decision and state
the changed boundary. Do not remove the prior ADR.

## Spec-Sync Register

Use `docs/templates/spec-sync-register.md` when this ADR changes another
document's decision.
