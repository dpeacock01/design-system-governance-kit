# Decision log

Significant decisions are recorded here so the reasoning outlives the meeting where they were made. Each record is short: the context, the decision, and what follows from it.

Write a record when a decision:

- Affects how the system is structured (token tiers, naming, tooling)
- Would surprise someone joining the team later
- Chose between options that were both reasonable

Always write a record for:

- An accessibility exception, including the fix date
- A change to any rule marked **Fixed in every project**
- A foundational component accepted under the exception to the two-place rule

Copy the template and number records sequentially, starting at 0001. Records are never deleted; a reversed decision gets a new record that supersedes the old one.

## Template

```markdown
# NNNN: Title in plain language

- Status: Proposed | Accepted | Superseded by NNNN
- Date: YYYY-MM-DD
- Decided by: Role(s)

## Context
What problem or question prompted this decision? What constraints applied?

## Options considered
1. Option A. One or two sentences, with its main trade-off.
2. Option B. One or two sentences, with its main trade-off.

## Decision
What was chosen, stated plainly.

## Consequences
What becomes easier, what becomes harder, and what anyone working in the system now needs to do differently.
```


## Records

- [0000: Font size primitives are named by their value](0000-font-size-primitives-named-by-value.md) (example)
