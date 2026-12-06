---
name: ship
description: Assess a candidate for release, or carry out an expressly authorized PR, merge or deployment to a named destination.
---

# Ship to the agreed destination

Read [milestone ownership](references/milestone.md). Establish the candidate revision, target, requested action and project release policy. With an unspecified destination, deliver a readiness assessment and identify the missing decision. A PR, a merge and a production deployment are distinct outcomes.

Inspect current target state, applicable approvals, checks and reviews. Reuse evidence tied to the candidate. If the candidate moved, identify what needs rechecking. For a rollout, establish the signal that would trigger recovery and the project procedure for doing so. Report ready, blocked or missing evidence with reasons.

When the caller authorizes the specific action and project policy permits it, use the existing delivery mechanism. Recheck the revision at the point of action, use revision-bound operations when available, and inspect actual state before retrying an uncertain operation. Confirm the resulting PR, merge commit or deployed revision. Return the observed destination state and the earliest useful post-release check. A readiness verdict alone authorizes no external action.
