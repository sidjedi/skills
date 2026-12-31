## What it does

`to-roadmap` turns a project too big for one [spec](https://www.aihero.dev/ai-coding-dictionary/spec) into a short, living roadmap at `docs/roadmap.md`. It interviews you, then orders the work into stages.

Every stage is vertical: it ends with something a user can use or see. There is no stage that only builds a back end, a schema or a setup. The roadmap fixes the order of the work and leaves the detail of each stage for later.

## When to reach for it

You invoke this by typing `/to-roadmap`; the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) won't reach for it on its own.

| Your situation | Reach for |
| --- | --- |
| A large or greenfield project whose direction you know | `/to-roadmap` |
| The way there is not visible yet, and decisions come first | [wayfinder](https://aihero.dev/skills-wayfinder) |
| One idea or one stage that needs sharpening | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| The roadmap exists and the next stage is due | [to-spec](https://aihero.dev/skills-to-spec) |

## Prerequisites

An issue tracker and triage labels configured by [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills). It writes `docs/roadmap.md` in your repo.

## One stage, one spec

Only the next one or two stages need to be clear; later ones may stay vague. When a stage comes up, `to-spec` writes the spec for that stage alone and marks its row. A stage that would not fit in one spec is split.

## It's working if

- Each row says what the user can now do, not which layer gets built.
- The first stage is the thinnest path that works end to end.
- The file stays about one screen long.

## Where it fits

`to-roadmap` sits ahead of the main chain for big projects: `to-roadmap → to-spec → to-tickets → implement`. Its neighbour [to-spec](https://aihero.dev/skills-to-spec) reads one row at a time. [ask-matt](https://aihero.dev/skills-ask-matt) routes across the whole set.
