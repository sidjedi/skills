---
name: finish-spec
description: "Close a finished spec's branch: run the structural checks, the full suite once (in CI when the PR workflow runs it), the visual checks, then write the PR body with real evidence and open the PR. Does not review code. Use when implement or implement-spec hands off a finished spec, or the user asks to close its branch."
---

Closes the branch of a spec whose tickets are implemented. `/implement-spec` calls it after `code-review` and its fixes; call it by hand after implementing tickets with `/implement` in layers.

It does **not** review the code: `code-review` already did, and running it twice is waste. This skill only checks what no review checks: record, proofs, the full suite once (in CI when the PR workflow runs it) and the screen. Then it opens the PR.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Steps

1. **Locate** the spec folder (`.scratch/<feature>/` on a local or hybrid tracker) and the fixed point (the commit where the integration branch left main). Ask only if you cannot tell.

2. **Structural checks** (they exit 1 on a gap). When the tracker keeps the spec and tickets only as issues (a GitHub-only tracker, no spec folder), skip both and say so in the PR Evidence:
   - `python <skill-dir>/scripts/check_spec.py <feature-dir>`: every AC has a proof and a ticket.
   - `python <skill-dir>/scripts/check_tickets.py <feature-dir> --stale-visual`: every `done` ticket cites a commit that exists, and every AC it delivers has a proof line. It also lists the visual ACs that need a fresh look.

   Fix **mechanical** gaps yourself (a missing proof line, a status left as `ready-for-agent`) and commit the fix. A gap that needs code or a decision is not yours to fix: go to step 6 and report it.

3. **Full suite, once.** An **inert** change touches nothing the build or a test reads (for example `.scratch/` records, or docs that nothing loads). If the whole branch is inert (`git diff --name-only <fixed point>..HEAD`), there is nothing to test: do not run or wait for the suite, say so in the Evidence and go on to step 4.

   Otherwise, if a PR workflow runs the full suite, do not run it locally: push the branch, open the PR as a draft (or reuse the existing one), and use the result of the run on the last commit. If there is no such workflow, or no run starts for that commit, or the run skipped the suite although the branch is not inert, run the project's full test command locally in the background (parallel mode; see `AGENTS.md`). Do not wait idly: do step 4 meanwhile.

   The result also covers later **record-only commits**: those that are inert. Confirm with `git diff --name-only <tested commit>..HEAD`. Any other later commit needs a new result.

4. **Visual checks, in one batch,** the way the project's `AGENTS.md` says. Check the visual ACs that step 2 listed (`visual: <screen>` in the spec), one capture per AC; visual ACs not listed reuse the evidence already in their ticket's record. If a check fails, say which AC and what you saw; do not edit code.
   - **Captures from a PR workflow** (the project's `AGENTS.md` names it): they exist only once the PR is open, so this check moves to step 7. Here, only make sure the screens and states of the visual ACs show up in the demo the workflow captures.
   - **No PR workflow:** check them in a single browser session, by the means the session has (for example, call the Skill tool with `browser-harness`).
   - **There are images to open and you cannot open them** (no access to the run's files, no browser in the session): the visual ACs stay unproven and the changed screens unchecked. Open the PR as a draft (or keep it one), write "Visual not validated" in its Evidence, in the PR's language, and list what is missing. A list of changed screens is not a check: it says that a screen differs, not that it is right.

   If the `## Agent skills` block lists a quality doc (`docs/agents/quality.md`), run the checks it names too; those the PR workflow already runs are read from its run, not run again. Their output goes into the PR Evidence; warnings do not stop the PR.

5. **Result of the suite.** Read the result when the run (CI or local) finishes. Green is the only pass. Red or flaky: report the failing tests, do not "fix" tests to pass.

6. **If anything failed** (structural gap needing code, a failed visual check, a red suite): stop here and mark nothing as ready. With no PR yet, do not open one; with a draft PR, leave it as a draft and list the failures in its Evidence. Report each item with its AC. The user decides. A visual check you could not run is not a failure: it takes the draft route of step 4.

7. **If everything passed:** call the Skill tool with `pr` to write the body. Use the checks above as its **Evidence** (script output, suite result with counts, capture paths for visual ACs), not an invented before/after. Then open the PR the way the issue tracker closes work, marked as closing the spec and its tickets. If a PR for this branch is already open (the draft from step 3, or one the user asked for earlier), rewrite its body instead, keeping its closing references or adding them if missing. If the tracker does not use PRs, report the branch instead.

   With a suite result from CI: write the body only after the run finishes, cite the run's link and its test count in the Evidence, then mark the PR ready for review (after the captures below, when there are images to open). A later commit needs a new result, unless it is record-only (step 3).

   With captures from a PR workflow, unless the branch is inert (step 3): open the PR as a **draft** (or use the one already open) and wait for the workflow run on the last commit. When the workflow publishes a **list of changed screens** (each one compared with the base branch, pixel by pixel, no AI), read it. Open the captures of the visual ACs step 2 listed and of every screen on that list, whether or not an AC names it. No such AC and an empty list means no image to open. A change that no AC explains leaves the PR a draft, with the screen named in the Evidence.

   Cite the capture files in the Evidence and replace each pending note in the tickets' proof lines with the file (`AC-x.y -> visual: <file>`), with all proof lines in a single commit, then mark the PR ready for review. That commit is record-only (step 3): it needs neither a new suite result nor another look at the captures, so do not wait for a run it may start. A capture that failed or does not show the AC: leave the PR as a draft, with the pending visual ACs listed in the Evidence.

8. If `docs/roadmap.md` has a stage for this spec, set its row to `done`. When the suite runs in CI, commit this before the push in step 3, so it does not cost another run.

9. Reply with: what passed, what you overrode (a script you judged wrong and why, noted in the ticket's `## Comments`), and the PR or branch.

## Scripts can be overridden, with a reason

If a script blocks and you are sure it is wrong, go on and write `Script override: <what and why>` in the ticket's `## Comments`, and say so in the final reply. Never override silently.

`<skill-dir>` is the directory that contains this SKILL.md; its `scripts/` folder ships with the skill.
