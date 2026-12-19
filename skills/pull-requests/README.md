# Pull Request Lifecycle

The create → diagnose path for SDF feature branches on GitHub. Each skill is NetSuite-aware: it understands SDF objects, deploy strategies, and the downstream deployment.

| Skill | What it does |
|---|---|
| **ns-pr-create** | Creates a well-formed pull request for an SDF feature branch — inspects the diff, flags SDF anti-patterns, and generates a NetSuite-aware description. |
| **ns-pr-diagnose** | Diagnoses why a PR cannot merge, classifies the blocker (merge conflict, CI failure, or branch protection), and routes to the specialist skill that resolves it. |

Merging and releasing have no skill here. For the COEX NetSuite project, the delivery procedure is in the release runbook and PLAYBOOK § 3 of `COEX-Atelier/netsuite`.
