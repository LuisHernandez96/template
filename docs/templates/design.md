---
id: "<number>"
title: "<design title>"
status: draft
created: "<YYYY-MM-DD>"
updated: "<YYYY-MM-DD>"
owner: "<person or role>"
review_record: "../reviews/<design-review-file>.md"
---

# <Design title>

## Problem

State the problem. Name the users or systems affected.

## Goals

- <goal>

## Non-goals

- <non-goal>

## Context and constraints

Link the source material and constraints that shape this design.

## Users and use cases

Describe the actors, primary workflows, and important failure outcomes.

## Boundaries and ownership

Define what this project owns. Define what external systems or teams own.

## Proposed behavior

Describe the behavior and state transitions at the level needed for review.

## Data and interfaces

Describe authoritative data, ownership, inputs, outputs, contracts, and
integration boundaries. Do not define implementation details that belong in the
plan unless they are required for the decision.

## Security, privacy, and safety

Address authorization, data classification, privacy, retention, abuse cases,
and user safety. Mark each item not applicable with a reason.

## Performance and operations

Define performance targets, measurement points, logging, monitoring, failure
handling, recovery, and rollback expectations. Mark each item not applicable
with a reason.

## Alternatives considered

- **<alternative>**: <reason for rejection or deferral>.

## Risks and open questions

- **Risk:** <risk, impact, mitigation, and owner>.
- **Question:** <question, decision needed, and owner>.

## Acceptance outcomes

- <observable outcome>

## Dependencies

- [<related context or ADR>](<relative link>)

## Implementation boundary

State the implementation work that a later approved plan may authorize.
State the work that this design does not authorize.

## Spec-Sync Register

Use `docs/templates/spec-sync-register.md` when this design changes another
document's decision.
