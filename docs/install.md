---
description: Install the full mascah-skills plugin in Claude Code, Codex or Hermes, or copy single skills into a project.
---

# Install

Choose between the full plugin and single skills.

| | Full plugin | Single skills |
| --- | --- | --- |
| What you get | All 21 skills | Only the folders you pick, each with its own references |
| Skill names | Prefixed, for example `mascah-skills:build` | Plain, for example `build` |
| Where it lives | Your harness's plugin cache | `.agents/skills/<name>/` in your project, plus `skills-lock.json` |
| Updates | With each released version | `npx skills update` |

Specialist skills that name an optional helper carry guidance for working without it. The six phases route to specialists such as `implement` and `code-review`, so they work best with the full plugin or with those specialists installed alongside.

## Claude Code

The plugin's marketplace is [mascah/claude-plugins](https://github.com/mascah/claude-plugins). That marketplace points at this repository, so you add the marketplace once and install `mascah-skills` from it.

=== "Just for me"

    ```sh
    claude plugin marketplace add mascah/claude-plugins
    claude plugin install mascah-skills@mascah
    ```

    This uses the default user scope. It writes to `~/.claude/settings.json` and changes nothing in your project. Inside a session, `/plugin marketplace add mascah/claude-plugins` and `/plugin install mascah-skills@mascah` do the same; the second opens a panel where you pick the scope.

=== "For my team"

    Run these once in the repository and commit `.claude/settings.json`:

    ```sh
    claude plugin marketplace add mascah/claude-plugins --scope project
    claude plugin install mascah-skills@mascah --scope project
    ```

    The committed file declares the marketplace and turns the plugin on:

    ```json
    {
      "extraKnownMarketplaces": {
        "mascah": { "source": { "source": "github", "repo": "mascah/claude-plugins" } }
      },
      "enabledPlugins": { "mascah-skills@mascah": true }
    }
    ```

    That file doesn't download the plugin for anyone else. Each teammate, once per clone, starts Claude Code in the repository and accepts the folder trust prompt, which registers the marketplace. Then they run:

    ```sh
    claude plugin install mascah-skills@mascah --scope project
    ```

    In a folder that isn't trusted, Claude Code ignores the committed marketplace and the install reports that the plugin wasn't found. Running `claude plugin marketplace add mascah/claude-plugins` first also works and leaves the committed file intact.

Use a skill by describing the result you want, or by name: `/mascah-skills:build`.

**Update.** Claude Code keeps the cached copy until the plugin's version changes, so updates arrive with releases rather than with every commit. Auto-update is off for this marketplace unless you turn it on under `/plugin` → Marketplaces.

```sh
claude plugin marketplace update mascah
claude plugin update mascah-skills@mascah
```

The new version loads in your next session, or after `/reload-plugins`. To remove the plugin, run `claude plugin uninstall mascah-skills@mascah`, adding `--scope project` for a team install.

## Codex

This repository is its own Codex marketplace.

```sh
codex plugin marketplace add mascah/skills
codex plugin add mascah-skills@mascah
```

Both commands write only to your Codex home (`~/.codex`). Select an installed skill or ask for it by name.

**Update** by refreshing the marketplace and adding the plugin again. **Remove** it with `codex plugin remove mascah-skills@mascah`.

```sh
codex plugin marketplace upgrade mascah
codex plugin add mascah-skills@mascah
```

## Single skills for any agent

The [skills CLI](https://github.com/vercel-labs/skills) copies individual skill folders into your project. List what's available, then pick:

```sh
npx skills add mascah/skills --list
npx skills add mascah/skills --skill build --agent claude-code --agent codex
```

The command above writes `.agents/skills/build/`, links it from `.claude/skills/build` and records it in `skills-lock.json`. Commit those files to share them. Repeat `--skill` for more, for example `--skill build --skill implement --skill implement-spec --skill code-review` for building with its usual specialists. Update with `npx skills update` and remove with `npx skills remove build`.

Single skills aren't prefixed. If your agent already has a command called `review` or `plan`, ask for the result in words ("review this PR against the issue"). Alternatively, install the full plugin, whose names don't collide.

## Hermes

Hermes loads this repository as a local plugin. Its `__init__.py` registers every skill as `mascah-skills:<skill>`.

```sh
git clone https://github.com/mascah/skills.git ~/src/mascah-skills
mkdir -p ~/.hermes/plugins
ln -s ~/src/mascah-skills ~/.hermes/plugins/mascah-skills
hermes plugins enable mascah-skills
```

Load a skill with `skill_view("mascah-skills:shaping")`. Update with `git pull` in the clone. Delegation and scheduling stay in your Hermes configuration; the suite doesn't change it.

!!! note "How these steps were checked"

    On 2026-12-06, the Claude Code (2.1.337) and Codex (0.172.0) steps ran in throwaway home directories. Both installed version 0.3.0 with all 21 skills. The skills CLI (1.10.1) installed `build` into a temporary project, where it passed standalone validation. The Hermes steps were checked against [Hermes's plugin documentation](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins) and the repository's registration check only.
