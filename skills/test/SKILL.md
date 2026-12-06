---
name: test
description: Verify a candidate, reproduce a reported failure, or independently check whether a milestone works.
---

# Verify the candidate

Read [milestone ownership](references/milestone.md) and [verification](references/verification.md). Identify the revision or dirty inputs, acceptance and project commands. Exercise the relevant behavior, including an affected failure or recovery path. Prefer an isolated fixture when tests have external effects. Record any check the environment prevents.

For a verification-only request preserve the candidate. A failing check is a valid result. Report the input, expected and observed behavior, and reproduction. If the caller also asks to add regression tests or fix the behavior, carry out that scope and identify which revision each result covers. Return passed, failed and unexercised checks with evidence a subsequent reviewer can use.
