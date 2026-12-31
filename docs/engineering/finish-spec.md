## What it does

`finish-spec` closes the branch of a [spec](https://www.aihero.dev/ai-coding-dictionary/spec) whose [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) are built. It checks the record and the proof of every acceptance criterion, gets the full test suite once, looks at the screens, writes the pull request body from that evidence and opens the pull request.

It does not review code. [code-review](https://aihero.dev/skills-code-review) has already done that, and running it twice is waste. This skill only checks what no review checks.

## When to reach for it

Type `/finish-spec`, or the agent reaches for it: [implement-spec](https://github.com/sidjedi/skills/blob/jedi/skills/engineering/implement-spec/SKILL.md) calls it at the end of a run, and [implement](https://aihero.dev/skills-implement) offers it once every ticket is done.

## Prerequisites

An issue tracker configured by [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills), and Python 3 for the check scripts. The structural checks read the spec and tickets from `.scratch/`, so a tracker that keeps them only as issues gets a note in the evidence instead.

## One suite, real evidence

| Situation | What it does |
| --- | --- |
| A pull request workflow runs the suite | Waits for that run instead of repeating it locally |
| No workflow | Runs the suite locally, once |
| The branch changes nothing the build or a test reads | Runs no suite and says so |
| The workflow publishes a list of changed screens | Opens them too, not only the ones an acceptance criterion names |
| It cannot open images | Leaves the pull request as a draft, marked as not visually validated |

## Common questions

**Why is my pull request still a draft?**

Something in the evidence is missing: a failed check, a red suite, a screen that changed with no acceptance criterion to explain it, or a visual check that could not be run. The pull request body names which.

## It's working if

- The full suite runs once for the branch, not once locally and again in CI.
- Every visual criterion cites a capture file that was actually opened.
- The pull request body quotes real results: counts, a run link, capture paths.
- A failure leaves the pull request unopened or in draft, never marked ready.

## Where it fits

`finish-spec` is the last step of the build chain: `to-spec → to-tickets → implement → code-review → finish-spec`. Its neighbour [pr](https://aihero.dev/skills-pr) writes the body from the evidence this skill gathers. [ask-matt](https://aihero.dev/skills-ask-matt) routes across the whole set.
