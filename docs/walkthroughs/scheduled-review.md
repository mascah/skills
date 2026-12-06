---
description: Walkthrough - rehearse a PR review by hand, then run it from a scheduler. Which automation capabilities the skills supply and which your scheduler or runner must provide.
---

# A scheduled PR review

<span class="meta">Automation · five steps · a scheduler you already run</span>

**Starting situation.** A local branch or a known PR, and a scheduler you already use, such as cron, CI or an agent runtime. A persistent workspace you can reach from your phone, for example a Herdr session, makes results easy to read away from your desk.

**Stopping point.** A scheduled review whose results you can act on from one message. Merging stays a separate, authorized step.

## Who supplies what

The skills do the work and produce the evidence. The machinery around a scheduled run belongs to whatever runs it.

| The skills supply | Your scheduler or runner supplies |
| --- | --- |
| The review itself, at an identified base and head | When it runs and what triggers it |
| A result with phase, artifact and revision, observation, evidence and the decision needed | A durable run identity, so the same input isn't reviewed twice |
| Independent-review rules: fresh context, provenance, missing coverage reported | Reattaching to an attempt that's still running |
| No publishing or merging without explicit authority | Saving the result before sending a notification |
| Readiness tied to a revision, so an old review can't release a moved head | Process supervision, retries, credentials and workspace cleanup |
| Checking real state before repeating a side effect on resume | Notification delivery |

## 1. Rehearse it by hand

Give the owner the base and head revisions, the originating request and a way back to the workspace.

```prompt
Review this revision against this request. Return findings here. Publishing and merging are outside this run.
```

!!! success "Checkpoint"

    The result names the base and head it inspected.

## 2. Make the result readable on a phone

```prompt
Summarize the result so I can decide from my phone: the revision you inspected, what needs a decision, your recommendation and the evidence.
```

If your policy requires an independent review, the result keeps its provenance and reports any reviewer that didn't answer.

!!! success "Checkpoint"

    You can decide what to do from that one message.

## 3. Replay the same input

Run the same review again with an unchanged base and head. A well-behaved runner reuses the finished result for the same repository, base, head and review policy, or reattaches to an attempt still running. A changed base or head is new input.

!!! success "Checkpoint"

    The replay produced no duplicate review and no duplicate notification. Also simulate a failure between saving the result and notifying: the result survives and the notification is sent once.

## 4. Schedule it

Configure your scheduler to invoke the same review with the same authority. Have it alert you on a decision or failure and keep routine results in the workspace.

!!! success "Checkpoint"

    A real trigger produces the same result as your rehearsal, and a routine result doesn't wake you.

## 5. Add an authorized merge trigger (optional)

If your repository's policy allows it, a later trigger can call **ship** with the current candidate, destination, approvals and required checks.

!!! success "Checkpoint"

    Move the head during a rehearsal. The old review must not release the new candidate.

!!! info "Stop here"

    Adopt or build a dedicated runner only when the rehearsal exposes a concrete need, such as lost results or duplicate alerts, that your current scheduler can't meet.
