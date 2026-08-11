# Plans

Implementation plans define how an approved design becomes runtime work.

A plan must reference its parent design and every ADR that constrains its
implementation. Do not begin runtime work before the required approvals exist.

## Lifecycle

Use `draft`, `proposed`, `approved`, `implemented`, `superseded`, or `merged`.

Use `NNN-short-kebab-case-title.md` when the project numbers plans. Allocate the
number at merge time and do not renumber an existing plan.

A plan becomes `approved` only after self-review, two independent reviews,
recorded dispositions, local validation, and decision-owner approval.

## Required content

Define the authorization boundary, prerequisites, owning surfaces, interfaces,
data flow, ordered implementation steps, files or modules, migrations,
configuration, tests, observability, rollout, rollback, risks, performance
measurement, and acceptance checks.

The plan must state what it does not authorize. Keep implementation scope
narrow enough that approval has a clear meaning.
