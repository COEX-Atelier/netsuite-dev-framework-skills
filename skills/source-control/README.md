# Source Control & CI

SDF-aware git and CI operations that keep source control and the NetSuite account in sync. These work through the `suitecloud` CLI and `git` — no GitHub tooling required.

| Skill | What it does |
|---|---|
| **ns-object-sync** | Pulls a single SDF-owned object that was edited in the NetSuite UI back into source control, with a reviewed diff and a descriptive commit. The manual counterpart to drift detection. |
| **ns-conflict-resolve** | Resolves merge conflicts in SDF project files (`Objects/*.xml`, `manifest.xml`, FileCabinet) using SDF-aware rules instead of treating them as plain text. |
| **ns-ci-diagnose** | Reads a failing GitHub Actions SDF workflow run and returns one root cause and one exact fix, matching logs against the SDF failure catalogue. |

This library has no skill for merging or releasing. For the branch and deployment model, see [the branch and environment map](../project-setup/ns-github-setup/references/branch_environment_map.md). Follow your own project's release procedure.
