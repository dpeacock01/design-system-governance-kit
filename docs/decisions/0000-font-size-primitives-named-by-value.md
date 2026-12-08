# 0000: Font size primitives are named by their value

> **This is an example record.** It shows the level of detail a good decision record needs. Keep it for reference or delete it once the project has real records. This decision is also the kit's default naming convention, described in token architecture.

- **Status:** Accepted
- **Date:** YYYY-MM-DD
- **Decided by:** Design owner

**Context.** Primitive font sizes were originally named with t-shirt sizes (`sm`, `md`, `lg`). When choosing a size in Figma, designers saw the label but not the number, and the labels gave no sense of the actual step between sizes. T-shirt names also break down when a value needs to be inserted between two existing sizes.

**Options considered.**

1. **T-shirt sizes** (`font-size.sm`, `font-size.md`). Common and compact, but hides the value and resists insertion.
2. **Numeric index** (`font-size.100`, `font-size.200`). Leaves room for insertion, but still hides the value.
3. **The value itself** (`font-size.14`, `font-size.16`). Self-describing, and insertion is never a problem.

**Decision.** Primitive font sizes are named by their pixel value: `font-size.16`. Meaning is added one tier up, in semantic tokens such as `type.body.size`.

**Consequences.**

- Designers and engineers see the actual size wherever they pick a primitive.
- Changing a value means creating a new primitive and repointing semantics, not editing in place. That is intended: semantics carry the meaning, primitives stay honest.
- Primitives remain off-limits to components, so value-based names never leak into component code.
