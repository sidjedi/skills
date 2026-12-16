# Issue tracker: GitHub issues + local markdown

Two places, each with one job. Don't mix them.

| What | Where | For |
| --- | --- | --- |
| **Issue**: the idea, its triage and the owner's approval, until the PR closes it | GitHub Issues, one per idea or feature, via `gh` | The way in. The owner approves the work here (`ready-for-agent`). |
| **Spec, tickets and AC proofs** | `.scratch/<feature-slug>/` | What `implement`, `implement-spec` and `finish-spec` read and check. Shipped in the same PR as the code. |

A ticket is **not** a GitHub issue: no sub-issues, no native blocking links for tickets. Blocking edges live as text in the ticket files.

The links between the two:

- the issue body carries a `Spec: .scratch/<feature-slug>/spec.md` line once a spec exists;
- the top of `spec.md` carries `Issue: #N`;
- the PR carries `Closes #N`.

## Issues (GitHub)

Use the `gh` CLI inside the clone; it infers the repo from `git remote -v`.

- **Create an issue**: `gh issue create --title "..." --body "..." --label needs-triage`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --label <label> --json number,title,labels`.
- **Comment on an issue**: `gh issue comment <number> --body "..."`.
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`, within **Approval is the owner's** below.
- **Close**: the PR's `Closes #N` closes the issue. With no PR (`wontfix`): post the explanation with `gh issue comment <number> --body "..."`, then `gh issue close <number>`.

File issues only into the user's own repo. Never file into `mattpocock/skills` (the repo these skills come from) unless the user owns it. In a fork, `gh` can default to the upstream parent, so before the first `gh issue create` of a session, check the target with `gh repo view --json nameWithOwner` and confirm it with the user if it is not their repo.

## Approval is the owner's

Only the owner puts `ready-for-agent` on a GitHub issue: it approves the work, and it may trigger an automated implementation. No skill applies it on its own; apply it only when the owner explicitly asks (for example "move #42 to ready-for-agent" in `/triage`).

When a skill says to apply `ready-for-agent` to a spec or tickets, it applies only to the `Status:` line of the files under `.scratch/`. Leave the GitHub issue's labels as they are and tell the user the issue waits for the owner's approval.

## Specs and tickets (`.scratch/`)

- One feature per directory: `.scratch/<feature-slug>/`
- The spec is `.scratch/<feature-slug>/spec.md`
- Implementation issues are one file per ticket at `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`, never a single combined tickets file
- Triage state is recorded as a `Status:` line near the top of each issue file (see `triage-labels.md` for the role strings)
- Comments and conversation history append to the bottom of the file under a `## Comments` heading

## When a skill says "publish to the issue tracker"

- A **spec or tickets** (`/to-spec`, `/to-tickets`): create files under `.scratch/<feature-slug>/` (creating the directory if needed). If there is an originating issue, add the `Spec: .scratch/<feature-slug>/spec.md` line to its body and `Issue: #N` to the top of `spec.md`.
- An **idea, bug or triage note** (`/triage`, ideas from research): create or comment on a GitHub issue (see **Issues (GitHub)**).

## When a skill says "fetch the relevant ticket"

- A ticket: read the file at the referenced path (`.scratch/<feature-slug>/issues/<NN>-<slug>.md`).
- An issue number (`#N`): read it as in **Read an issue**. If the body has a `Spec:` line, read that spec and its tickets too. If it has none, look for a `.scratch/*/spec.md` with `Issue: #N` at the top (a spec written while implementing the issue, see below) and read that one.
- An issue with **no** spec that is about to be implemented (`/implement #N`): the contract is the "Agent Brief" comment if there is one, else the issue body. Derive the ACs from it, comment the list of ACs and the chosen seams on the issue, and write them down before building:
  - `.scratch/<feature-slug>/spec.md`, with `Issue: #N` at the top and the `to-spec` acceptance criteria table (rows `| AC-1.1 | <criterion> | <proof> |`, the proof being `test`, `cmd: <command>` or `visual: <screen>`);
  - one ticket `.scratch/<feature-slug>/issues/01-<slug>.md` in the `to-tickets` local ticket format: `**Entrega:** AC-1.1, ...`, `**Status:** ready-for-agent` and one checkbox per AC.

  These files are what the `finish-spec` checks read; without a `Status:` line the ticket is never checked. This rule is for implementing only: other skills that fetch an issue (`to-spec`, `to-tickets`, `triage`, `code-review`) never write these files because of it.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a file with one **child** file per ticket.

- **Map**: `.scratch/<effort>/map.md` (the Notes / Decisions-so-far / Fog body).
- **Child ticket**: `.scratch/<effort>/issues/NN-<slug>.md`, numbered from `01`, with the question in the body. A `Type:` line records the ticket type (`research`/`prototype`/`grilling`/`task`); a `Status:` line records `claimed`/`resolved`.
- **Blocking**: a `Blocked by: NN, NN` line near the top. A ticket is unblocked when every file it lists is `resolved`.
- **Frontier**: scan `.scratch/<effort>/issues/` for files that are open, unblocked, and unclaimed; first by number wins.
- **Claim**: set `Status: claimed` and save before any work.
- **Resolve**: append the answer under an `## Answer` heading, set `Status: resolved`, then add a context pointer (gist + link) under the `## Decisions so far` heading in `map.md`.
