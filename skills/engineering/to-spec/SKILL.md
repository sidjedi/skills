---
name: to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed. User stories and acceptance criteria carry ids and proofs so they can be checked later."
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

   If the user points at a stage of `docs/roadmap.md` ("spec the next stage"), read that row and scope the spec to **that stage only**.

2. **Size the spec.** One spec is closed by one pull request, so look for slices in the request that could ship on their own (see Slices below). If there is more than one, propose one spec per slice, in order. If the user agrees, record each slice as a stage in `docs/roadmap.md` and write the spec of the **first one only**. Ask this together with the seams of step 3, in one message.

   In an existing roadmap, add the rows where they belong and keep the statuses; a stage that holds more than one slice is split into rows. With no roadmap, create one holding a table with the columns `# | Stage | The user can now… | Blocked by | Status | Spec`, every row `todo`.

3. Sketch out the seams at which you're going to test the feature. Existing seams should be preferred to new ones. Use the lowest public interface that can prove the behaviour: business rules at the domain module, wiring and permissions at the route. Cover each route once and rule variations below it. The project's testing doc wins.

Check with the user that these seams match their expectations.

4. Write the spec using the template below, then publish it to the project issue tracker. Apply the `ready-for-agent` triage label - no need for additional triage - unless the tracker doc reserves that label for the owner's approval: then leave it to the owner and say so.

5. Run `python <skill-dir>/scripts/check_spec.py <feature-dir> --spec-only` (the folder holding `spec.md`). It fails if an acceptance criterion has no Proof. Fix the spec and rerun until it exits 0. If the script is wrong for this spec, you may go on, but say why in `Further Notes`. If the tracker keeps the spec only as an issue (no `spec.md` file, as on a GitHub-only tracker), the script has nothing to read: skip this step and say so.

6. If the spec came from a roadmap stage (or step 2 just recorded one), set that row to `specced` and fill its `Spec` column.

## Slices

A slice is worth a spec of its own when it:

1. **Works alone:** someone can use or see something, through every layer the project has (data, logic and whatever the user touches: a screen, a command, an API).
2. **Can go to production:** once merged, nothing is left half wired (unfinished work ships switched off), a data migration works alongside what is already running, and the suite passes.
3. **Depends only on what came before:** each slice names the ones it needs, and none waits for a later one in order to work.

A spec is probably still too big when it would take more than about 6 tickets, or a diff above about 1,000 lines. A small diff is what makes a pull request reviewable, a fault easy to trace and a change easy to revert.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A numbered list of user stories, each with a stable id. Keep it focused: **at most about 15 stories**, one per distinct user goal. Do not split a goal into variants (list, filter, empty state); the variants are acceptance criteria. Each user story should be in the format of:

US-1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
US-1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

The list should cover every distinct goal of the feature, no more.

## Acceptance Criteria

One row per verifiable behaviour, grouped under the story it serves (`AC-<story>.<n>`). Each row says **how it will be proven**. Keep it to observable behaviour, not implementation. Cover the paths that are not the happy one **by grouping**: one row per behaviour that carries real risk (authorisation, data loss, invalid input that could corrupt state). Generic error and empty states of a screen share a single row ("every list shows an empty state and a recoverable error"), instead of one row per screen. Say under Out of Scope what you leave out on purpose. Aim for roughly 2 to 4 ACs per story.

| ID | Criterion | Proof |
|----|-----------|-------|
| AC-1.1 | The account page shows the balance of every account | test |
| AC-1.2 | The balance card is readable on a phone | visual: account page, 390px |

Proof is one of: `test` (a behaviour test at the seam above), `cmd: <command>` (a command whose exit code settles it), or `visual: <screen/route>` (checked visually, never as a test, the way the project's `AGENTS.md` says: the captures of a PR workflow when the project has one, a browser in the session otherwise). The exact test id is recorded later, in the ticket. Choose `cmd:` when a cheap command settles the AC, and `test` when there is logic or risk to protect; the project's `AGENTS.md` holds the exact line. A `test` proof does not mean a new test: one test may prove several criteria, and an existing test may be extended.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- The seams the user confirmed, one per line: the public interface, whether it already exists, and the behaviour it proves. Implementers take these as agreed and do not ask again
- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)
- Anything from the project's `AGENTS.md` that applies (test limits, what is verified visually instead of by test)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>

`<skill-dir>` is the directory that contains this SKILL.md; its `scripts/` folder ships with the skill.
