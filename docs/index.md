---
title: Start from where you are
description: Say what you need. The agent picks the procedure, follows your project's rules and tells you where the result is.
hide:
  - navigation
  - toc
---

<div class="hero" markdown>

# Say where you are. Ask for the result you want.

mascah-skills gives a coding agent a working method for specs, plans, builds, checks, reviews and releases. You ask in plain words. The agent follows your project's own rules and tells you what it changed and where. Nothing runs until you ask, and nothing is published unless you, or a policy your project records, authorize it.

[Install](install.md){ .md-button .md-button--primary }
[Find your starting point](start-here.md){ .md-button }

</div>

## What are you working on?

<div class="grid cards" markdown>

-   **You just installed it**

    <span class="label">Ask</span> nothing yet. Each skill starts when you ask. Setup is optional.

    <span class="label">You get</span> no new files. If you run setup, it writes `docs/agents/workflow.md` and a pointer where your agent reads its instructions.

    [After you install →](after-install.md)

-   **A small bug**

    <span class="label">Ask</span> “The export crashes on an empty report. Reproduce it, fix it and give me a branch to try.”

    <span class="label">You get</span> a branch with a regression test and the checks that ran. No spec, plan or ticket.

    [Fix a bug →](start-here.md#a-small-bug)

-   **A feature idea**

    <span class="label">Ask</span> “Help me define the smallest useful version of CSV export. Don't build yet.”

    <span class="label">You get</span> acceptance examples and open decisions in the chat. Ask to save them and you get a spec file.

    [Shape an idea →](start-here.md#a-feature-idea)

-   **An agreed spec**

    <span class="label">Ask</span> “Build `docs/work/261206-csv-export/spec.md` and bring back a branch I can try.”

    <span class="label">You get</span> a verified branch, what passed, what's left and how to try it. No PR until you ask.

    [Build a spec →](start-here.md#an-agreed-spec)

-   **An existing PR**

    <span class="label">Ask</span> “Review PR #42 against issue #40. Report here and don't change anything.”

    <span class="label">You get</span> findings with locations and consequences, plus a recommendation. Nothing posted.

    [Review a PR →](start-here.md#an-existing-pr)

-   **A whole milestone**

    <span class="label">Ask</span> “Take CSV export through a reviewed branch. Ask me before anything changes what users see.”

    <span class="label">You get</span> one agent that owns the work and comes back only for decisions that are yours.

    [Hand over a milestone →](milestones.md)

</div>

## What gets created?

The suite adds no hooks and creates nothing on install. Files appear in your checkout only when a request needs them, and the agent tells you their paths. The locations below apply when your project has no convention of its own; if your repository already keeps specs or decisions somewhere, the agent uses that place, and [setup](after-install.md#if-you-run-setup) can record a different one.

<div class="created" markdown>

| Result | When it's created | Default location | Your repo can set |
| --- | --- | --- | --- |
| Workflow file | Only when you run setup | `docs/agents/workflow.md`, plus a pointer where your harness reads instructions | Its existing workflow file, which setup updates instead |
| Spec | When you ask, or when settled intent should outlive the chat | `docs/work/<yymmdd>-<effort>/spec.md` | Its spec folder |
| Plan | Small questions get a chat answer; substantial sequencing is written down | A Delivery section in the spec, or `plan.md` beside it once extracted | Its plan location |
| Notes and decisions | When an investigation, term or trade-off needs to outlive the chat | `discovery.md` beside the spec, `GLOSSARY.md`, `docs/adr/` | Existing locations |
| Code change | When you ask for a build or fix | A branch or worktree, with the checks that ran | Branch, commit and check rules |
| GitHub issue | Only when you, or your recorded policy, authorize publishing; drafts otherwise | Your tracker | Tracker, labels and who may publish |
| PR, merge or deploy | Only the action you, or your release policy, authorize; otherwise `ship` reports readiness | Your repository and release process | Release owner and required approvals |

</div>

More detail: [specs and plans](specs-and-plans.md) · [issues and trackers](issues.md) · [the six phases](phases.md).

## Six phases, each callable alone

<div class="grid cards" markdown>

-   **Spec** · define what to build

    Acceptance examples and open decisions, or a saved spec.

-   **Plan** · order the work

    The check that proves it works, and the order of the work.

-   **Build** · deliver it

    A verified candidate you can try.

-   **Test** · check a candidate

    Passed, failed and unexercised checks, with evidence.

-   **Review** · challenge it

    Material findings, who reviewed, one recommendation.

-   **Ship** · release it

    Readiness, or the PR, merge or deploy you authorized.

</div>

Use one phase for a quick question or hand over a milestone and let the agent chain them. [How the phases work](phases.md)

## Back after a month away?

- Your specs and plans are still in `docs/work/` (or wherever `docs/agents/workflow.md` says).
- Ask “Where did we leave CSV export?” The agent reads the spec's Delivery section, the branch and earlier evidence before it repeats anything.
- New to the team? Read your repository's `docs/agents/workflow.md` first. It says who reviews what and who can release.
