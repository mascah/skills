---
description: Walkthrough - change behavior in a codebase you inherited, from tracing duplicate notifications to a release-readiness assessment under team rules.
---

# An inherited codebase

<span class="meta">Team · five steps · an hour or two</span>

**Starting situation.** A repository you can test locally, with an existing CLI, service or UI. Pick a repeated action that should produce one visible result. The prompts assume a notifier where people see duplicate alerts after reconnecting. If the team hasn't recorded its checks and release rules yet, [run setup first](../after-install.md#if-you-run-setup).

**Stopping point.** A release-readiness assessment. Opening the PR, merging and deploying are separate decisions your team makes.

## 1. Spec: trace before you define

```prompt
People see duplicate notifications after reconnecting. Trace a notification from completion to display. Show me where two legitimate completions differ from a replay of the same completion.
```

Check the example together, then ask the agent to record the agreed distinction in the change's spec. Edit the shared glossary only if the team adopts the definition.

!!! success "Checkpoint"

    The spec states, with a concrete example, what counts as a replay and what counts as a second real completion.

## 2. Plan: find the smallest compatible change

```prompt
Find the smallest compatible change. Show how you'll exercise a replay, a second real completion and recovery after a restart.
```

The agent reads existing persisted data and, if a stored format changes, works out a rollout order that keeps old and new versions compatible.

!!! success "Checkpoint"

    Three named checks, plus a rollout order if stored data changes.

## 3. Build: hand over the milestone

```prompt
Own this milestone through a reviewed branch. Come back if resolving a duplicate would suppress a legitimate user alert.
```

This one request covers every phase needed to reach a reviewed branch. The owner may use independent workers if your project's policy allows.

!!! success "Checkpoint"

    The only interruption, if any, is the decision you asked to be consulted on.

## 4. Test and review: see the evidence

```prompt
Show me the user-visible notification count for all three cases, and the material review findings for this revision.
```

!!! success "Checkpoint"

    Three counts tied to one revision. If your policy requires reviews from two harnesses, the result names both or reports the missing one.

## 5. Ship: assess against team rules

```prompt
Assess this branch for rollout under our project's release rules.
```

Ship checks the candidate, the recovery action and how you'd tell duplicate alerts from missing ones after release.

!!! info "Stop here"

    You have a readiness verdict with reasons. Each next action is separate: "open the PR", "merge it" or "deploy it", and each needs the authority your team's rules require.
