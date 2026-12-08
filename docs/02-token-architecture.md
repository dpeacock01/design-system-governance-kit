# 02 Token architecture

Tokens are the contract between design and code. Every color, size and spacing value a component uses comes from a token, and every token lives in one of four tiers. The tiers mirror the variable collections in the Figma library, so a designer and an engineer can point at the same name.

## The four tiers

| Tier | Figma collection | What it holds | Example | Who uses it directly |
|---|---|---|---|---|
| **Primitives** | Primitives | The raw palette and scales. No meaning, just values. | `color.blue.600`, `font-size.16` | Nobody outside the system. Semantics reference these. |
| **Semantics** | Semantics | Meaning and intent. What a value is *for*. | `color.text.primary`, `color.surface.raised` | Designers and engineers, for most work |
| **Mapped** | Mapped | Brand-specific assignments of semantics, one mode per brand | `brand-a` → `color.action.primary` = `color.blue.600` | The theming layer only |
| **Responsive** | Responsive | Values that change by breakpoint, one mode per breakpoint | `type.heading.lg.size` = 32 / 40 / 48 | Components that scale with viewport |

## How a value resolves

```text
Component  →  Semantic token  →  Mapped (brand mode)  →  Primitive  →  value
Button bg     color.action.primary   brand-a                  color.blue.600   #1F5FD1
```

A component never skips a tier. If a button referenced `color.blue.600` directly, switching brands would leave it blue. Referencing the semantic token lets the mapped tier decide.

> **Fill in at setup:** Confirm this chain matches how the project's Figma variable collections actually reference each other, and update the diagram if the tiers are arranged differently. The tier names can change; the rule that components never skip a tier can't.

## Naming conventions

Names follow the pattern **category.property.variant.state**, from general to specific:

- `color.text.primary`
- `color.action.primary.hover`
- `space.inset.md`
- `radius.control`

Rules:

1. **Lowercase, dot-separated** in source. Exported as `--color-text-primary` in CSS and `colorTextPrimary` in JavaScript.
2. **Name by purpose at the semantic tier**, never by appearance. `color.text.danger`, not `color.text.red`.
3. **Primitive scales use their actual values where a value exists.** Font sizes are named `font-size.16`, not `font-size.md`. See the example decision record for the reasoning.
4. **States are the last segment**: `default`, `hover`, `active`, `focus`, `disabled`.

## Motion tokens

Motion follows the same tiers as every other token. Components never use raw durations or curves.

| Tier | Example | Holds |
|---|---|---|
| Primitives | `duration.200`, `easing.cubic-0.2-0-0-1` | Raw durations (ms) and easing curves, named by value |
| Semantics | `motion.duration.short`, `motion.easing.enter`, `motion.easing.exit` | Purpose: how long and how something moves for a given kind of change |
| Mapped | `brand-a` → `motion.easing.enter` = `easing.cubic-0.2-0-0-1` | Each brand's motion character, one mode per brand |

**Default: motion is themable.** Brands set their own durations and easing through the Mapped collection, so motion can carry brand personality: a calm brand can move slower and softer, an energetic one quicker and sharper. See 07 Adding a brand for what stays shared.

**Fixed in every project:**

- **Name by purpose.** `motion.easing.enter`, not `motion.easing.smooth`.
- **Every motion token has a reduced-motion value**, usually instant or a short fade, applied when the user has `prefers-reduced-motion` set. Reduced motion is handled once in the tokens, not by each component.
- **Brands change how things move, not what moves.** Which elements animate, and when, is component behavior and is shared across brands.
- **Each brand's durations stay within a usable range** set by the core team, so personality never makes the interface feel slow or hard to follow.

**Adjustable per project:** the ranges below. They are a starting point. Each brand picks its own value inside every band, so a calm brand sits toward the top of each range and an energetic one toward the bottom, while the steps keep the same order for every brand.

| Semantic token | Starter range | Typical use |
|---|---|---|
| `motion.duration.instant` | 0–100 ms | Hover, press and focus feedback |
| `motion.duration.short` | 100–200 ms | Small elements: toggles, tooltips, checkboxes |
| `motion.duration.medium` | 200–300 ms | Medium elements: dropdowns, expanding cards, tabs |
| `motion.duration.long` | 300–500 ms | Large elements: dialogs, drawers, panels |

| Semantic token | Starter curve | Typical use |
|---|---|---|
| `motion.easing.enter` | Decelerate (ease-out) | Elements arriving on screen |
| `motion.easing.exit` | Accelerate (ease-in) | Elements leaving the screen |
| `motion.easing.standard` | Ease-in-out | Elements moving or resizing on screen |

Brands shape their curves within these types. An enter curve always decelerates, but how sharply is the brand's choice. Larger elements get longer durations because they travel farther, which keeps motion feeling natural at every size.

**Documenting motion tokens.** A number doesn't show what motion feels like, so each semantic motion token is documented with its purpose, an example of where it's used, and a live preview in Storybook under every brand theme. Design tools vary in how they store easing curves; where they can't hold them as variables, the token files in the repo are the record.

## Source of truth and sync

**Default: the repo is the source of truth. Figma is the primary editing surface.**

The token files in `/tokens` are the official record of every value. Designers edit tokens from Figma using a sync tool (such as Tokens Studio), which turns their changes into pull requests. Engineers can edit the same files directly. Either way, every change arrives as a pull request, is reviewed by the token owner, and is versioned before it ships.

Figma (designers) ─┐
                   ├─→  Pull request  →  Review  →  /tokens  →  CSS, JS, Figma variables
Code (engineers) ──┘

**Why:** one reviewed source keeps the core team's gatekeeping role intact (see roles and decision-making) without forcing designers into a developer workflow. Because the source is the repo rather than a design tool, the model holds up as editing surfaces change. A team that designs in code, or adds new tools, joins the same review process.

**When to change it:**

- **Figma as the source:** only for an early, design-only system with no coded components yet. Plan to move to the repo once code exists.
- **Code only:** for engineering-led teams where designers rarely change tokens. The review process stays the same; only the editing surface changes.

**Not allowed in any model:** editing token values in Figma or code without a matching pull request. Changes made outside review are reverted.

A token change follows the contribution model like any other change.

## Adding or changing a token

- **New primitive:** only when no existing value works. Requires a design system lead's approval.
- **New semantic token:** requires a documented use case that no existing semantic token covers.
- **Renaming or removing a token:** a breaking change. Follows versioning and deprecation.
