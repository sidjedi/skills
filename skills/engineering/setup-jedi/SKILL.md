---
name: setup-jedi
description: "Initialize a project for the Jedi workflow: stack, AGENTS.md, glossary, test runner, CI, machine checks, then setup-matt-pocock-skills. Safe to re-run."
disable-model-invocation: true
---

Prepares a repo (new or existing) so the Jedi skills work from the first ticket. It scaffolds with the stack's official CLI, writes a short `AGENTS.md`, wires the test runner and CI, checks the machine, and ends by running `setup-matt-pocock-skills`.

Nothing is overwritten. What exists stays; what differs from the template is shown as a diff for the user to decide.

## Steps

1. **Detect.** Read what exists: `AGENTS.md`, `CLAUDE.md`, the glossary (`CONTEXT.md` or `GLOSSARY.md`), `docs/agents/`, the language's manifest (for example `pyproject.toml`, `package.json`, `go.mod`), the test runner, `git` with its remote, the CI workflows, and whether there is an interface. Done when you can say which pieces below are present, which are missing, and whether the repo is new (no code) or existing.

2. **Brief and stack.** New repo: ask what the project is, for whom, what ships first, whether it will have screens and where it will be hosted, in one round. From the answer, suggest 2 or 3 stacks from `stacks/` with a one-line trade-off each, plus "other" (`stacks/generic.md`). Existing repo: take the stack from its manifest and ask nothing. Done when the stack is chosen.

3. **Overview, one confirmation.** Read `stacks/<stack>.md` and `ci.md`, and show everything you will do: the scaffold command, the files, the test runner, which quality checks to enable (the fast ones in lint, the slow ones for the PR), each with its limit, each guarantee of `ci.md` as "applies" or "does not apply, because …", the CI automation you will write with its cost, and the machine changes (step 5). Optional tools (step 6) are not part of this overview: they have their own confirmation. The user can change any item, limits included; apply what they say. Write nothing before this is confirmed.

4. **Scaffold and write.**
   - New repo: run the stack's create command.
   - Test runner and a passing smoke test, from the stack file.
   - CI automation for the guarantees that apply, as `ci.md` describes it, written for the CI host and runner found. It first runs on the host after the user pushes: say what you verified locally and what only that run will show.
   - `AGENTS.md` from `templates/agents-core.md` plus the stack's `Camadas` block. Keep a block a tool already wrote (for example the one `create-next-app` adds). If `CLAUDE.md` has content, show it and move it into `AGENTS.md`, then leave `CLAUDE.md` as a symlink to `AGENTS.md`, or a one-line `@AGENTS.md` if the symlink fails.
   - Glossary: keep the existing file and its name. If none, create `GLOSSARY.md` from `templates/glossary-seed.md`, seeded with the brief. Offer the rename only when asked.
   - Fit both templates to the repo: keep only the lines and table rows that apply, add a row for a layer the testing table does not name (for example a command line or a public API), and record each guarantee that does not apply, with the reason, in `AGENTS.md`.
   - `docs/agents/testing.md` from `templates/testing.md`, and `docs/agents/quality.md` (slow checks and how to run them) only when the user accepted slow checks.
   - `.gitignore` and `.env.example` per stack.

   Template sections carry `<!-- setup-jedi: <name> v<N> -->`. On a re-run, compare the version and show a diff for the sections that changed.

5. **Machine.** Check, and for each gap ask once before acting:
   - **Statusline:** `~/.claude/settings.json` has a `statusLine` that writes `~/.claude/state/context-latest.json` (the `implement` gate reads it). If missing, back up the file as `<name>.bak-antes-setup-jedi` and add `templates/statusline-context-snippet.txt` to the user's statusline, keeping what is there. With no statusline, use the user's choice.
   - **A browser in the session,** only when the repo has or will have screens: for example Browser Harness, installed and responding (if not, follow its `install.md`).
   - **Python 3:** the check scripts that ship with the Jedi skills run on it, whatever the project's language.
   - **Other tools** (for example `uv`, `pnpm`, `node`, `git`, `gh`, `rtk`): offer only the ones this project's stack uses and the machine lacks.

   Hooks are left alone unless a skill requires one or the user accepts an optional tool in step 6.

6. **Optional tools.** Separate from everything above, with its own confirmation. For each file in `tools/` (a new tool is a new file there; if the folder is missing or empty, skip this step):
   - Already installed: skip it and say so.
   - Read its `Inform and ask` section and tell the user what applies (for example an existing `ANTHROPIC_BASE_URL`). The user decides; never treat it as an automatic block.
   - Run its `Requirements`; if one fails, name it and skip.
   - Show its `Confirm` block and wait for an explicit yes or no, one tool at a time. Without a yes, change nothing. A no is final for this run and is listed in the reply.
   - On yes: back up each config file it touches as `<name>.bak-antes-setup-jedi`, run `Install`, apply its `AGENTS.md` snippet if it has one, then run `Verify`. A command the file marks as not run yet is run once in a scratch folder first.

7. **Git.** If the folder is not a repo, `git init` and one initial commit, after showing what enters it. Create no remote and push nothing.

8. **Skills docs.** Call the Skill tool with `setup-matt-pocock-skills`. It edits `AGENTS.md`; tell it which glossary file the repo uses, and have it list `docs/agents/testing.md` and `docs/agents/quality.md` in the `## Agent skills` block, the only pointer in `AGENTS.md`. The Jedi checks (`check_spec.py`, `check_tickets.py`, `finish-spec`) read specs and tickets under `.scratch/`, so tell it to recommend the hybrid tracker when the repo has (or will have) a GitHub remote, even with `.scratch/` still empty, and local markdown otherwise. Plain GitHub leaves those checks nothing to read: pick it only if the user insists, and say so.

9. **Reply** with what was created, what already existed and was kept, which guarantees of `ci.md` apply and which do not, what is left for the user to do by hand, and any step or optional tool they declined.
