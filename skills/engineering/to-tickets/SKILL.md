---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker).
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first

</vertical-slice-rules>

Prefer **fewer, fuller slices**. Every ticket costs a fixed overhead (re-reading spec and code, a record, a check), so many tiny tickets burn tokens without adding safety. Aim for roughly **3 to 6 tickets per spec**, each one a real vertical behaviour a user could notice. Merge slices that touch the same files or the same flow, and fold trivial prefactors into the first slice that needs them. Trust the implementer to build a larger slice in one go; split only when a slice would clearly not fit one context window or has independent parts that can run in parallel.

**The first screen brings its demo.** When the project's screens are captured by CI and there is no fixed demo data or list of screens yet, the first ticket that builds a screen includes both. If `AGENTS.md` records that captures do not apply only because there was no screen yet, tell the user to rerun `/setup-jedi` to add them.

**More than 6 tickets means the spec is too big.** One spec is closed by one pull request, and this one would be hard to review. Before publishing, propose splitting it into parts that each work alone, can go to production and depend only on earlier parts. If the user agrees, narrow the spec to the first part, record the others as stages in `docs/roadmap.md` and cut tickets for the first only. If the user declines, go on. The batches of a wide refactor (below) do not count.

Give each ticket a **size** from a rough guess of the context it will take to build: `P` (about 30k tokens), `M` (about 60k), `G` (about 110k). `M` and `G` are the normal sizes; a spec made only of `P` tickets was cut too fine. Sizes feed the lane planning in `/implement-spec`.

Finish with an **integration ticket** (usually `M`) blocked by the others when any AC crosses layers or tickets (a status shown in one screen that is produced by another, an API code the UI depends on). It owns the cross-cutting ACs, runs the test files of the areas it connects (never the full suite, which `finish-spec` owns; when those files add up to a large share of the suite, only the ticket's new and edited tests), and checks the pieces work together. Skip it when every AC is local to one ticket.

Give each ticket the stories and criteria it delivers (the `US-` and `AC-` ids from the spec). Every `AC-` in the spec must be delivered by one ticket (the owner); an AC that crosses tickets is owned by the integration ticket. If the spec has no ids, add them to the spec first (or tell the user to rerun `/to-spec`).

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **Delivers**: the `US-`/`AC-` ids
- **Size**: P, M or G
- **What it delivers**: the end-to-end behaviour this ticket makes work

Ask the user:

- Does the granularity feel right? (the default is coarse: say if you want it finer)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown.

### 5. Publish the tickets to the configured tracker

Publish the approved tickets. **How** depends on the tracker `/setup-matt-pocock-skills` configured; the tickets are the same either way, only the shape of the blocking edges changes:

- **Local files** (also a hybrid tracker whose tickets are local files) → write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first). Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below: one ticket per file, never a single combined file.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. If the source was an existing issue, make each ticket its sub-issue (tracker doc's operation). Apply the `ready-for-agent` triage label unless instructed otherwise (or the tracker doc reserves it for the owner's approval); the tickets are agent-grabbable by construction.

After publishing, run `python <skill-dir>/scripts/check_spec.py <feature-dir>`. It fails if an AC has no ticket or a ticket cites an id that is not in the spec. Fix and rerun until it exits 0 (a wrong script result may be overridden, with the reason noted in the ticket). When the tracker keeps the spec and tickets only as issues (no feature folder), skip the script and say so.

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Entrega:** US-1, AC-1.1, AC-1.2

**Tamanho:** P

**Status:** ready-for-agent

- [ ] AC-1.1 <criterion, as written in the spec>
- [ ] AC-1.2 <criterion, as written in the spec>

</local-ticket-template>

<issue-template>

## Parent (optional)

The parent issue's title followed by its reference on the tracker.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

## Acceptance criteria

Delivers: `US-…`, `AC-…`. Size: P/M/G.

- [ ] AC-1.1 Criterion 1
- [ ] AC-1.2 Criterion 2

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Omit this section when blockers were set as native edges.

</issue-template>

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

`<skill-dir>` is the directory that contains this SKILL.md; its `scripts/` folder ships with the skill.
