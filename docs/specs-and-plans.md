---
description: When a conversation is enough, when a spec gets written and where, and where your plan goes - in the chat, in a spec's Delivery section or in a separate plan file.
---

# Conversations, specs and plans

## When is a conversation enough?

Most of the time. The agent saves a document only when someone will need it after the conversation ends.

- A question with an answer stays in the chat.
- A clear bug goes straight to a fix with its issue or description.
- A small planning question gets a short answer.
- An idea that turns out not to be worth building ends with the reason, and creates no work.

## When does a spec get written?

**Usually when you ask** ("save this as a spec"). When shaping settles intent that is worth keeping, the agent can also save it on its own judgment and tells you the path; saving is local and publishes nothing. A spec earns its place when the agreed behavior must outlive the conversation:

- The work will take several sessions, or several people.
- An issue or a teammate needs a stable place to point at.
- Someone should review the intent before any code exists.

You decide what the behavior should be. While it's still proposed, the agent says so, and it lists open decisions rather than inventing answers. A spec can be saved with open questions; the affected work can't start until they're answered. During a milestone, progress goes into the existing Delivery section or a handoff note.

### Where it goes

By default each effort gets a folder dated when it was created:

```text
docs/work/<yymmdd>-<effort>/spec.md
```

CSV export, started on 6 December 2026, would get `docs/work/261206-csv-export/spec.md`. Later documents for the same effort, such as discovery notes or an extracted plan, join that folder.

### What's in it

Problem, intended behavior, constraints, acceptance, decisions and out-of-scope, each only when useful. Concrete examples beat exhaustive user stories:

```markdown
# CSV export for reports

## Intended behavior
Anyone who can view a report can download it as CSV, with the same columns
and order as the on-screen table.

## Acceptance
### Empty reports export a header row
A report with no rows downloads a file containing only the header line.

## Delivery
1. **writer**: CSV writer for one report ([acceptance](#empty-reports-export-a-header-row)).
2. **download**: the Download CSV action. Needs writer.
```

### Use your own location

If your repository already keeps specs somewhere, for example `rfcs/`, the agent uses that. To make it explicit, record it in `docs/agents/workflow.md`, either through [setup](after-install.md#if-you-run-setup) or by hand:

```markdown
## Paths
- Specs: `design/specs/<yyyy-mm>-<effort>.md`
- Extracted plans: beside the spec as `<effort>.plan.md`
```

## Where does my plan go?

There are three forms. Use the smallest one that works.

| Form | Use it when | It lives in |
| --- | --- | --- |
| Short answer | The question is small, or you're about to build | The conversation |
| Delivery section | A spec needs real sequencing. This is the default | `## Delivery` inside the spec |
| Separate plan | The sequence needs its own reading or upkeep | `plan.md` beside the spec, linked from Delivery |

**What a plan holds.** Named slices linked to the acceptance they serve, real prerequisites, affected areas, migration order, integration and handoff. It doesn't hold requirements. "Existing login sessions stay valid" is acceptance, so it goes in the spec. "Deploy a reader for both token formats before changing how tokens are issued" is Delivery.

**When to extract.** Move Delivery into `plan.md` when someone needs to read or maintain the sequence on its own, such as a long migration or a rollout shared by several teams. Move the detail and leave a link; don't keep two copies. If the scope changes, the spec changes, not the plan.

**What isn't a slice.** Individual tests, commands and commits. A slice is something you could check end to end.

Without a spec, `plan` answers in the conversation. If that plan needs to survive, save the agreed scope as a spec and the plan becomes its Delivery section.

## After delivery

Keep useful specs and plans as history. Current behavior lives in the code and your maintained docs. A trade-off future maintainers would otherwise misunderstand goes in a decision record (`docs/adr/` by default).

**Rule owners:** [Specification and Delivery](https://github.com/mascah/skills/blob/main/references/specification.md) · [`spec`](https://github.com/mascah/skills/blob/main/skills/spec/SKILL.md) · [`plan`](https://github.com/mascah/skills/blob/main/skills/plan/SKILL.md) · [`to-spec`](https://github.com/mascah/skills/blob/main/skills/to-spec/SKILL.md)
