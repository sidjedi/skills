---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code, running small tickets in sequential lanes, then reviewing and closing the branch."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible. Prefer fewer, fuller lanes over many small ones: parallelism only pays when lanes are truly independent.

## Lanes

A **lane** is a chain of tickets that one implementer subagent builds **in sequence**, in one worktree on one branch. It exists so several small tickets share one context instead of paying one subagent each.

Plan lanes from the frontier and the ticket sizes (`P` ≈ 30k, `M` ≈ 60k, `G` ≈ 110k tokens):

- tickets in a lane follow their blocking order;
- a lane holds at most **four `P`, three `M` or two `G`** tickets; for mixed sizes keep the estimated total near that ceiling, and start a new lane when the next ticket would pass it;
- tickets with no dependency between them go in different lanes and run in parallel;

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Run it on Sonnet. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. Do not open a PR yet, not even a draft: `finish-spec` opens it at the end, so a PR workflow runs the full suite once and not on every push. Only if the user asks for an early PR, open it as a draft after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets, and tell them each push may run the suite.

4. Plan the lanes (above), then start one fresh **implementer subagent** per lane, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - goes through its tickets in order. For **each** ticket it calls the Skill tool with `tdd` to build it, runs the new tests plus the test files of the modules it changed (if a shared template or helper changed, leave the wider check to the final run; if that list comes to more than about a quarter of the test files or a few minutes, run only the new and edited tests; use the project's parallel mode when it has one), commits, then records the ticket and runs the check as `implement` steps 7 and 8 describe. It does not run `code-review` or the context gate: the lane size is the budget;
   - follows these test rules, which override `tdd` where they differ: seams recorded in the spec are already confirmed, so do not ask; extend an existing test before writing a new one; assert everything one behaviour produces in the same test; write no test for copy, CSS, markup, framework guarantees or the absence of something removed; before committing, delete tests that another test now covers;
   - when the project captures its screens in a PR workflow, adds each new screen or state to the demo it captures;
   - waits for tests in the foreground, never with short-timeout `Monitor` calls used as a sleep;
   - never runs the full suite and has no user to ask about it: `finish-spec` gets it once at the end;
   - merges the integration branch tip into its own branch before reporting done.

5. Once an **implementer subagent** completes a lane, merge its work to the integration branch with a **merger subagent** (a Haiku model is enough). Merge **without squashing** (merge commit or fast-forward) so the commit hashes recorded in the tickets stay valid.

6. If this changes the **frontier** of available tickets, plan and start more lanes. This allows for maximum concurrency.

7. Once all tickets are complete, call the Skill tool with `code-review` on the integration branch, from the orchestrator and never inside an implementer's context. Fix all issues raised by the code review in a single fresh **implementer subagent**. The fix subagent runs only the tests of what it changed, under the same ceiling as in step 4, never the full suite. It adds a test only for a reproducible bug, preferably as a case in an existing test.

8. Call the Skill tool with `finish-spec`. It runs the structural checks, the full suite once (in CI when available), the visual checks and opens the PR (or reports how the tracker closes the work). If the user asked for the early draft in step 3, it rewrites that PR's body (keeping the closing references) instead of opening another. Then comment the code review's reports from step 7 on the PR. If a roadmap stage exists for this spec, `finish-spec` sets it to `done`.

9. Clean up all **implementer subagent** worktrees.
