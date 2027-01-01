# Contributing

[简体中文](CONTRIBUTING.md) | **English**

Questions, suggestions, and verifiable candidate improvements are welcome. Human and AI contributors follow the same workflow. Maintainers are responsible for review, merging, release, and subsequent maintenance; passing tests alone does not mean a contribution is accepted.

## Proposal and review

1. Check existing issues, pull requests, documents, and the current version to avoid duplicate work. Each issue should have one clear objective, an explicit scope, expected outcome, and minimal reproduction or reference.
2. A maintainer or module owner confirms task boundaries, owned paths, dependencies, and acceptance criteria. Coordinate overlapping work before proceeding. Do not modify the main branch directly without authorization.
3. Once licensing and contribution terms have been established, prepare the smallest practical change on a separate branch. The pull request should specify the baseline, changed paths, actual evidence, unverified items, and rollback procedure. AI-assisted submissions are held to the same standards for accuracy, sources, and verification.
4. Use the [QA gates](docs/quality-gate.md) to review functional correctness, usability, privacy, and regression risk. Return failed changes for revision. Maintainers determine whether to merge and report the actual status without overstating completion.
5. For abandoned work, unresolved conflicts, or missing verification evidence, record the blocker and ownership for handoff rather than releasing silently. See the [collaboration and mirror workflow](docs/collaboration-mirror.md) and the [handoff template](templates/mirror-handoff.md).

6. Register each task branch's owner, scope, and full base/HEAD SHA. After merge/release, record cleanup or retention reason and review condition using the [branch lifecycle](docs/branch-lifecycle.en.md). Maintainers independently validate the dry-run, and actual deletion requires explicit authorization; retain unknown branches or unique work by default.

7. Use the [shared Skill catalog](docs/skills.en.md) to inventory the current environment read-only and select relevant capabilities or an equivalent manual method. Record version, permissions, actual results and QA evidence in the [task ticket](templates/task-ticket.md). Review and authorize external skills; do not claim uninstalled skills, execute unknown content automatically, or expand permissions.

## Sources and boundaries

- Use material you have the right to contribute. Attribute external material with its author or project, URL, and license where applicable. Do not copy code or text without permission.
- Issues and pull requests must not contain identity information, secrets, private repositories or conversations, restricted material, or other people's private content. Do not disclose secrets in a public thread when reporting a security issue.
- No open-source license has been selected. Public access does not grant permission to reproduce, modify, or redistribute content. Questions and suggestions are welcome; code and documentation contributions and their authorization terms must be clarified by maintainers before acceptance.
