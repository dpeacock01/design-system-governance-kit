# 03 Contribution model

Anyone can propose a change. The process below keeps quality high without making the system team a bottleneck.

## Contribution types

| Type | Examples | Path |
|---|---|---|
| **Fix** | Bug, typo, contrast failure, broken story | Open a PR directly. One core reviewer. |
| **Enhancement** | New variant, new prop, new token | Open a proposal issue first, then a PR. |
| **New component** | Something the system doesn't have | Full proposal process below. |

## The path for a new component

1. Propose  →  2. Review  →  3. Design  →  4. Build  →  5. Document  →  6. Release

1. **Propose.** Open a component proposal issue. Describe the problem, where it's needed, and why existing components don't cover it.
2. **Review.** The system team reviews proposals at a regular triage. Outcomes: *accepted*, *accepted with changes*, *extend an existing component instead*, or *declined, keep it local to your product*. Every outcome includes a reason.
3. **Design.** The component is designed in the Figma library using existing tokens. Design review covers states, responsive behavior, brand theming and accessibility.
4. **Build.** The component is built in `/src/components`, uses tokens only, and passes the pull request checklist.
5. **Document.** Stories for every variant and state, usage guidance (when to use, when not to), and accessibility notes.
6. **Release.** Merged, versioned and announced in the changelog.

## The "used in two places" rule

**Default: a component joins the system when more than one brand or product needs it.** Until then, it stays local to the product that needs it.

**Why:** theming a new component across brands is inexpensive when it's built with semantic tokens. The real cost is ownership. Every component in the system has to be documented, tested, versioned and maintained for every team that depends on it. Reuse is what justifies that cost, and it keeps the system aligned with the principle of fewer, better components.

**Exception: foundational components.** The core team can accept a component needed by only one brand or product when it is clearly foundational: a basic building block that other teams will almost certainly need, such as a new form control. Accepting it early avoids several teams building their own versions. The reason for the exception is recorded in the proposal.

When a second brand or product asks for something that already exists locally, the local version becomes the starting point for the proposal.

## Response times

**Default commitments:**

| Request | Response |
|---|---|
| Proposal triaged (accepted, changes requested, or declined with a reason) | Within 10 business days |
| Fix pull request reviewed | Within 3 business days |

**Fixed in every project:** the core team publishes response times and is held to them. The core team is a gatekeeper, and response times are its side of the agreement. They make sure gatekeeping doesn't become a bottleneck.

**Adjustable per project:** the numbers. Set them to fit the core team's size and the system's release cadence, and publish them here before the first contribution is accepted.
