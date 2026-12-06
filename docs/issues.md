---
description: When issues are drafted or published, whether an issue can hold all the scope, and which document owns requirements when you have both a spec and a ticket.
---

# Issues and trackers

## Will this create a GitHub issue?

Not unless you ask. A tracker is for work that someone else will pick up independently, so issues appear only when that need is real:

- **Drafted** when you ask for assignable pieces of work (the `to-tickets` skill). You get complete drafts in the chat, or as local files if your project keeps drafts.
- **Published** only when you say "create them" or your recorded workflow authorizes the agent to publish. Before publishing it checks for duplicates. It creates the issues before linking their dependencies and reports any step that failed.
- **Not labeled ready.** Creating an issue never adds `ready-for-agent`. Readiness is a separate check.

`plan` creates tracker issues only within your authority and only for real coordination needs. Discussing, researching or reviewing never publishes anything by itself.

## Will it touch my tracker?

| Action | When it happens |
| --- | --- |
| Read an issue, its discussion and dependencies | When you point at it and the agent has access |
| Create, edit, label, comment or close | Only when you ask, or your recorded workflow says so |
| Store credentials | Never in tracked files; access stays with your harness or `gh` |

No tracker? Everything works locally. Specs live in git, and ticket drafts stay in the chat or in your project's draft folder. Other trackers, such as Jira or Linear, work through the convention you describe in `docs/agents/workflow.md`; the suite's concrete commands are for GitHub.

## Can an issue hold all the scope?

Yes, for small standalone work. The issue body owns the scope and acceptance, and the agent works from it directly. Without tracker access, paste the body; the agent can't recover an issue from git.

When an issue grows into design work, its scope moves into a spec, and the issue becomes a pointer to that spec.

## When you have a spec and a ticket

**The spec owns the requirements.** The issue is a pointer for assignment and discussion. A good issue body is short:

```markdown
Implement the compatibility reader for the export migration.

Scope: docs/work/260901-export-v2/spec.md; Delivery slice: compatibility-reader.
Repository: OWNER/REPO; revision: FULL_IMMUTABLE_SHA.
Acceptance: spec.md#existing-exports-remain-readable at that revision.
Delivery/dependencies: spec.md#delivery (or its linked plan).
Coordination: related issue/PR links, when they exist.
```

The pinned revision lets anyone recover the full scope from git, even without the tracker.

| Lives in the tracker | Lives in the spec |
| --- | --- |
| Assignment, labels, discussion, progress, PR links | Requirements, acceptance, decisions, slices and their dependencies |

Routine tracker activity needs no commit. If a discussion changes what should be built, the spec changes and the issue points at the new revision.

You'd typically have both when a spec is large enough to split into slices that different people or agents pick up. One spec, one issue per independently assigned slice, and native dependency links that mirror the spec's Delivery order.

## Ready for an agent

`ready-for-agent` means an agent can start now, not just that the issue is well written:

- Scope and acceptance are clear, accessible and within the caller's authority.
- Inputs exist at a pushed revision. Local, unpushed documents don't count.
- Prerequisites are delivered and integrated. A closed issue or an unmerged branch isn't enough.
- Nobody is already working on it, and a parent issue isn't queued alongside its own children.
- Research and human decisions aren't disguised as implementation work.

The `triage` skill checks this, and `implement` checks again before starting. Familiar labels are `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human` and `wontfix`; setup maps them to whatever your project already uses.

**Rule owners:** [Tracker scope and readiness](https://github.com/mascah/skills/blob/main/references/assignments.md) · [GitHub operations](https://github.com/mascah/skills/blob/main/references/github.md) · [`to-tickets`](https://github.com/mascah/skills/blob/main/skills/to-tickets/SKILL.md) · [`triage`](https://github.com/mascah/skills/blob/main/skills/triage/SKILL.md)
