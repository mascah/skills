# mascah-skills

Engineering skills for solo developers and teams working with coding agents.
Ask for the result you want: a spec, a plan, a fix, a check, a review or a
release. The agent follows your project's own rules and tells you where the
result is. Nothing runs until you ask, and nothing is published unless you,
or a policy your project records, authorize it.

**Documentation: <https://mascah.github.io/skills/>** (sources in [docs/](docs/index.md))

## Install

Claude Code:

```sh
claude plugin marketplace add mascah/claude-plugins
claude plugin install mascah-skills@mascah
```

Codex:

```sh
codex plugin marketplace add mascah/skills
codex plugin add mascah-skills@mascah
```

Antigravity:

```sh
agy plugin install https://github.com/mascah/skills
```

A single skill, for any agent the [skills CLI](https://github.com/vercel-labs/skills) supports:

```sh
npx skills add mascah/skills --skill build --agent claude-code
```

Team installs, updates and Hermes: [Install](docs/install.md).

## Start

| Phase | Ask the agent | You get |
| --- | --- | --- |
| `spec` | What should this do for the user? | Acceptance examples, or a saved spec |
| `plan` | How should we deliver this change? | Ordered work and a checkable milestone |
| `build` | Build this feature or fix this bug. | A verified candidate you can try |
| `test` | Does this revision meet the milestone? | Reproducible observations and gaps |
| `review` | Challenge this spec, plan or PR. | Findings and one recommendation |
| `ship` | Is this ready? Open the PR, merge or deploy. | Readiness, or the action you authorized |

Enter at any phase, or hand over a whole milestone. See
[where to start](docs/start-here.md), [what gets created](docs/index.md#what-gets-created)
and [the walkthroughs](docs/walkthroughs/index.md).

## Develop

`python3 scripts/validate.py` and `python3 -m unittest discover -s tests` check
the distribution. Editing rules, releasing and previewing the docs:
[Maintain the suite](docs/maintain.md). Adapted ideas are credited in
[ATTRIBUTION.md](ATTRIBUTION.md). MIT licensed.
