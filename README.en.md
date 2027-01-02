# AI Engineering Workflows

[简体中文](README.md) | **English**

A public collection of reusable methods, templates, and educational examples for AI-assisted engineering collaboration. The goal is to improve the quality and reproducibility of real work, not to maximize agent count, prompt length, or quota consumption.

Current version: v0.5 (2027-01-02). We welcome verifiable, reviewable improvements. Examples are generalized and contain no personal data, private project materials, credentials, restricted resources, or customer data. External projects are references only; no third-party code, automatically executed hooks, or dependencies have been added.

## Quick start

1. Define the objective and choose an appropriate task level.
2. Check current facts and the necessary context rather than replaying old history mechanically.
3. Choose the smallest suitable implementation using the [engineering workflow](docs/workflow.md) and [shared Skill catalog](docs/skills.en.md). Select relevant capabilities; specific tools are replaceable, required gates are not.
4. Choose the [Lite or Full spec-driven route](docs/spec-driven-development.md#english-summary); reuse the [task specification](templates/task-spec.md) or [independent task ticket](templates/task-ticket.md) to link requirements, tasks and acceptance evidence.
5. Apply the [independent QA gates](docs/quality-gate.md), checking function and usability separately. Record actual results in the [verification checklist](templates/verification.md) and hand off using the [minimal handoff template](templates/handoff.md).
6. For multiple AI agents or human contributors, follow the [collaboration and mirror workflow](docs/collaboration-mirror.md) to divide, synchronize, and review work. Use the [mirror handoff template](templates/mirror-handoff.md).
7. Close Git tasks using the [branch lifecycle](docs/branch-lifecycle.en.md). Record cleanup or retention reason, owner, and review condition. Branch deletion requires explicit authorization.
8. Review lasting practices through a [retrospective](templates/retro.md) and use evidence to decide whether to update the workflow.

## Contents

The detailed documents and templates below are currently primarily in Chinese.

- [Engineering workflow and context management](docs/workflow.md)
- [Spec-driven delivery and convergence (English summary)](docs/spec-driven-development.md#english-summary)
- [Design and interaction review](docs/ui-review.md)
- [Independent QA gates](docs/quality-gate.md)
- [Lean / Fast / Robust verification loop](docs/verification-loop.md)
- [Multi-agent and multi-person collaboration and mirrors](docs/collaboration-mirror.md)
- [Git branch lifecycle and safe closeout](docs/branch-lifecycle.en.md)
- [Agent Skills: shared capability catalog and selection matrix](docs/skills.en.md)
- [Game design workflow: sustained engagement and player agency](docs/game-design.md)
- [Open-source references](docs/references.md)
- [Task specification](templates/task-spec.md)
- [Independent task ticket](templates/task-ticket.md)
- [Verification checklist](templates/verification.md)
- [Minimal handoff](templates/handoff.md)
- [Mirror handoff](templates/mirror-handoff.md)
- [Retrospective](templates/retro.md)
- [Example: a small knowledge-entry improvement](cases/knowledge-point-pilot.md)
- [Elettronica Atlas: independent QA and multi-agent/human collaboration](cases/elettronica-atlas-collaboration.md): a real public website demonstrates canonical task IDs, isolation of work, quality gates, migration, and post-publication verification.

Maintenance principle: useful practices must be verifiable, measurable, and reversible. This repository contains only general engineering methods and examples. Material brought in from private projects requires independent review and must not carry private history.

## Contributing and usage

See the [English contribution guide](CONTRIBUTING.en.md) or [Chinese original](CONTRIBUTING.md). No open-source license has been selected for this repository. Public access does not grant permission to copy, modify, or redistribute its contents. Do not assume additional rights before licensing is clarified.
