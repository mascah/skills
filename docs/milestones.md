---
description: Who owns a milestone you hand to an agent, when you'll be interrupted, how independent review works, when Graft helps and what happens when a required reviewer is unavailable.
---

# Hand over a milestone

A milestone is an outcome you can check, plus a destination. For a small fix it can be one sentence.

```prompt
Take CSV export through a reviewed branch. Ask me before anything changes what users see. Stop before opening a PR.
```

## Who owns it

The agent that receives the request owns the result and the conversation with you. Other agents it starts are workers: each gets a bounded result, the revision, the acceptance and the relevant constraints, and returns evidence. The owner integrates the work and answers the workers' routine technical questions. You keep talking to one agent.

Which executor runs a piece follows your project's preferences. Quick, context-heavy work stays with the owner. Review goes to a fresh context.

## When you'll be interrupted

When a decision would change the user experience, the authority you gave or the risk you agreed to, or when intent is missing. The owner brings the decision, its recommendation and the consequence:

> Empty reports could download a header-only file or show "Nothing to export" and skip the download. Both are cheap. I recommend the header-only file, because scripts that consume the export won't need a special case. Choosing the message changes what users see, so it's your call.

Routine technical choices within the scope you gave don't come back to you.

## Across sessions

For work that spans sessions, the owner keeps four things in the existing delivery record, usually the spec's Delivery section: the milestone, the current revision, the decisive evidence and the next action. A new session, or a teammate, resumes from there. Before repeating anything with side effects, it checks the candidate, the previous result and any worker still running.

## Independent review

Independent means a fresh context that hasn't seen the author's reasoning. Several personas role-played in one session count as one reviewer.

For a panel, the owner pins the snapshot and gives every reviewer the same self-contained brief: the artifact, the acceptance, the question and, for code, the diff base. First-round reports stay independent. The owner then checks every claimed failure against the artifact before consolidating. The result names the reviewers that actually answered and the harness each one ran in.

Your project decides which providers may see its material and when a review must be independent. Setup records that. A personal preference might read:

> For substantial spec reviews use fresh Codex and Antigravity sessions through Graft. For routine diffs use the current harness.

A team preference might read:

> External providers are disabled for this repo. The release owner must approve production.

## When Graft is useful

[Graft](https://github.com/mascah/graft) runs reviewers in other harnesses with fresh context and read-only access, and supervises those processes. Use it when your project wants reviewers from a harness the current agent can't start natively. If a native tool supports the harness, fresh context and access you need, use that instead. Graft is optional and only applies where your project permits it.

```sh
graft roles                                          # check reviewers map to distinct harnesses
graft ask ROLE --access read --name UNIQUE_NAME < brief.md
graft wait UNIQUE_NAME                               # collect a turn that is still running
```

## When a required reviewer is unavailable

An empty answer, a failed process or a timeout leaves that reviewer outstanding. The owner reports the findings it has and names the missing reviewer. It holds any decision that depended on that review, such as "ready to merge", instead of quietly substituting another reviewer. If your policy names a preferred reviewer with an allowed fallback, the owner may use the fallback and says so.

## Results for a scheduler

When a job calls a phase, the result states the phase, the artifact and revision, what was observed, the evidence and any decision needed, in the caller's existing output format. [Scheduled review walkthrough](walkthroughs/scheduled-review.md)

**Rule owners:** [Milestone ownership](https://github.com/mascah/skills/blob/main/references/milestone.md) · [Selecting reviewers](https://github.com/mascah/skills/blob/main/references/reviewers.md) · [Delegation](https://github.com/mascah/skills/blob/main/references/delegation.md) · [Decision record](adr/lifecycle-phases-and-milestone-owner.md)
