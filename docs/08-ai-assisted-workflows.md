# 08 AI-assisted workflows

AI speeds up the work. People stay accountable for it.

AI tools are now part of everyday design work: concepting, drafting copy, generating imagery, building components and writing documentation. This document sets how they're used in {System} and in the creative work built on it. It covers which tools are approved, what AI can and can't take on, how its output is checked, and how a workflow that works once becomes one the whole team uses.

## Principles

**Fixed in every project:**

1. **A person is accountable for every output.** AI can draft, but it never approves. Whoever submits AI-assisted work owns it as if they made it by hand.
2. **AI works inside the system.** Tokens, components, brand guidelines and voice guidance are its inputs. Output that ignores them is rework, not a head start.
3. **Verification matches the risk.** An internal sketch gets a quick look. Anything a client, customer or printer will see gets a full check.
4. **AI use is visible.** Contributors say when work is AI-assisted, so reviewers know where to look harder.
5. **Confidential material stays in approved tools.** Client assets, unreleased work and personal data go only into tools approved for that data.
6. **The bar doesn't move.** Accessibility, brand and rights standards apply to AI-assisted work exactly as they apply to everything else.

## Approved tools

**Fill in at setup.** List the tools the team may use and what each is cleared for. The examples show the shape.

| Tool type | Example | Approved for | Data allowed |
|---|---|---|---|
| AI design tool | Claude Design, Figma AI features | Concepts, layout exploration, prototypes, on-system variations | Project assets cleared for the tool |
| General assistant | Claude | Briefs, copy drafts, documentation, research summaries | Confidential data only under an enterprise agreement |
| Image and video generation | Fill in | Mood boards, comps, exploration | No client logos, products or people without rights clearance |
| Code assistant | Claude Code | Components, stories, tests, token tooling | The system repo |

**Default: a tool is approved when** its terms allow commercial use, client data isn't used to train its models, and the AI workflow lead has tested it on real project work.

**Adjustable per project:** the list itself. Review it quarterly, since AI tools change faster than anything else in this kit.

## Where AI fits

**Default:** AI widens the options and takes on the repetitive work. People choose, judge and sign off.

| Task | AI's role | The person's role |
|---|---|---|
| Concepts, mood boards, layout options | Generates a wide range of options quickly | Chooses the direction and can explain why |
| Briefs, headlines, copy | Drafts and writes variations | Edits to the brand voice and checks every claim |
| Imagery and comps | Generates material for exploration | Clears rights before anything is final |
| Components, stories, tests | Drafts code and stories | Takes them through the contribution model |
| Documentation and changelogs | Drafts from notes and changes | Checks it against what actually changed |
| Production versions (sizes, formats, languages) | Automates repetitive versioning | Spot-checks every set against its specs |

**Fixed in every project: AI never decides on its own.** It doesn't approve contributions or releases, sign off accessibility or approve exceptions, make final creative or brand decisions, or write legal, pricing or regulated claims without specialist review. It never makes decisions about people, such as critique of a designer's work or performance feedback.

## Verification levels

The level is set by who will see the work and what could go wrong, not by which tool made it.

| Level | Applies to | Who checks | What's checked |
|---|---|---|---|
| **1. Quick look** | Internal exploration, drafts for discussion, working notes | The person who made it | On brief and useful |
| **2. Full review** | Anything going to a client, a customer, the system or a printer | A second reviewer, through the normal review path | The six checks below |
| **3. Specialist sign-off** | Product or legal claims, real people's likenesses, regulated content, generated imagery used in final work | A named specialist: legal, brand steward or accessibility reviewer | The six checks, plus the specialist's area |

**Default: when unsure, go up a level.**

**Adjustable per project:** what falls into Level 3. Regulated industries, such as healthcare, finance and government work, will put more here.

## What a full review checks

AI output fails in predictable ways: wrong facts stated confidently, invented tokens and near-miss brand colors, distorted hands, text and logos in images, and generic copy. Reviewers check for these first.

- **Brand:** tokens, components, type, color and voice are used correctly, and nothing is invented that the system already has
- **Accuracy:** facts, product details, names, dates and numbers trace back to a source
- **Accessibility:** the work meets the accessibility standards, and generated alt text is reviewed rather than accepted
- **Rights:** imagery, type and references are cleared for commercial use, with no likenesses or trademarks used without permission and no recognizable copies of someone else's work
- **Confidentiality:** no client or personal data is exposed in the output or the prompts
- **Production:** size, resolution, color space and format fit the destination, for example CMYK or spot colors, bleed and 300 dpi for print

## The system as AI context

AI tools do on-brand work when they're given the system and generic work when they aren't. Treat the system's documentation as context that tools read, not only as reference for people.

- **Tokens.** The four tiers and strict naming in the token architecture make tokens machine-readable. Tools that read Figma variables or the token files, such as through Figma's MCP server, can generate work that's on-system.
- **Component mapping.** Code Connect links Figma components to their code, so generated code uses the real components instead of look-alikes.
- **Brand and voice guidance**, written as plain text files that can be attached to a tool or project.
- **Reference files and tested prompts**, kept with the workflow playbooks that use them.

**Fixed in every project:** context files go through the same review as tokens. Out-of-date context produces out-of-date work, at scale.

**Fill in at setup:** where context files live, and who owns each one.

## Building a repeatable workflow

1. **Try.** Anyone can experiment with approved tools on Level 1 work.
2. **Document.** When something saves time or makes the work better, write it up as a playbook using the template below.
3. **Pilot.** Someone other than the author runs it on a live project, with Level 2 review.
4. **Adopt.** The AI workflow lead adds it to the playbook library and walks the team through it.
5. **Review.** Each playbook is reviewed quarterly, and whenever its tool changes. Playbooks no one uses are retired.

**Default: a workflow becomes standard after it has worked on two projects, run by two different people.** One success can come down to the person rather than the workflow. This mirrors the "used in two places" rule for components.

## Playbook template

```markdown
# Playbook: Name in plain language

- Owner:
- Tools:
- Verification level: 1 | 2 | 3
- Last reviewed: YYYY-MM-DD

## Use it for
The task, and the result it produces.

## Don't use it for
Where it falls short, or where the risk is too high.

## Inputs
Context files, assets and the brief the tool needs.

## Steps
Numbered steps, with the prompts that work.

## What to check
The failure modes seen so far, so reviewers know where to look.

## Example
Before and after, with the time it saved.
```

## Roles

| Role | Responsibilities |
|---|---|
| **AI workflow lead** | Owns the approved tool list, the playbook library and training. Co-owns context files with the design owner. Often the design system lead or a creative lead. |
| **Reviewers** | Apply the verification level. Ask what was AI-assisted when it isn't stated. |
| **Creative leads and mentors** | Teach judgment of AI output, not just how to produce it. |
| **Contributors** | Disclose AI assistance and own their output. |

**Fixed in every project: people early in their careers learn the craft and the judgment, not only the tools.** Critique of AI-assisted work asks the same question every time: what did you change, and why?

## Disclosure

**Fixed in every project:** AI assistance is always disclosed inside the team, in the pull request checklist and in creative review.

**Adjustable per project:** disclosure to clients follows the contract and the client's own AI policy. Default: explain at kickoff how AI is used in the process, and confirm any limits the client sets.

## In the repo

The pull request checklist gains one section:

```markdown
**AI assistance**
- [ ] No AI assistance
- [ ] AI-assisted. Tools used and what they did:
- [ ] Verification level met (Level 2, or Level 3 where it applies)
```

## Measuring it

**Default measures, reviewed quarterly:**

- Time from brief to first concept
- Revision rounds per project
- Problems caught in review that came from AI output, by type
- Playbook adoption: how many projects use each one

Volume alone isn't a measure of success. More output that needs more fixing is a step backward.

## Worked example: how this kit was made

This kit was written by Dave Peacock working with an AI assistant, as a working example of the approach.

- **Direction was human.** The approach, the principles in priority order and the default positions came first, before any drafting.
- **AI drafted.** The assistant drafted each document from those decisions and kept the structure and the four labels consistent across them.
- **Review was Level 2 throughout.** Every document was reviewed and edited before it was accepted, and the close calls were made by a person and recorded. Naming font size primitives by their value is one; it's in the decision log.

**Fill in at setup:** replace this with an example from the project once the first playbook is adopted.
