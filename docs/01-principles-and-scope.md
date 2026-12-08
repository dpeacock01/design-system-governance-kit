# 01 Principles and scope

## Purpose

> **Fill in at setup:** In one or two sentences, name the problem this system solves for this organization: inconsistency across brands, slow delivery, accessibility risk, or something else. Be specific; the purpose is what the principles and scope are measured against.
>
> Example: *{System} gives product teams a shared, tested foundation (tokens, components and patterns) so they can build consistent, accessible experiences across brands faster than they could alone.*

## Foundations

Foundations are not weighed against anything. Every decision in the system is made within them.

- **Accessibility.** Every component meets WCAG 2.2 Level AA. No brand, deadline or design preference overrides it.
- **Legal and regulatory requirements.** Privacy, consent, disclosure and any industry-specific obligations that apply to the products using the system.

## Principles

Principles settle arguments. They are listed in priority order: when two conflict, the higher one wins.

1. **The system serves the brand.** An effective system reflects the vision, values and priorities of the brand it supports. Design decisions are judged first by whether they express the brand well.
2. **Brand-flexible, structure-consistent.** Each brand expresses itself through the system, but structure and behavior stay shared. Brands change how components look, not how they work.
3. **Accessible by default.** Accessibility is built into components from the start, not added later or left to each team.
4. **Tokens before values.** No hard-coded colors, sizes or spacing.
5. **Fewer, better components.** Extend what exists before adding a near-duplicate.
6. **Reviewed and documented, or it doesn't ship.** New or updated components are reviewed and approved by the core team, and ship with usage guidance.

Accessibility appears both as a foundation and as a principle on purpose. The foundation sets the minimum standard. The principle sets how the team works: accessibility is designed in, not checked at the end.

## In scope

- Design tokens for color, typography, spacing, radius, elevation and motion
- Foundational and composite UI components (buttons, inputs, cards, navigation)
- Usage guidance, accessibility notes and code examples for each component
- Brand theming through token sets

## Out of scope

**Default:**

- Page templates and product-specific layouts. These belong to product teams.
- Marketing and campaign creative
- One-off components needed by a single product (see the two-place rule in the contribution model)

> **Fill in at setup:** Add anything this project specifically excludes, especially areas that commonly cause friction, such as data visualization, email templates or native mobile. Saying clearly what the system won't do prevents scope creep and sets expectations for product teams.

## Who it serves

| Audience | What they need from the system |
|---|---|
| Product designers | A design library (Figma or equivalent) with variables and components that match code |
| Engineers | Coded components, tokens, and clear APIs |
| Brand and creative teams | Confidence that brand expression is applied correctly |
| Product owners | Faster delivery and predictable quality |
