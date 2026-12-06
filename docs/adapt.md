---
description: Adapt the workflow to your project's technology, tracker, approved providers, evidence requirements and release authority, with a worked example of what setup records.
---

# Adapt it to your team

Start with one real change. Agree on three things: how the agent can tell the change works, who needs to review it and how far the agent may take it. The same "build and verify this feature" request should play out differently in different projects.

| Decision | Solo CLI project | Team maintaining a payments service |
| --- | --- | --- |
| Scope | Acceptance examples live with the code | A spec in the repository, linked from the team's Jira issue |
| Verification | Run the CLI in a temporary directory and try it locally | Run the contract tests and attach the CI result to the change record |
| Review | A second model when a design decision warrants it | Company-approved providers only; payments changes need the owning team |
| Delivery | A branch ready to try | The agent prepares the PR; the release owner follows the production runbook |

## What you can set, and where it takes effect

| You set | Recorded as | Changes |
| --- | --- | --- |
| Technology and checks | The commands that prove a change works, per directory if they differ | What `build` and `test` run, and what counts as evidence |
| Tracker | GitHub repository, local-only, or your existing convention, plus label names | Where issues are read, drafted and (when authorized) published |
| Approved providers | Which harnesses or models may see project material | Who `review` and delegated work may use |
| Evidence requirements | What a change must show and where it goes, such as the CI link on the issue | What `ship` checks before calling something ready |
| Release authority | Who may open PRs, merge and deploy, and the runbook to follow | Which actions `ship` may take and which it only reports |

Authority to publish, merge or release comes from you or from policy your project records. Routing preferences, such as which reviewer to use, choose among permitted options and grant nothing extra.

## A worked example

Here are the instructions a payments team already keeps in its repository:

```markdown title="AGENTS.md (before)"
# payments-platform

- Run `make check` before pushing. Services under `services/payments/` also need `make contract`.
- `services/payments/` is owned by the Payments team (see CODEOWNERS).
- Production deploys follow docs/runbooks/deploy.md. Only the release owner deploys.
```

A maintainer asks:

```prompt
Use setup-mascah-skills to read our repository instructions and CI, then record how we verify changes, where review evidence goes, and who owns release.
```

Setup reads `AGENTS.md`, `CODEOWNERS`, the CI workflow and the runbook, asks one question it can't answer from the files (which AI providers the company approves) and writes:

```markdown title="docs/agents/workflow.md"
# Agent workflow

## Paths
- Specs: `docs/specs/<effort>.md`; design decisions in `docs/decisions/`.

## Tracker
- Jira project PAY. Issues point at the spec; agents draft issue text, people create and move tickets.

## Checks and evidence
- Everywhere: `make check` (see .github/workflows/ci.yml).
- `services/payments/`: also `make contract`; link the CI run on the Jira issue.

## Review
- Providers: company-approved only; no external review CLIs.
- `services/payments/`: a Payments team approval (CODEOWNERS).

## Release
- Agents may open PRs. Merging needs the required approvals.
- Production: the release owner follows docs/runbooks/deploy.md.
```

This team's harnesses all read `AGENTS.md`, so setup adds one pointer there and leaves the original lines alone:

```markdown title="AGENTS.md (added block)"
<!-- mascah-skills:start -->
Agent workflow preferences: [docs/agents/workflow.md](docs/agents/workflow.md)
<!-- mascah-skills:end -->
```

Now "Is PR #311 ready to release?" gets an answer tied to those rules. For example: `make contract` evidence is missing from PAY-482, and a Payments approval is still needed. Ship stops there. Deploying stays with the release owner.

For a live example of instructions this suite follows, see this repository's own [AGENTS.md](https://github.com/mascah/skills/blob/main/AGENTS.md). It requires isolated worktrees and Conventional Commits, lists the checks to run and names the external surfaces the agent must not write to.

## Keep it maintainable

- **Link, don't copy.** Point at the CI workflow, policy or runbook the owning team maintains.
- **Scope team rules.** In a shared repository, attach a rule to the service path or change type it applies to. Shared defaults stay at project level.
- **Review it like code.** The workflow file is plain Markdown in your repository, so changes go through your normal review.
- **Rerun setup** when practices change. It updates its own block and merges with what you wrote.

**Rule owners:** [`setup-mascah-skills`](https://github.com/mascah/skills/blob/main/skills/setup-mascah-skills/SKILL.md) · [Common discipline](https://github.com/mascah/skills/blob/main/references/discipline.md) · [Selecting reviewers](https://github.com/mascah/skills/blob/main/references/reviewers.md)
