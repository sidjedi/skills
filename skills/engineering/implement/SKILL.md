---
name: implement
description: "Implement a piece of work based on a spec or set of tickets. Accepts several small tickets and runs them one after another in the same context window."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes ticket references, fetch each (and its spec, if any) from the issue tracker and state its title before starting it. If a reference is an issue with no spec or tickets and the tracker doc has a rule for that case, follow it before building (it may have you write the derived ACs as a spec and one ticket), so the record and the `finish-spec` checks have something to read. If a reference is ambiguous, ask. If the user passes several tickets (or "the next N ready tickets"), do them **in dependency order, one after another, in this same context window**.

## One ticket = one full cycle

Every ticket gets the whole cycle below, as if it were its own run. Sharing the window is only about reusing what you already read: **never merge tickets into one pass or one code commit.** Each ticket still gets its own record entry, but the records may share one `docs` commit (step 7).

1. **Gate.** Before starting each ticket, run `python <skill-dir>/scripts/context_gate.py`.
   - exit 0: go on.
   - exit 1: do **not** start the ticket. Stop, say how many tickets are done and which remain, and tell the user to run `/compact` and call `/implement` again with the remaining ones.
   - exit 2 (no reading): estimate instead. Add up the size of the files the ticket touches, divided by 4, plus the tickets already done in this window; stop if the total passes ~150k tokens.
   The gate applies **between** tickets. Never abandon a ticket half-built because of it.
2. **Understand.** Read the ticket and the code it touches. Read the ticket's `Entrega:` line: those `AC-` ids are what must be proven.
3. **Build.** Before you change behaviour, call the Skill tool with "tdd". Seams recorded in the spec are already confirmed, so do not ask again; if none are recorded, confirm them with the user as `tdd` says. Follow the project's `AGENTS.md` for test limits (for example, tests only at the declared seam, a small number per AC, each test tied to an AC). These test rules override `tdd` where they differ: extend an existing test before writing a new one; assert everything one behaviour produces in the same test; write no test for copy, CSS, markup, framework guarantees or the absence of something removed; before committing, delete tests that another test now covers. Anything visual is **not** a test: check it the way the project's `AGENTS.md` says (for example, the captures a PR workflow takes, or a browser in the session, such as Browser Harness, when the project has none) and keep the capture path as evidence. If the project's captures come from a PR workflow, make sure the new screen or state shows up in the demo it captures; the check itself happens in `finish-spec`, once the PR exists, and the proof stays pending until then (step 7).
4. **Run the right tests.** A change that affects neither the build nor a test needs none: say so. Otherwise run typechecking regularly and single test files regularly. At the end run only the new tests plus the test files for what you changed: the ones you created or edited, and those of the modules you changed (if a shared template or helper changed, leave the wider check to the full run). Never a name filter built from domain words (for example pytest's `-k`).
   - **The ceiling is set by effect, not by name.** When that list comes to more than about a quarter of the test files, or would take more than a few minutes, do not run it: run only the new and edited tests and leave the rest to the full run at the end.
   - Use the project's parallel mode for partial runs too, when it has one.
   - Wait for a test run in the foreground, with a generous timeout.
5. **Review.** Call the Skill tool with "code-review" to review this ticket's work. After fixing what it raised, run only the tests of what the fix changed, under the same ceiling.
6. **Commit** to the current branch, one commit per ticket, as `<type>(<feature-slug>): <what changed> [ticket NN]`.
7. **Record.** Update the ticket in the issue tracker: set its `Status:` line to `done` (the repo convention; add a short note in parentheses if something is left out, e.g. `done (falta só a captura)`), tick the checkboxes that were delivered, and make sure the `## Registro` / `## Comments` section lists the commit and what was not done. If the ticket has an `Entrega:` line, add one proof line per AC there: `- AC-1.1 -> tests/test_x.py::test_name` or `- AC-1.2 -> visual: <capture path>`. When the capture can only exist once the PR is open, write `- AC-1.2 -> visual: pendente (finish-spec)`: never cite a capture you have not opened. The record cites the ticket's code commit hash, so it cannot live inside that commit. Write each ticket's record entry as you finish it, but commit them together in a single `docs` commit at the end of the run (after any rebase, so the hashes are final). Never create one docs commit per ticket. Never leave an implemented ticket as `ready-for-agent`. When the ticket is an issue rather than a file (a GitHub-only tracker), post the same record as a comment on it and remove its `ready-for-agent` label instead.
8. **Check.** Run `python <skill-dir>/scripts/check_tickets.py <feature-dir> --ticket <NN>`. Fix what it reports and rerun. A ticket that is an issue rather than a file has nothing for the script to read: skip it and say so.

Then the next ticket, back to step 1.

## Scripts can be overridden, with a reason

The scripts catch structural gaps; they do not judge. If one blocks you and you are sure it is wrong, go on and write `Script override: <what and why>` in the ticket's `## Comments`. Never override silently.

## The full suite

Do NOT run the full test suite on your own: it can take many minutes. When the work is done, say which tests you ran and ask before doing anything more:

- **Feature branch, every ticket of the spec or feature done:** ask whether to run `finish-spec` now. It gets the full suite once (CI or local) and opens the PR. If the user confirms, call the Skill tool with "finish-spec".
- **Feature branch, tickets still pending:** say which remain. The full suite waits for `finish-spec`, unless the user asks for it now.
- **Default branch:** when CI runs the full suite on what you push, do not offer a local run; say CI will run it. Otherwise ask whether to run the full suite before pushing.

When you run the suite yourself, use the project's parallel mode if it has one (for example `pytest -n auto`).

`<skill-dir>` is the directory that contains this SKILL.md; its `scripts/` folder ships with the skill.
