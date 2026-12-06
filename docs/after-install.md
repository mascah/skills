---
description: What mascah-skills does on install, on first use and when you run setup. Whether it writes files, creates GitHub issues or contacts a tracker.
---

# After you install

## On install

The plugin lands in your harness's plugin cache. Your repository stays as it was, with two exceptions you choose yourself:

- A Claude Code team install writes `.claude/settings.json`.
- Single skills are copied into `.agents/skills/` and recorded in `skills-lock.json`.

The suite registers no hooks, so nothing runs on its own.

## On first use

A skill starts when you ask for its result. Setup is not required. When you ask, the agent:

1. Reads your agent instructions (`AGENTS.md`, `CLAUDE.md`) and follows their pointers to your workflow, checks and release rules.
2. Inspects the checkout to answer what it can before asking you.
3. Changes only what the request needs. A question usually changes nothing; a fix changes code; "save this as a spec" writes one file. Notes, glossary entries or decision records appear when an investigation or decision should outlive the conversation, and the agent tells you where.

## If you run setup

Setup records how your project works so every later request can follow it. Run it once, then whenever your practices change:

```prompt
Use setup-mascah-skills to read our repository instructions and CI, then record how we verify changes, where review evidence goes, and who owns release.
```

Setup:

- Looks at agent instructions, documentation folders, glossary, decision records, git remotes and check commands.
- Writes one compact file, `docs/agents/workflow.md`, or updates the workflow file you already have.
- Adds a short pointer to that file where your harnesses read their instructions, between `<!-- mascah-skills:start -->` and `<!-- mascah-skills:end -->`, and leaves the rest alone. If `CLAUDE.md` already defers to `AGENTS.md`, one pointer in `AGENTS.md` is enough; with an unknown harness, it uses `AGENTS.md`. Running setup again updates that block; it doesn't add another.
- Asks only about preferences it can't infer and that would change what the agent does.

Setup creates no spec, glossary, decision record, ticket or label. It doesn't touch GitHub. A git remote tells it a tracker might exist; it doesn't make that tracker the place to write. [What a team typically records](adapt.md)

## Will it write files?

Only files the request needs, in your checkout, following your project's branch and commit rules. See [What gets created?](index.md#what-gets-created) for each kind of result and its default location.

## Will it create GitHub issues or contact a tracker?

It reads an issue when you point at one and the agent has access. It creates, labels, comments on or closes issues only when you ask, or when your recorded workflow authorizes it. Without that authority you get drafts to review. [Issues and trackers](issues.md#will-this-create-a-github-issue)
