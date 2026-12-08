# 07 Adding a brand

{System} supports multiple brands from one codebase. A new brand is a new set of token values, not a fork of the system.

## What a brand can and can't change

| A brand **can** change | A brand **can't** change |
|---|---|
| Color palette, through mapped tokens | Component structure and behavior |
| Typefaces and type scale values | Token names |
| Corner radius and elevation style | Accessibility requirements |
| Motion durations and easing, within the shared range | What animates and when, and reduced-motion behavior |
| Logo and imagery | Spacing system structure |

This boundary is what keeps a multi-brand system maintainable instead of becoming several design systems. Everything in the "can change" column is set through the brand's theme (its mode in the Mapped collection). Everything in the "can't change" column is shared by every theme.

## Spacing and density

**Default: spacing is shared across brands.** Every brand uses the same spacing scale and layout rhythm. Brands are recognized through color, typography, shape and imagery, not through spacing.

**Density, if the system needs it, is separate from brand.** Compact and comfortable densities are tied to product context (a data-heavy dashboard vs. a browsing experience) or user preference, not to brand. Any brand can use any density.

- **Brand** answers "who is this?" and lives in the theme.
- **Density** answers "what is the user doing?" and is set independently.

**Why:** density changes how much fits on screen, which is a functional decision, not brand expression (see principle 2 in principles and scope). Keeping it out of themes also means each component is tested once per density, not once per brand.

## Onboarding steps

1. **Brief.** The brand steward provides brand guidelines: palette, typefaces, any existing digital standards.
2. **Map.** Add a new mode to the Mapped collection and assign primitives to every semantic token. New primitives are added only if the brand's palette needs them.
3. **Audit.** Run a contrast audit on every text and interactive pairing. Failing pairs are adjusted before going further, not documented as exceptions.
4. **Review.** Check every component in Storybook under the new brand using the theme switcher. The brand steward and design owner sign off.
5. **Release.** Shipped as a minor release. Adding a brand never breaks the others.

## Definition of done for a brand

- Every semantic token has a mapped value
- All text and interactive pairings pass WCAG AA contrast
- Motion durations fall within the shared range, and reduced-motion values are set
- Every component reviewed in Storybook under the brand theme
- Brand steward named in CODEOWNERS for the brand's token file
- Changelog entry published
