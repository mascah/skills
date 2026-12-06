---
description: What spec, plan, build, test, review and ship each accept, produce and are allowed to change, how they combine, and the difference between release readiness, a PR, a merge and a deploy.
---

# The six phases

Each phase answers one question and can be called on its own. They're not gates: a bug fix can start at build, and a PR can start at review. Call a phase by describing its result or by name.

| Phase | Ask it | It hands back |
| --- | --- | --- |
| `spec` | What should this do for the user? | Acceptance examples and open decisions, or a saved spec |
| `plan` | How should we deliver it? | The check that proves it works and the order of the work |
| `build` | Build this feature or fix this bug. | A verified candidate you can try |
| `test` | Does this revision meet the milestone? | Passed, failed and unexercised checks, with evidence |
| `review` | Challenge this spec, plan or PR. | Material findings, who reviewed, one recommendation |
| `ship` | Is this ready? Open the PR, merge or deploy it. | Readiness, or the confirmed action you authorized |

## spec: define what to build

- **Accepts:** a problem, an idea, the existing product and any decisions already made.
- **Produces:** the desired experience, acceptance examples, constraints and open decisions. For product work, it suggests the cheapest observation that could change the decision. When you ask, it saves a spec.
- **May change:** the spec file when you ask for one or settled intent is worth keeping. Through specialist skills, it may also add a glossary entry or a disposable prototype.
- **Leaves to you:** what to build. It keeps proposed behavior separate from agreed behavior.

## plan: order the work

- **Accepts:** an agreed request or spec, read alongside the code it affects.
- **Produces:** the observable milestone and how to check it, the smallest useful end-to-end increments, prerequisites, integration points, the work that could safely run in parallel and any unresolved product decisions. Rollouts also get an order that keeps things compatible.
- **May change:** the spec's Delivery section or a linked plan, when the sequencing is substantial. It creates tracker issues only within your authority.
- **Leaves to you:** implementation. Planning stops before building unless you asked for both.

## build: deliver it

- **Accepts:** a bug report, a named slice, a plan or a whole milestone.
- **Produces:** the candidate revision or listed uncommitted changes, what passed, remaining gaps and the shortest way to try it.
- **May change:** code and tests on a branch, following your project's rules. A discovered scope change goes back into the spec, and progress into Delivery or a handoff note. It makes routine technical choices without asking and delegates bounded pieces only when your policy allows.
- **Leaves to you:** publishing. A PR, merge or deploy needs your explicit request and destination.

## test: check a candidate

- **Accepts:** a revision or identified uncommitted changes, the acceptance and your project's commands.
- **Produces:** passed, failed and unexercised checks, with the input, expected and observed behavior and a reproduction for each failure. A failing check is a valid result.
- **May change:** nothing in the candidate when you only ask for verification. When you also ask for regression tests or a fix, it does that work and says which revision each result covers.
- **Leaves to you:** whether a failure blocks the milestone.

## review: challenge it

- **Accepts:** a spec, plan, diff or PR at an identified revision.
- **Produces:** material findings with locations, consequences and how to verify them, plus any product decision and one recommendation. It also reports which reviewers actually answered and which perspectives are missing.
- **May change:** nothing. A standalone review leaves fixes, publication and release to whoever owns them.
- **Leaves to you:** what to do about the findings. Under a build mandate, the owner fixes material findings itself.

## ship: release it

- **Accepts:** the candidate revision, the target, the action you want and your project's release policy.
- **Produces:** a readiness verdict (ready, blocked or missing evidence, with reasons). If you authorized an action, you also get the observed result and the earliest useful check after release.
- **May change:** only the specific action you authorized, when your project's policy also permits it. It rechecks the revision at the moment of action and inspects real state before retrying anything uncertain.
- **Leaves to you:** every action you didn't name. With no destination given, it stops at readiness and names the missing decision.

### Readiness, a PR, a merge and a deploy

These are four different outcomes. Saying one never implies the next.

| Outcome | Example request | What ship confirms |
| --- | --- | --- |
| Release readiness | "Is this branch ready to release?" | Checks, approvals and reviews tied to this revision; what's missing |
| Open a PR | "Open a PR for this branch." | The PR exists for the candidate revision |
| Merge | "Merge PR #42 once its required checks pass." | The merge commit, after rechecking the head at merge time |
| Deploy | "Deploy `abc1234` to staging using our runbook." | The deployed revision, the signal that would trigger recovery and the first check to run |

A readiness verdict alone authorizes nothing. If the candidate moves after a review, ship says what needs checking again.

## How they combine

- **One phase.** Ask a phase question and you get that phase's result. "Review this PR" ends with findings.
- **A milestone.** "Take this through a reviewed branch" lets one owner chain spec, plan, build, test and review as needed and stop at the destination you named. [Hand over a milestone](milestones.md)
- **A teammate or scheduled job** can call a single phase with the same meaning. A scheduled review owns only its review. [Scheduled review walkthrough](walkthroughs/scheduled-review.md)

## The specialist skills underneath

The phases route to these specialist skills when they're installed, which the full plugin guarantees. The specialists also work alone and carry fallback guidance for their own optional helpers.

| Phase | Related specialist skills |
| --- | --- |
| spec | `shaping`, `domain-modeling`, `research`, `prototype`, `to-spec` |
| plan | `to-tickets` and `triage`, when work needs tracker assignments |
| build | `implement`, `implement-spec`, `tdd`, `codebase-design`, `code-review` |
| test | None; it runs your project's checks and fixtures |
| review | `code-review` for diffs; independent reviewers under your policy |
| ship | Your project's delivery mechanism and runbook |

[All 21 skills](skills.md)
