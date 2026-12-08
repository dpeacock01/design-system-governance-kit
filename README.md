# Design System Governance Kit

A reusable starting point for governing a token-based, multi-brand design system. Every new project begins with the same core documents, and only the specifics change.

> **About this kit.** Created by Dave Peacock to capture a consistent approach to running design systems: how decisions get made, how changes get in, and how quality and brand alignment hold up as teams and brands scale. For the kit applied to a working system, see the example Storybook (link to come).

## The approach in brief

- **The system serves the brand.** Brand vision, values and priorities come first; brands change how components look, never how they work.
- **A core team is the gatekeeper.** Systems start centralized and move to a hybrid model as demand grows. The core team owns the foundations and reviews every contribution.
- **The gatekeeper is accountable too.** Published response times, predictable releases and advance notice of breaking changes are the core team's side of the agreement.
- **One reviewed source of truth.** Tokens live in the repo. Designers and engineers can edit from different tools, but every change goes through the same review.
- **Accessibility is a foundation, not a feature.** WCAG 2.2 AA is non-negotiable, and exceptions require compliance approval and a fix date.

## How the kit works

Each document separates four kinds of content (Default, Fixed in every project, Adjustable per project, Fill in at setup), so it's clear what carries over between projects and what doesn't. To start a new project, see [How to use this kit](docs/how-to-use-this-kit.md).

## The documents

Start with the [overview](docs/overview.md) for a one-page summary. Before setup, the [business case](docs/00-business-case.md) helps win funding and staffing.

1. [Principles and scope](docs/01-principles-and-scope.md): foundations, principles in priority order, and the system's boundaries
2. [Token architecture](docs/02-token-architecture.md): the four token tiers, naming conventions and the source of truth
3. [Contribution model](docs/03-contribution-model.md): how a new component or change moves from idea to release
4. [Versioning and deprecation](docs/04-versioning-and-deprecation.md): component status, release rules and how breaking changes are handled
5. [Accessibility standards](docs/05-accessibility-standards.md): the bar every component has to clear, sign-off and exceptions
6. [Roles and decision-making](docs/06-roles-and-decision-making.md): the operating model, who owns what, and how disagreements are settled
7. [Adding a brand](docs/07-adding-a-brand.md): what a brand theme can change, and how a new brand is onboarded
8. [AI-assisted workflows](docs/08-ai-assisted-workflows.md): approved tools, verification levels, and how AI workflows become team standards

The [decision log](docs/decisions/README.md) records the reasoning behind significant choices, with a template and a worked example.

## Process built into the repo

Governance is enforced in the workflow, not only described:

- **[Issue templates](.github/ISSUE_TEMPLATE)** for component proposals and bug reports
- **A [pull request checklist](.github/PULL_REQUEST_TEMPLATE.md)** covering tokens, accessibility, documentation, component status and AI disclosure
- **[CODEOWNERS](.github/CODEOWNERS)** so the right owners are requested as reviewers automatically
- **A [changelog](CHANGELOG.md)** written for the teams consuming the system

## Assumed toolset

The documents assume Figma for design, a Git repository for tokens and components, and Storybook for documentation. The governance itself doesn't depend on these tools; swap them out and update the references at setup.
