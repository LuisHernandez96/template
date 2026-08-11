# Project Agent Defaults

## Scope

These instructions apply to all work in this repository. A more specific
instruction file may add stricter rules. This file is the canonical instruction
surface for the project.

## Language Standard

Write repository text in ASD-STE100 Simplified Technical English, Issue 9,
unless the project records a stricter or more suitable standard in a more
specific instruction file.

This rule applies to documentation, issues, pull requests, commit messages,
code comments, error messages, and agent replies.

Use short sentences. Write one topic in each sentence. Use active voice and
present tense. Use established technical terms. Avoid metaphors, slang, and
unnecessary jargon. Quote source material without changing its meaning.

## Planning Lifecycle

The repository starts in the `planning` lifecycle.

Use this sequence for new product or system work:

1. Record source material under `docs/context/`.
2. Draft the design under `docs/designs/`.
3. Review the design with two independent reviewers.
4. Record every finding and disposition.
5. Approve the design.
6. Record durable cross-cutting choices as ADRs when needed.
7. Draft an implementation plan under `docs/plans/`.
8. Review and approve the implementation plan.
9. Implement only the approved plan scope.
10. Validate the implementation and record the evidence.

Do not add runtime source, tests, package manifests, database schemas,
deployment configuration, or CI before an approved design and implementation
plan authorize that work.

An approved plan authorizes only the scope that it names. A later scope change
requires a plan amendment or a new reviewed plan.

## Documentation Responsibilities

Keep context documents as source material. Do not treat them as the current
product specification.

Keep design documents focused on what the system does and why it does it.
Include goals, non-goals, users, boundaries, behavior, data ownership,
interfaces, risks, alternatives, and acceptance outcomes as applicable.

Keep plan documents focused on how the approved design becomes implementation.
Include owning surfaces, interfaces, data flow, ordered work, validation,
rollout, rollback, observability, and acceptance checks as applicable.

Use ADRs for durable decisions that affect multiple designs or future work.
Use an issue or a design for a feature decision that does not need independent
architectural history.

Link related context, designs, ADRs, plans, issues, pull requests, tests, and
evidence. Keep the authoritative decision in one document.

## Status Rules

Use these default design and plan statuses:

- `draft`: the author is still forming the artifact.
- `proposed`: the artifact is ready for independent review.
- `approved`: the required reviewers and decision owner approve the artifact.
- `implemented`: the authorized work is complete and validated.
- `superseded`: a later artifact replaces the decision or plan.
- `merged`: the artifact is recorded in the project history.

Use these ADR statuses:

- `proposed`: the decision is under review.
- `accepted`: the decision is in force.
- `superseded`: a later ADR replaces the decision.
- `deprecated`: the decision is no longer in force and has no replacement.

Use `placeholder` only for an intentionally incomplete document. A placeholder
has no review obligation until the project promotes it to `draft` or `proposed`.

Use zero-padded sequential identifiers when the project numbers documents.
Allocate an identifier when the document merges. Do not renumber an existing
document. Use `NNN-short-kebab-case-title.md` for numbered artifacts.

## Spec-Sync Rules

Do not change another document's decision silently.

When a design, ADR, or plan changes a decision owned by another document,
record the change in the source document's Spec-Sync Register. Amend the target
document in the same change, or record a named follow-up vehicle and owner.

Mark a register item `discharged` only after the target document contains the
required amendment. A register entry is not discharged by copying the
obligation into another register.

Use a back-pointer in the target document. The back-pointer names the source
artifact, register item, and vehicle that discharged the change.

## Review Before Approval or Completion

Self-review every design, ADR, plan, review record, issue, pull request, and
implementation change before approval or completion.

Run the relevant local validation before approval or completion. At minimum,
check Markdown links, required sections, contradictory scope statements, and
repository whitespace when those checks are available.

Use two independent reviews for every design, ADR, plan, pull request, and
implementation change. Reviewers must examine scope, correctness, consistency,
security, privacy, performance, observability, failure handling, and the
Language Standard when applicable.

Record each finding with its severity, full text, disposition, owner, target,
and reason. Record every accepted, rejected, deferred, and duplicate finding.

If two independent reviews are not available, do not call the artifact final.
Record the blocker and the remaining review need. The decision owner may issue
an explicit waiver. Record the waiver, reason, owner, and date.

## Default Quality Controls

Every design and plan must address the following controls. Mark a control
`not applicable` with a reason when the project does not need it.

- Security boundaries and authorization.
- Privacy, data classification, and retention.
- Performance targets and measurement points.
- Structured logging and useful monitoring.
- Negative cases, edge cases, permissions, and data integrity.
- Retries, idempotency, failure states, recovery, and rollback.
- External integration and contract boundaries.
- Accessibility and user impact when the project has a user interface.

Do not log secrets, tokens, credentials, prompts, sensitive payloads, or
unnecessary personal data.

Do not hide errors or discard exceptions without a recorded reason and recovery
path.

## Implementation Standards

Implement through the real owning surfaces. Create an isolated prototype only
when the approved plan explicitly authorizes one.

Connect every surface that the approved feature needs. These surfaces may
include UI, API, service logic, persistence, jobs, configuration, tests,
documentation, logging, and monitoring.

Prefer existing project patterns and shared capabilities. Record the reason
before adding a duplicate capability.

Keep work efficient for the situation. Avoid unnecessary network or database
work, unbounded scans, hidden global state, and premature abstractions.

## Issues and Change Records

An issue must include the problem, scope, required specification and document
sync, acceptance criteria, and validation needs.

Link every affected document, issue, pull request, test, and evidence record.

If implementation reality requires a specification change, record the change
before relying on the new behavior.

## Final Report

Every final implementation report separates:

- implemented changes;
- validation evidence;
- skipped checks and their reasons; and
- follow-up work, owners, and blockers.

## Local Validation

Run the checks that apply to the project. The default documentation checks are:

```powershell
git diff --check
git status --short --branch
```

Review changed text for contradictory scope statements. Confirm that every new
decision appears in an authoritative design, ADR, or approved plan.
