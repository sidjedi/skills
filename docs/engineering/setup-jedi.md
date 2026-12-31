## What it does

`setup-jedi` prepares a repo, new or existing, so the rest of the skills work from the first ticket: a short `AGENTS.md`, a glossary, a test runner, CI, and the machine checks the workflow needs.

It shows everything it will do and waits for one confirmation before writing, and it never overwrites what is already there.

## When to reach for it

You invoke this by typing `/setup-jedi`; the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) won't reach for it on its own. It is safe to re-run, for example when a project that had no screens gets its first one.

To configure only the issue tracker and triage labels, use [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills), which this skill calls at the end.

## A standard, fitted to the repo

The testing and CI standard is a set of guarantees, each with the condition under which it applies. The overview lists every one as "applies" or "does not apply, because", and you can change any of them.

| Guarantee | Applies when |
| --- | --- |
| Only the tests of what changed run locally | CI runs the full suite |
| Full suite, lint and structure checks on the pull request | The host has CI |
| A change the build and the tests never read runs nothing | There is CI |
| The suite is split into parallel parts | The test runner can split it without leaving tests out |
| The suite runs again after merge, and a failure opens an issue | Work lands through pull requests, with CI and issues |
| Screens are captured and compared with the default branch | The project has screens CI can boot with fixed data |

The automation is written for the language, test runner and CI host it finds. No language is assumed.

## Common questions

**What do I still have to do by hand?**

Create the remote repo and give the agent access, approve issues, merge, choose the demo data and start each job.

## It's working if

- Nothing is written before you have seen what applies to your repo and said yes.
- A project with no screens gets no capture workflow and no visual rules, and `AGENTS.md` says why.
- Files you already had are still there, with differences shown as a diff.

## Where it fits

`setup-jedi` is a run-once setup, ahead of the main chain. Its neighbour [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) owns the tracker and labels. [ask-matt](https://aihero.dev/skills-ask-matt) routes across the whole set.
