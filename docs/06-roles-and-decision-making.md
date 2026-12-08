# 06 Roles and decision-making

Clear ownership keeps the system moving. When everyone owns it, nobody does.

## Operating model

**Default: start centralized, move to hybrid as demand grows.**

Early on, a single core team owns the system. Tokens and foundational components need one coherent point of view, and a small team can move faster than a contribution process.

**Move to hybrid when** the core team becomes a bottleneck: requests consistently outpace capacity, more than one brand or several product teams depend on the system, and the foundations are stable enough that others can build on them safely. In a hybrid model, the core team keeps ownership of tokens and foundations, and product teams contribute components through the contribution model.

**Why not federated:** the core team is the gatekeeper that keeps the system aligned with brand vision, values and priorities. Without a group accountable for that, alignment depends on every contributor holding the same standard, and it erodes quietly. Federated models do work in some mature organizations with strong design leadership across teams, but it isn't the default here.

| Model | Who changes the system | When it fits |
|---|---|---|
| Centralized | A dedicated core team only | Early-stage systems, one or few brands, foundations still forming |
| Hybrid | Core team owns foundations; product teams contribute with review | Multiple brands or teams, stable foundations, demand exceeding core capacity |
| Federated | Product teams directly, with light stewardship | Mature organizations with distributed design leadership. Not a default. |

## Roles

| Role | Responsibilities |
|---|---|
| **Design system lead** | Sets direction and priorities. Final call on scope and principles. Owns the roadmap. |
| **Design owner** | Owns the Figma library and token structure. Reviews design for every contribution. |
| **Engineering owner** | Owns the component code, release process and tooling. Reviews code for every contribution. |
| **Accessibility reviewer** | Signs off on new components, complex interactions and brand palettes. Trains the core team on the manual checklist. Co-approves accessibility exceptions. |
| **Compliance partner** | Legal or compliance lead. Co-approves accessibility exceptions. Not part of the core team. |
| **Brand stewards** | One per brand. Own that brand's mapped tokens and approve changes to them. |
| **Contributors** | Anyone proposing or building changes through the contribution model. |

One person can hold several roles on a small team. What matters is that each responsibility has a named owner.

## Who decides what

| Decision | Decides | Consulted | Informed |
|---|---|---|---|
| New component accepted | Design system lead | Design owner, engineering owner | Contributors |
| Token added or changed | Design owner | Engineering owner, brand stewards | All consumers via changelog |
| Breaking change | Design system lead | All owners | All consumers, with advance notice |
| Brand palette change | Brand steward | Accessibility reviewer, design owner | Consumers of that brand |
| Accessibility exception | Accessibility reviewer and compliance partner, jointly | Design system lead | Recorded in decision log with a fix date |

## Settling disagreements

1. Check the principles. They are ordered so they can settle conflicts.
2. If the principles don't settle it, the owner of that area decides.
3. If owners disagree, the design system lead decides.
4. Significant decisions are written up in the decision log, so the reasoning outlives the meeting.
