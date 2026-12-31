## What it does

`implement` builds work that has already been decided. You point it at a [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket), a [spec](https://www.aihero.dev/ai-coding-dictionary/spec), or the plan you just agreed in the conversation, and it writes the code, drives [tdd](https://aihero.dev/skills-tdd) at the seams, typechecks as it goes, runs [code-review](https://aihero.dev/skills-code-review), commits to the current branch, and records the result on the ticket. Give it several small tickets and it does them one after another in the same window, each with its own full cycle.

It never reopens the plan. There is no interview, no clarifying round, no proposal of a different approach. Whatever was settled upstream is the input, and the skill's whole job is to turn that into a commit. That is what separates it from typing "build this" at a fresh [agent](https://www.aihero.dev/ai-coding-dictionary/agent), which often redesigns the work while it builds it.

## When to reach for it

You invoke this by typing `/implement` yourself, and the agent won't reach for it on its own. It ships with `disable-model-invocation: true`, so no other skill can call it either. Wherever [ask-matt](https://aihero.dev/skills-ask-matt) or [to-tickets](https://aihero.dev/skills-to-tickets) says "then `/implement` per ticket", that is an instruction to you, not something the agent will do unprompted.

Where the work currently lives decides whether this is the right skill:

| The work is… | Reach for |
| --- | --- |
| One ticket, or several small ones | `/implement #42 #43`, done in dependency order in one [session](https://www.aihero.dev/ai-coding-dictionary/session) |
| A spec, not yet split up, and the build spans sessions | [to-tickets](https://aihero.dev/skills-to-tickets) first, then `/implement` on the tickets |
| A spec, and the build is small | `/implement` directly against the spec |
| Only in the conversation you just had, and it's still small | `/implement` right there, in the same window |
| Not written down anywhere yet | [grill-with-docs](https://aihero.dev/skills-grill-with-docs), or [grill-me](https://aihero.dev/skills-grill-me) if there's no codebase |
| One concrete behaviour you want test-first, with no spec | [tdd](https://aihero.dev/skills-tdd) directly |
| Already built, and you want it checked | [code-review](https://aihero.dev/skills-code-review) directly |

The same-session case is worth naming because the skill's own first line doesn't cover it. `SKILL.md` says "the spec or tickets", which pushes the [model](https://www.aihero.dev/ai-coding-dictionary/model) to look for a file that doesn't exist. If the plan lives only in the thread, say so when you invoke it.

## Prerequisites

`implement` commits to the branch you are on. It does not create one, and it does not ask. Check you are on the branch you want the work on before you start.

If the tickets came from [to-tickets](https://aihero.dev/skills-to-tickets), [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) configured the tracker they live on. `code-review` reads the same configuration to find the originating spec at close-out.

## What one run does

Each ticket goes through these steps, in order:

1. Read the ticket and its spec, if it has one, and work out the seams.
2. Before changing behaviour, drive [tdd](https://aihero.dev/skills-tdd), which agrees the seams with you unless the spec already records them, one red-green slice at a time.
3. Typecheck often, run single test files as it goes. It extends an existing test before writing a new one, and writes none for copy, CSS or markup.
4. Run the new tests, plus the test files of the modules it changed. When that comes close to the whole suite (more than about a quarter of the test files, or a few minutes), it runs only the new and edited tests.
5. Run [code-review](https://aihero.dev/skills-code-review), then commit to the current branch.
6. Mark the ticket done, with the commit and one proof per acceptance criterion. A visual proof that only exists once the pull request is open is written as pending, and `finish-spec` fills it in.

It does not run the full test suite on its own. When the work is done it says which tests it ran and asks what to do next. On a feature branch with every ticket done, that means offering `finish-spec`, which gets the full suite once and opens the PR. On the default branch, it does not offer a local run when CI will run the suite on the push.

The tickets [to-tickets](https://aihero.dev/skills-to-tickets) produces are small tracer-bullet vertical slices, so several fit in one [context window](https://www.aihero.dev/ai-coding-dictionary/context-window) and share what was already read. Before each ticket a gate checks how full the window is. When it is too full, the run stops, tells you which tickets remain, and asks you to [compact](https://www.aihero.dev/ai-coding-dictionary/compaction) and call it again.

## Pre-agreed seams

The skill's central idea is the **seam**, the public boundary you observe behaviour at without reaching inside. Tests live at seams. When the seam is agreed before any code exists, the tests last, and you can rewrite the implementation underneath without changing them.

The agreement happens in one of two places. Seams recorded in the spec, which [to-spec](https://aihero.dev/skills-to-spec) confirms with you, count as agreed, and the run does not ask again. When the spec records none, or there is no spec, you are asked to confirm them before the first test is written.

## Common questions

**It finished, but my ticket is still open.**

It depends on where the ticket lives. A ticket kept as a file is set to `done`, with its delivered criteria ticked and a proof line for each. A ticket kept as an issue gets the same record as a comment and loses its `ready-for-agent` label, but the issue stays open until the PR closes it, or you do. This matters on a dependency chain, because the tracker shows a ticket as unblocked only when its blockers are closed.

**Can I point it at all my tickets at once, or run several in parallel?**

Several in sequence, yes; in parallel, no. For a whole spec in one run, use [implement-spec](https://aihero.dev/skills-implement-spec), which groups the ready tickets into lanes, gives each lane to a [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent) in its own worktree, then merges the results onto one integration branch. Running several `/implement` sessions side by side in one checkout is worse than unsupported. One field report describes a `git commit --amend` in one session landing on another session's commit, a stash vanishing from `refs/stash`, and commits landing on the wrong branch, all in a single afternoon across three issues. The sessions share one working directory, one index, and one HEAD. Users work around this with git worktrees, but `refs/stash` is shared across worktrees too, so worktrees alone do not fix the stash case.

**Can it open a pull request instead of committing?**

Not built in. It commits straight to the current branch. Several people find this too eager, because the code lands before they can verify it works. There is no configuration flag and no PR mode. People override it in the invocation ("commit to a branch and open a PR") or by editing their local copy of the skill. To close a whole spec, `finish-spec` opens the PR once every ticket is done. When the agent does write the PR, [pr](https://aihero.dev/skills-pr) shapes its body.

**Can I keep the review out of the run?**

Yes. Some people do not want it there, because an agent reviewing the code it just wrote is biased toward its own solution. Running [code-review](https://aihero.dev/skills-code-review) in a fresh session against a fixed point is a valid alternative. The same bias is why that skill runs its two axes in separate sub-agents.

**One ticket burned 150k tokens. Am I using it wrong?**

Probably not. The ticket is more likely too big. A run does codebase exploration, a red-green loop per seam, and a review, so a non-trivial ticket exceeding 100k [tokens](https://www.aihero.dev/ai-coding-dictionary/token) is normal rather than a sign something broke. The fix is upstream. Right-size the tickets in [to-tickets](https://aihero.dev/skills-to-tickets) so each fits one fresh window. If a single ticket keeps going over, split it rather than raising the [effort](https://www.aihero.dev/ai-coding-dictionary/effort) level.

**`/implement #2` in a fresh session worked on something completely unrelated.**

The agent resolved `#2` against another numbered list in context, such as a todo file or checklist, rather than the configured tracker. `implement` now fetches a passed reference (and its spec, if any) from the issue tracker, states the ticket's title before starting, and asks when the reference is ambiguous. Check that title matches the ticket you meant; passing the issue URL or `owner/repo#2` removes the ambiguity entirely.

## It's working if

- The session opens by reading the ticket or spec and restating what it will build, rather than asking you what to build.
- You can see an actual `tdd` Skill tool call in the trace, not just tests appearing in the diff.
- Typechecks and single test files run repeatedly during the run, and the full suite does not run unless you agree to it.
- The run reaches a commit on your current branch without you prompting it to carry on, and the ticket lists that commit.
- Each commit is one ticket's worth of change: a vertical slice through every layer, not several tickets swept together.

## Where it fits

`implement` is the build step of the main chain:

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

Its neighbours are [to-tickets](https://aihero.dev/skills-to-tickets), which produces the tickets it consumes and declares the blocking edges that decide their order; [tdd](https://aihero.dev/skills-tdd), which it drives internally at each seam; and [code-review](https://aihero.dev/skills-code-review), which it runs before committing. It sits downstream of the planning skills and trusts them. It does not re-validate the shape of what it was handed, so a badly-structured map or a horizontally-layered ticket gets built as written.

That trust is why [wayfinder](https://aihero.dev/skills-wayfinder) merges onto the chain at [to-spec](https://aihero.dev/skills-to-spec) rather than looping its map straight into `implement`. Go straight to `implement` from a map only when the effort turned out small.

[ask-matt](https://aihero.dev/skills-ask-matt) is the router over the whole set when you are not sure which flow you are in.
