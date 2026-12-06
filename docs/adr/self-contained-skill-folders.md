# Make every skill folder self-contained

## Context

Individual installers, such as the `skills` CLI, copy one `skills/<name>/`
folder into a project. The original layout linked shared guidance at the
repository root by path, so a skill installed alone had broken links. Checks of
the complete plugin did not expose the defect.

## Decision

- Every published `skills/<name>/` folder works alone. All its local links
  resolve inside the folder, and it uses no symlinks to files outside it.
- Shared guidance is authored once in the root `references/` folder. Each rule
  has one owner, and
  [the workflow guide](https://github.com/mascah/skills/blob/main/references/workflow.md)
  is the maintained index of those owners. The guide itself is not bundled.
- A development helper, `scripts/bundle_references.py`, follows each skill's
  local links, including transitive ones, and writes the required files into
  `skills/<name>/references/`. Those folders are generated-only and committed.
  Users and installers never run a build step.
- A skill names optional helper skills and includes enough fallback guidance to
  proceed without them.
- Validation rejects generated-copy drift, unused copies and links that escape a
  skill. Tests validate every skill copied alone as well as the full plugin.

## Alternatives and consequences

Symlinks or root-relative links keep one copy on disk but break when a single
folder is installed. Inlining shared rules into each skill by hand would drift.
Generated copies duplicate bytes in the repository and require maintainers to
run the helper after editing a shared reference. Validation makes a forgotten
run fail loudly.

Reconsider if every supported installer can resolve plugin-level shared files
for a single installed skill.

## Provenance

Retains the decisions of the standalone distribution and focused-guidance
specification, delivered on 2026-10-05 (`03aa6b3`, `acb58f2`). The specification
was last tracked at `a7cacf0` as `docs/work/portable-skills/spec.md`. Verification
results remain in
[the verification record](https://github.com/mascah/skills/blob/main/tests/results.md).
