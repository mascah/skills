# Ship a Markdown skill suite, not a workflow application

## Context

This repository used to ship Grove: a CLI, a knowledge schema, work records,
templates and a controller loop. Grove became a standalone application. The
remaining need was a set of engineering skills that work in a hobby project or
a team repository, with or without a tracker, and without upstream plugins.

## Decision

- The plugin is named `mascah-skills` in every supported harness: Antigravity,
  Claude Code, Codex and Hermes. The marketplace is named `mascah`. Claude Code's marketplace
  lives in [mascah/claude-plugins](https://github.com/mascah/claude-plugins);
  this repository keeps the Codex marketplace file.
- Skills are plain Markdown instructions. The suite adds no replacement CLI,
  work-ID registry, knowledge schema, synchronization service, status fields or
  required scaffold of empty files.
- Durable intent and consequential decisions live in git. A tracker owns
  coordination: assignment, labels, discussion, progress and PR links. A small
  standalone task may live entirely in its issue.
- Existing project conventions override the suite's default paths. Skills work
  without setup when their context can be inferred.
- The caller owns runtime concerns: dispatch, model routing, concurrency,
  scheduling, retries, process supervision and notification. The suite supplies
  the work and its evidence. This repository ships no scheduler, webhook service,
  locking service or two-way issue/document sync. It also ships no GitLab,
  Linear or Jira integration beyond respecting a project's existing convention.
- Changing this repository does not authorize writes to upstream skill
  repositories, installed plugins, Hermes configuration or external trackers.

## Alternatives and consequences

Keeping an application would give one place for state. It would also make every
project adopt that application before getting value from a skill. Markdown
skills load in each harness's existing skill mechanism. Without a CLI, nothing
enforces a lifecycle. Each skill therefore states its own authority, artifacts
and evidence, and validation checks the distribution rather than runtime use.

Reconsider when a capability that projects need cannot be expressed as skill
instructions plus the caller's existing runtime.

## Provenance

Retains the constraints and out-of-scope decisions of the four-stage refactor
specification approved on 2026-10-05 (repository history at `045a78f`). The
specification was last tracked at `a7cacf0` as
`docs/work/mascah-skills-refactor/spec.md`. The maintained rules now live in
[the workflow guide](https://github.com/mascah/skills/blob/main/references/workflow.md)
and its linked owners.
