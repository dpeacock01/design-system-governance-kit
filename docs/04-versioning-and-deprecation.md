# 04 Versioning and deprecation

Consumers need to upgrade with confidence. The version number tells them how much risk an upgrade carries.

## Semantic versioning

Releases follow [Semantic Versioning](https://semver.org): **MAJOR.MINOR.PATCH**.

| Change | Version bump | Examples |
|---|---|---|
| **Patch** | 1.4.2 → 1.4.3 | Bug fix, contrast fix, documentation update |
| **Minor** | 1.4.3 → 1.5.0 | New component, new variant, new token, new optional prop |
| **Major** | 1.5.0 → 2.0.0 | Removed or renamed component, prop or token; changed default behavior; visual change large enough to affect layouts |

When in doubt about whether something is breaking, treat it as breaking.

## Component status

Every component carries a status label, shown in Storybook and in its documentation, so consumers know at a glance what is safe to depend on.

| Status | Meaning | Breaking changes |
|---|---|---|
| **Experimental** | In progress or being validated. Usable for early work, but may change. | Allowed in any release, noted in the changelog |
| **Ready** | Reviewed, approved and recommended for use. Long-term support expected. | Major releases only, with a migration path |
| **Deprecated** | Scheduled for removal. Avoid in new work. | Removed in a future major release |

A component moves from Experimental to Ready only after it passes the full contribution and accessibility review.

## Deprecation process

Nothing is removed without warning.

1. **Mark it.** The component, prop or token is set to Deprecated. It shows a warning in code during development and a Deprecated label in Storybook.
2. **Name the replacement.** Every deprecation says what to use instead and links to a migration note.
3. **Publish an end-of-support date.** Consumers can plan around a date, not just a version number.
4. **Announce it** in the changelog under a **Deprecated** heading.
5. **Remove it** in a major release on or after the end-of-support date, listed under **Removed** with migration steps.

## What's fixed and what's adjustable

**Fixed in every project:**

- Breaking changes to Ready components ship only in major releases.
- Nothing is removed without first being deprecated, with a named replacement, a warning in code and a published end-of-support date.
- Every component carries a status label.

**Adjustable per project:**

| Setting | Default | Adjust for |
|---|---|---|
| Deprecation window | 90 days or one minor release, whichever is longer | Longer for systems with many consuming teams or slow release cycles |
| Release cadence | Patches as needed; minors on a regular rhythm; majors rare and announced in advance | Team size and how much change consuming teams can absorb |

Two cadence styles are common. Some systems ship large, infrequent major releases with detailed migration guides. Others release smaller changes continuously. Choose the one consuming teams can absorb, publish it, and keep to it.

## The changelog

The changelog is written for the people consuming the system, not the people building it. Each entry says what changed and what, if anything, the consumer needs to do.
