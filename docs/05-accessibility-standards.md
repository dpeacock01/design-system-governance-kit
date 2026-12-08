# 05 Accessibility standards

Accessibility is a release requirement, not a review comment. A component that doesn't meet this bar doesn't ship.

## The standard

{System} components meet **WCAG 2.2 Level AA**.

## What every component must do

**Color and contrast**

- Text contrast of at least 4.5:1, or 3:1 for large text (24px+, or 18.66px+ bold)
- Non-text contrast of at least 3:1 for borders, icons and focus indicators that convey meaning
- Color is never the only way information is conveyed

**Decorative use of brand color.** Contrast requirements apply to text, controls and graphics that carry meaning. Purely decorative elements, such as background shapes, illustration and brand accents that convey no information, are exempt, as WCAG allows. The test: if removing the element would lose information or function, it isn't decorative and must meet the requirements.

**Keyboard**

- Every interactive element is reachable and usable by keyboard
- Focus order follows visual order
- A visible focus indicator on every focusable element, using the `color.focus` token

**Screen readers**

- Native HTML elements first; ARIA only where native elements fall short
- Every input has a programmatic label
- State changes (expanded, selected, invalid) are announced

**Motion and sizing**

- Animations respect `prefers-reduced-motion`
- Touch targets are at least 24×24px, with 44×44px preferred
- Content reflows without loss at 400% zoom

## Multi-brand contrast

Brand theming is where accessibility most often breaks: a palette that passes for one brand can fail for another. Every brand's mapped tokens are checked for contrast before the brand ships. See adding a brand.

## How it's verified

| Check | When | How |
|---|---|---|
| Automated scan | Every story, every PR | Storybook accessibility addon (axe) |
| Keyboard pass | Every new component | Manual, recorded in the PR |
| Screen reader pass | Every new component | Manual, VoiceOver and NVDA |
| Brand contrast audit | Every new brand, every palette change | Token contrast check |

## Sign-off

Automated tools catch only a portion of accessibility issues. Every component also gets a manual review before it becomes Ready, using a tiered model.

| Change | Reviewed by |
|---|---|
| Routine changes: fixes, new variants, documentation | Any core team member, using the manual checklist |
| New components | Accessibility reviewer |
| Complex interactions: menus, dialogs, comboboxes, drag and drop | Accessibility reviewer |
| New brand palettes or palette changes | Accessibility reviewer |

**Why:** specialist attention goes where the risk is highest, and routine work doesn't wait on one person. This only works if core team members are trained to use the checklist, so training is part of joining the core team.

**Fixed in every project:** the WCAG 2.2 AA standard and manual review before Ready. **Adjustable:** on a small team, one person may be both the accessibility reviewer and a core team member.

## Exceptions

Accessibility is a foundation, so exceptions are rare, temporary and approved above the core team.

**Never excepted.** These failures block people completely and are not eligible for an exception:

- Keyboard traps, or interactive elements that can't be reached or used by keyboard
- Form inputs without programmatic labels
- Text that fails contrast requirements

**For anything else, an exception requires all of the following:**

1. **Approval from two people:** the accessibility reviewer and someone with compliance responsibility, such as legal or a compliance lead. The people accountable for the risk make the decision.
2. **Experimental status.** A component with an open exception can't be Ready, so it can't become a default across products and brands.
3. **A fix date and a record.** The exception is logged in the decision log with the issue, who approved it, the workaround, and the date it will be fixed. An exception without a fix date isn't an exception; it's a decision not to comply.

Accessibility has legal consequences, and in a design system one non-compliant component repeats across every product that uses it. That's why the approval sits with compliance and not with the design team alone.
