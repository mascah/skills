---
description: Develop, validate and release mascah-skills, and build or preview this documentation site.
---

# Maintain the suite

This page is for people changing the suite itself. Repository rules for agents live in [AGENTS.md](https://github.com/mascah/skills/blob/main/AGENTS.md); write on an isolated branch or worktree and use Conventional Commits.

## Check a change

Python 3.12 or newer with its standard library is enough:

```sh
python3 scripts/validate.py
python3 -m unittest discover -s tests -v
python3 __init__.py
git diff --check
```

CI and [lefthook](https://github.com/evilmartians/lefthook) run the same structural, test and registration checks. Validation also confirms that links from these docs to repository files (`https://github.com/mascah/skills/blob/main/...`) still point at files that exist.

## Edit a rule

Each shared rule has one owner in `references/`; [the workflow guide](https://github.com/mascah/skills/blob/main/references/workflow.md) indexes them. Activity-specific guidance lives in its `SKILL.md`. After editing a shared reference, regenerate the copies each skill carries and commit them with the source:

```sh
python3 scripts/bundle_references.py
```

The `skills/<name>/references/` folders are generated-only. Validation rejects copy drift and links escaping a skill. To check one installed folder, run `python3 scripts/validate.py --skill /path/to/skill`. [Why skills are self-contained](adr/self-contained-skill-folders.md)

Structural checks don't prove agent behavior. When skill instructions change, run the [behavior exercises](https://github.com/mascah/skills/blob/main/tests/scenarios.md) in fresh contexts and record what you observed in [the verification record](https://github.com/mascah/skills/blob/main/tests/results.md). Neither proves live tracker access or Hermes delegation.

## Release

Release Please opens a release PR after changes reach `main`. Its simple release updates `.github/version.txt`, `.github/.release-please-manifest.json` and the Antigravity, Claude, Codex and Hermes version fields. Configuration lives in `.github/release-please-config.json`. Review the PR before merging; merging it tags the release.

The version matters to installers. Claude Code and Codex cache the plugin by version, so users receive changes only after a release. Release Please rewrites `plugin.yaml` and folds lines longer than 80 columns, so validation rejects longer lines before that can happen.

The `last-release-sha` field in the Release Please config anchored the 0.1.0 baseline reset at the last integrated suite revision. It was meant to be removed after the first new release PR merged. See the [Release Please reset option](https://github.com/googleapis/release-please/blob/main/docs/manifest-releaser.md). Changing version files or force-pushing doesn't remove old remote tags or releases.

## Documentation site

The site is built with [Zensical](https://zensical.org) from `docs/` and `zensical.toml`. `requirements-docs.txt` pins Zensical and its dependencies with hashes; its header shows how to regenerate it.

```sh
python3 -m venv .venv
.venv/bin/pip install --require-hashes -r requirements-docs.txt
.venv/bin/zensical serve        # preview at http://localhost:8000/skills/
.venv/bin/zensical build --strict
```

`--strict` fails on broken internal links or anchors, as CI does. Pages link to repository files outside `docs/` with full GitHub URLs, because the site only publishes `docs/`. The `docs/work/` folder is excluded from the site, so this repository's own specs and plans can live there without being published.

The [docs workflow](https://github.com/mascah/skills/blob/main/.github/workflows/docs.yml) builds the site on every pull request. On `main`, it also deploys to GitHub Pages at <https://mascah.github.io/skills/>. Only the deploy job gets `pages: write` and `id-token: write`.

!!! warning "One-time repository setting"

    Before the first deploy, a repository admin opens **Settings → Pages** and sets **Build and deployment → Source** to **GitHub Actions**. Until then the deploy job fails, but pull request builds still run.
