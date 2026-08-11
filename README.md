# Greenfield Project Governance Template

This repository provides a documentation-first workflow for a new project.
It separates source material, product design, architecture decisions, and
implementation planning before runtime work begins.

## Workflow

```text
context -> design -> review -> approval -> ADRs when needed -> plan -> review
-> approval -> implementation -> validation -> evidence
```

The root `AGENTS.md` is the canonical governance file. Read it before creating
or changing project artifacts.

## Document ownership

| Location | Purpose | Authority |
|---|---|---|
| `docs/context/` | Research, notes, interviews, examples, and source material | Input to planning |
| `docs/designs/` | Product or system behavior and its rationale | What and why |
| `docs/adr/` | Durable cross-cutting architecture decisions | Long-term decisions |
| `docs/plans/` | Ordered implementation work for approved designs | How |
| `docs/reviews/` | Findings and dispositions for reviewed artifacts | Review evidence |
| `docs/templates/` | Reusable document structures | Authoring aid |

## Start a project

1. Replace the title and placeholders in the root guidance if the project needs
   stricter rules.
2. Add source material to `docs/context/`.
3. Copy the design template into `docs/designs/`.
4. Create a review record and obtain two independent reviews.
5. Add ADRs for decisions that need durable independent history.
6. Copy the plan template into `docs/plans/` after design approval.
7. Review and approve the plan before adding runtime surfaces.

The template does not require a project manifest, project generator command, framework,
programming language, deployment provider, or CI system.

When the project numbers documents, use zero-padded sequential identifiers and
allocate the identifier at merge time. Use `NNN-short-kebab-case-title.md`.

## Extending the template

Projects may add more specific `AGENTS.md` files, gate matrices, runbooks,
performance budgets, security policies, or domain-specific document folders.
The more specific rule must not silently weaken a root rule without recording
the exception and its owner.
