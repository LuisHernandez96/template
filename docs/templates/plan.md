---
id: "<number>"
title: "<implementation plan title>"
status: draft
created: "<YYYY-MM-DD>"
updated: "<YYYY-MM-DD>"
owner: "<person or role>"
design_ref: "../designs/<design-file>.md"
adr_refs:
  - "../adr/<adr-file>.md"
review_record: "../reviews/<plan-review-file>.md"
---

# <Implementation plan title>

## Purpose

State which approved design this plan implements and the outcome it must prove.

## Authorization boundary

### Authorized

- <specific implementation surface>

### Not authorized

- <explicitly excluded surface>

## Prerequisites

- <approved document, dependency, credential, environment, or decision>

## Owning surfaces

| Surface | Responsibility | Change |
|---|---|---|
| <surface> | <owner> | <planned change> |

## Interfaces and data flow

Describe the inputs, outputs, data ownership, contracts, state changes, and
integration boundaries.

## Files or modules

- `<path>`: <change and reason>.

## Implementation steps

1. **<step>**: <specific work and completion condition>.
2. **<step>**: <specific work and completion condition>.

Keep the order explicit. Each step must have an owner or an owning surface.

## Migrations and compatibility

Describe schema changes, data migration, versioning, backward compatibility,
feature flags, and rollback handling. State that no migration is required when
applicable.

## Tests and validation

- <positive case>
- <negative or edge case>
- <permission or data-integrity case>
- <integration-boundary case>
- <local command or evidence>

## Performance pass

Define the baseline, hot paths, measurements, expected result, and regression
handling. Mark this section not applicable with a reason when appropriate.

## Observability and failure handling

Define logs, metrics, traces, alerts, retries, idempotency, terminal failures,
dead-letter behavior, recovery, and rollback.

## Rollout and acceptance

Describe rollout order, deployment controls, rollback triggers, and the evidence
required to call the plan implemented.

## Risks, blockers, and follow-up

- **Risk:** <risk, mitigation, and owner>.
- **Blocker:** <blocker, resolution condition, and owner>.
- **Follow-up:** <out-of-scope work, owner, and tracking vehicle>.

## Review record

Link the completed review record before changing this plan to `approved`.
