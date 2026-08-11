# Architecture Decision Records

Use ADRs for durable choices that affect multiple designs or future work.
Examples include repository shape, runtime stack, data boundaries, deployment
posture, security posture, and integration ownership.

## Lifecycle

Use `proposed`, `accepted`, `superseded`, or `deprecated`.

An accepted ADR remains in the repository. Do not edit its decision silently.
Create a new ADR for a changed decision and link the old ADR to its replacement.

Use `NNN-short-kebab-case-title.md` when the project numbers ADRs. Allocate the
number at merge time and do not renumber an existing ADR.

Use an amendment ADR when the project needs to change a narrow part of an
accepted decision without replacing the complete decision.

## Required content

State the context, decision, alternatives considered, consequences, related
designs and plans, and a named condition that requires the decision to be
revisited.

When an ADR changes another document's decision, use the Spec-Sync Register and
the back-pointer rules in `docs/designs/README.md`.
