# Designs

Design documents define what the project will do and why.

Use a design for a product capability, system boundary, domain model, user
workflow, or behavior that needs review before implementation.

## Lifecycle

Use `draft`, `proposed`, `approved`, `implemented`, `superseded`, or `merged`.
Use `placeholder` only for an intentionally incomplete document.

Use `NNN-short-kebab-case-title.md` when the project numbers designs. Allocate
the number at merge time and do not renumber an existing design.

A design becomes `proposed` only after the author completes self-review and
the document contains enough information for independent review.

A design becomes `approved` only after two independent reviews, recorded
dispositions, local validation, and decision-owner approval.

## Required content

The design should define the problem, goals, non-goals, users, boundaries,
behavior, data ownership, interfaces, risks, alternatives, dependencies,
acceptance outcomes, and implementation constraints that affect the plan.

Address the default quality controls in `AGENTS.md`. Mark a control not
applicable with a reason.

## Spec-Sync Register

Every design that changes another document's decision must include a Spec-Sync
Register. Amend each target document in the same change when possible.

Use a named owner and vehicle for every remaining follow-up. A register item
is discharged only after the target document contains the amendment and a
back-pointer identifies the source item and discharge vehicle.
