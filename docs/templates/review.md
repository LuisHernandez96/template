---
target: "<relative path to artifact>"
target_type: design | plan | adr | implementation | pull-request | issue
review_status: draft
review_date: "<YYYY-MM-DD>"
decision_owner: "<person or role>"
reviewers:
  - "<independent reviewer one>"
  - "<independent reviewer two>"
validation:
  - "<command or inspection>"
---

# Review: <artifact title>

## Scope

State the sections, interfaces, risks, and controls reviewed.

## Findings

Record one complete finding per entry.

### Finding <number>

- **Severity:** blocker | high | medium | low | note
- **Reviewer:** <reviewer>
- **Target:** <section, line, interface, or behavior>
- **Finding:** <full finding text>
- **Disposition:** applied | rejected | deferred | duplicate | waived
- **Owner:** <person or role>
- **Reason:** <reason for the disposition>
- **Follow-up vehicle:** <issue, plan, ADR, or none>

## Validation evidence

- `<command or inspection>`: <result and evidence location>.

## Waivers and blockers

Record every review waiver, unavailable reviewer, unresolved blocker, owner,
reason, and date. Do not call the artifact final while a required blocker or
review remains unresolved.

## Decision

State whether the artifact is ready for proposal, approval, implementation, or
completion.
