## Spec-Sync Register

Record every decision in this artifact that changes another authoritative
document.

| Item | Source decision | Target artifact | Required amendment | Vehicle and owner | Status |
|---|---|---|---|---|---|
| 1 | <section and decision> | <path and section> | <exact target change> | <issue or PR; owner> | open |

Use these statuses:

- `open`: the target amendment remains due.
- `partial`: part of the amendment is complete.
- `discharged`: the target contains the amendment and a back-pointer.
- `withdrawn`: the source decision no longer requires the amendment.

When the target is amended, add a back-pointer in the target document:

`(amended per <source artifact> register item <number> (<vehicle>))`

Then update the register with the discharge vehicle and date. A second register
does not discharge an obligation.
