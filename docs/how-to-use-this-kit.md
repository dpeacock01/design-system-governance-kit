# How to use this kit

Start each new design system project from a copy of this kit, then work through the setup in three stages. Foundational governance structure is already established; setup is about filling in the project’s specifics and tuning the adjustable settings.

## Getting a copy

On GitHub, use **Use this template** to create a new repository from the kit. Each project gets a clean copy, and changes to one project's governance don't affect the kit.

## Day one

Before the first component is reviewed:

- Replace every `{System}` with the design system's name
- Write the **purpose** in principles and scope: one or two sentences naming the problem the system solves
- Fill in the **out-of-scope** list
- Name the people in each role in roles and decision-making. One person can hold several roles on a small team.
- Replace the placeholder handles in CODEOWNERS with real GitHub usernames or teams
- Confirm the operating model. The default is centralized; start hybrid only if several brands or teams already depend on the system.
- Remove or update the "About this kit" note in the README

## First month

Once the team and its working rhythm are clear:

- Set the **response times** in the contribution model to fit the core team's size
- Set the **release cadence** and **deprecation window** in versioning and deprecation
- Confirm the token tiers and the resolution diagram in token architecture match how the Figma variable collections actually reference each other
- Set up token sync between Figma and the repo, so design edits arrive as pull requests
- Train core team members on the manual accessibility checklist
- Name a **compliance partner** for accessibility exceptions
- Write the first real decision record, using the template

## Can wait

Useful once the system is in active use:

- Onboard additional brands by following the steps in 07 Adding a brand
- Review whether the system has outgrown the centralized model
- Revisit adjustable settings after the first few releases, based on what consuming teams report

## What not to change

The **Fixed in every project** rules in each document are what make the governance work. If a project needs to change one, treat it as a significant decision: record it in the decision log with the reasoning, so the exception is visible and deliberate.

## Keeping the kit current

When a project teaches you something that would help every project, update the kit itself, not just that project's copy.
