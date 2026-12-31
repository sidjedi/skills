# Testing and CI standard

What a prepared repo guarantees about tests, CI and screens: what, when it applies and who does it. The language, the test runner and the CI host come from what the repo already has. Names here are examples, not requirements. Write the automation for what you found.

## What to guarantee

| Guarantee | Applies when |
|---|---|
| **Local is narrow.** While building, only the tests of what changed run on the developer's machine, never the full suite (`implement` sets the ceiling). | CI runs the full suite. With no CI, the full suite runs once, at the end, locally. |
| **The merge request is proven clean.** The full suite, the lint and the repo's structure checks (for example a layer-order check) run in a clean environment. | The repo is on a host with CI. |
| **Inert changes cost nothing.** A change that affects neither the build nor a test runs no suite and takes no captures. A document that the build or a test reads counts as code. | There is CI. |
| **The suite is split.** It runs in parallel parts, one per 1,000 tests, rounded up, never fewer than one. | The runner can split the suite without leaving a test out. |
| **The default branch is checked again.** The suite runs after each merge, and a failure opens an issue, a single one while it stays open. | Work lands through merge requests, there is CI and the host has issues. |
| **Screens are compared.** They are captured on the merge request and compared with the default branch. | The project has screens that CI can boot with fixed data. A command line or an API is proven by tests instead. |

A guarantee that does not apply blocks nothing: record it in `AGENTS.md` with the reason.

## Deciding for a repo

Look at the language, the test runner, the CI host and the workflows already there, and whether there is an interface. In the overview, show each guarantee as "applies" or "does not apply, because …". The user can change any of them. With no host yet (no remote, and the user does not know where it will go), the guarantees that need CI do not apply until `setup-jedi` is run again.

## Who does what

| Piece | Who | When |
|---|---|---|
| Test automation in CI, written for the stack found | `setup-jedi` | Preparing the repo |
| Capture and comparison automation, when there is an interface | `setup-jedi` | Preparing the repo, or on a re-run when the first screen appears |
| Fixed demo data and the list of screens | The first screen ticket (`to-tickets` puts them in it) | The first screen |
| New screens and states added to the list | `implement` and `implement-spec` | Every screen ticket |
| These rules in `AGENTS.md` and `docs/agents/testing.md` | `setup-jedi` | Preparing the repo |
| Issues, labels and the owner's approval | `setup-matt-pocock-skills` | Preparing the repo |
| Visual check, by the same agent | `finish-spec` | Closing a spec |

## What the automation must do

- **Extend what exists.** An existing workflow gains the missing pieces; show the diff.
- **Count on every run.** The number of parts is computed from the tests found, so nobody has to remember to raise it. The parts add up to the whole suite: check that they do.
- **Lint and checks run once,** not once per part.
- **Judge the whole change.** Whether a merge request is inert is decided by its whole diff against the base, not by the last push. A skipped run still reports its status, so a required check never stays waiting.
- **Failure on the default branch:** reuse the open issue. It gets the tracker's `needs-triage` label, never `ready-for-agent`, which may start an automatic implementation.
- **Say the cost.** When the host bills by the minute, tell the user roughly how many CI minutes each piece adds, as an estimate.

### Screen comparison

- No AI, and it never blocks the merge. `finish-spec` decides what a change means.
- Both sides are captured with the same recipe and the same data, with the clock and the data fixed. The demo data is invented, never real user data.
- Remove what makes the same screen come out different on each run: animations, a blinking cursor, the browser redrawing only part of the page (example, in Chromium: `--disable-partial-raster`).
- The list of what changed can be read without downloading images. It names new and removed screens, and the previous version of each changed screen is kept.
- A side that cannot be captured is listed as not captured, never as unchanged.
- With no screens listed yet, it passes and captures nothing.
- Before trusting the list, run a merge request with no screen change and confirm it comes out empty.

## What stays manual

Creating the remote repo and giving the agent access, approving an issue, merging, choosing the demo data, starting each job and installing skills in a cloud environment.
