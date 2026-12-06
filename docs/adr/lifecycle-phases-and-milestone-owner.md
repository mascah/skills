# Six callable phases with one owner per milestone

## Context

People recognize a small set of phases more easily than a catalog of specialist
skills. Other suites showed both the value and the risk of such phases. Their
labels can hide consequential behavior: a planning command that creates an
issue per task, a test command that also repairs code, or a review that counts
role-played personas as independent reviewers. Those details matter when
another program treats a result as independent review or evidence of release.

## Decision

- Ship six independently callable phases: `spec`, `plan`, `build`, `test`,
  `review` and `ship`. They compose the existing specialist skills and evidence
  rules instead of replacing them.
- The agent that receives a request owns the result and the conversation. A
  phase request ends with that phase's result. A milestone request lets the owner
  compose the phases needed to reach the authorized destination. The owner
  interrupts the person for decisions that change the user experience,
  authority or agreed risk, or for missing intent, not for routine choices.
- Publish issues only for work that is independently assigned.
- A verification-only request leaves the candidate unchanged.
- Release readiness is separate from the release action. Opening a PR, merging
  and deploying are distinct outcomes, each needing its own authorization.
- Independent review means a fresh context. Several personas in one session
  count as one reviewing context. Record which harnesses actually answered, and
  when a required reviewer is missing, report partial coverage and hold the
  dependent decision.
- Graft and other external runners are optional providers that a project may
  permit. A scheduled review owns only its review result. Scheduling, durable run
  identity, reattachment and notification belong to the integration that runs it.

## Alternatives and consequences

Scored routing bands and routing configuration tables were considered. They
would add attention cost to every request before any project needs them, so
routing stays a short prose preference that setup records. A new execution
backend would duplicate process supervision that providers such as Graft
already supply.

Reconsider routing configuration when two repositories need conflicting routes
that prose fails to convey. Consider a new execution backend when a required
capability is unavailable or unreliable in the current providers. Evaluate
scheduled execution separately, using the replay and phone checks in
[the scheduled review walkthrough](../walkthroughs/scheduled-review.md).

## Sources

Research completed on 2026-12-06. It was last tracked at `a7cacf0` as
`docs/work/261206-lifecycle-skills/discovery.md`.

- [Addy Osmani's lifecycle](https://skills.addy.ie/lifecycle/) and
  [command sources at the inspected revision](https://github.com/addyosmani/agent-skills/tree/57d90c8b288b6d87787e6451f24af6e095ef4488/.claude/commands):
  the six phase names and their scenario-based tutorials.
- [Project Architect's milestone and role model](https://github.com/Druthulu/ProjectArchitect/wiki/How-it-works):
  one counterpart for the person, with bounded work passed to fresh experts.
- [Polyagent's delegation procedure](https://github.com/ohmgh/polyagent/blob/main/plugins/polyagent/skills/polyagent/references/delegation.md):
  separating local work, native delegation and permitted cross-vendor callouts.
- [Graft](https://github.com/mascah/graft): process supervision and
  harness-specific access for external reviewers.
