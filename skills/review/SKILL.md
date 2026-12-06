---
name: review
description: Review a spec, plan, diff or PR at an identified revision, including independent cross-harness review when requested.
---

# Review the artifact against its purpose

Read [milestone ownership](references/milestone.md). Identify the user problem, artifact and revision or snapshot. For a spec, challenge assumptions and acceptance against a concrete scenario. For a plan, inspect dependency order, feasibility and how the pieces integrate. For a diff, identify the base and head, inspect relevant callers and evaluate behavior against the request. The code-review skill adds detailed diff guidance.

For delegated review follow [reviewer selection](references/reviewers.md). Apply the repository's review policy. For a panel give each reviewer the same snapshot and problem in a fresh context before sharing findings. Ask what specific scenario would fail and how to verify it. Inspect the evidence, reconcile duplicates and give one recommendation. Report the reviewers that actually answered and missing perspectives. Return material findings with locations, consequences and any product decision. A standalone review leaves changes, publication and release to their authorized owner.
