# Selecting independent reviewers

Read the project's existing workflow preferences and any local user instructions. A personal preference might say “For substantial spec reviews use fresh sessions across distinct harnesses. For routine diffs use the current harness.” A team preference might say “External providers are disabled for this repo. The release owner must approve production.” Use the approved providers and scope for this repository. Model choice and permission to share project material are separate decisions.

For a required multi-harness panel, pin the reviewed snapshot and give each reviewer a self-contained brief with the same artifact, acceptance and question. Include the diff base when reviewing code. Keep the first-round reports independent. Verify each claimed failure against the artifact, then return a consolidated result with provenance.

Use a native tool when it supports the requested harness, fresh context and access. A permitted external runtime configured by the user or project can supply those capabilities with fresh context and read-only access; confirm requested reviewers resolve to distinct harnesses when cross-harness independence is required. An empty answer, a failed process or an unresolved timeout leaves that reviewer outstanding. Keep the workflow tool-agnostic so the lifecycle skills can run anywhere.
