---
description: Where to start with a small bug, a feature idea, an agreed spec, an issue, an existing PR, a milestone or unfinished work. Prompts you can type and the results to expect.
---

# Where to start

Find your situation, copy the prompt and adapt the details. You don't need to name a skill; the agent picks one from what you ask for. Naming one (`/mascah-skills:build` in Claude Code) also works.

## A small bug

```prompt
The export command crashes when the report has no rows. Reproduce it, fix it and give me a branch to try.
```

**What happens.** The agent reproduces the crash and records the command it used. It writes a regression test that fails for the right reason, fixes the code and runs your project's checks. Then it reviews its own diff.

**What you get.** A branch with the fix and test, or the changed files if your project doesn't let agents commit. The report lists the checks that ran and how to try the fix. A clear bug needs no spec, plan or ticket.

## A feature idea

```prompt
I want people to export a report as CSV. Help me define the smallest useful version. Don't build anything yet.
```

**What happens.** The agent reads the code around reports and answers what it can from the checkout. It asks only about choices that change the outcome, such as which columns and what an empty report should produce. It proposes acceptance examples and the cheapest way to check the idea with a real person.

**What you get.** In the chat: the intended behavior, acceptance examples and any decisions still open. Nothing is saved yet. Say "save this as a spec" and it writes `docs/work/<yymmdd>-csv-export/spec.md`. [When a spec is worth writing](specs-and-plans.md#when-does-a-spec-get-written)

## An agreed spec

```prompt
Build docs/work/261206-csv-export/spec.md. Bring back a branch I can try.
```

**What happens.** The agent reads the whole spec and its Delivery section. It delivers the slices in dependency order and checks that the whole spec's acceptance holds, not just each piece. Then it reviews the combined diff.

**What you get.** A branch, the checks that ran, the acceptance that is met and any that remains, and the shortest way to try it. It doesn't open a PR, merge or deploy unless you ask.

## An issue from your tracker

```prompt
Fix issue #128 in acme/reports.
```

**What happens.** The agent reads the issue body and discussion through `gh` or your harness's GitHub tools. A small standalone issue can hold the whole scope. If the issue points at a spec, the spec holds the requirements. Without tracker access, paste the issue body. The agent won't guess at content it can't read.

**What you get.** The same result as a bug fix. Updating or closing the issue happens only if you ask or your workflow says so. [Issues and trackers](issues.md)

## An existing PR

```prompt
Review PR #42 against issue #40. Report findings here; don't push, comment or merge.
```

**What happens.** The agent identifies the base and head revisions and reads the issue and the diff. It checks the callers the change affects and evaluates behavior against the request.

**What you get.** Material findings with file locations, what would go wrong and how to verify it, plus one recommendation. The report also lists the checks it ran and anything it couldn't examine. Nothing is posted.

## A whole milestone

```prompt
Take CSV export through a reviewed branch. Ask me before anything changes what users see. Stop before opening a PR.
```

**What happens.** One agent owns the milestone and chains whichever phases it needs. It may hand bounded pieces to other agents if your project allows it. It comes back to you for decisions about user experience, authority, agreed risk or missing intent, not for routine technical choices.

**What you get.** A reviewed branch, the evidence behind it and a recommendation. [Hand over a milestone](milestones.md)

## Unfinished work

```prompt
Where did we leave CSV export? Continue from there.
```

**What happens.** The agent reads the spec's Delivery section or handoff note, the branch and the earlier evidence. It checks for anything still running before it repeats an action.

**What you get.** Where things stand, then progress from that point.

## A new project

Start with the [new project walkthrough](walkthroughs/new-project.md). It takes a tiny tool from an empty folder to something a teammate can try. To record how your project works first, see [setup](after-install.md#if-you-run-setup).
