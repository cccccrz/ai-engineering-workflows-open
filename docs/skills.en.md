# Agent Skills: shared project capability catalog

[简体中文](skills.md) | **English**

Agent Skills bundle reusable task methods, supporting information, and optional resources. In the [open format specification](https://agentskills.io/specification), a skill uses `SKILL.md` with `name` and `description` metadata. Scripts, references, and assets are optional. Load progressively: match the short description to the task, read relevant instructions, then consult resources only as needed. Verify actual client support.

## Capabilities, rules, and authorization

The user objective and authorization determine scope; project guidance (such as AGENTS.md) defines shared work rules; a Skill provides a method for a particular task; tool permissions constrain actual operations. A skill declaration, including the experimental `allowed-tools` field, does not grant additional access. Prefer relevant, reviewed capabilities already available. Simple, clear, reversible tasks do not require heavyweight tooling.

Each contributor first inventories their environment's actual capabilities, versions, dependencies, and permissions read-only. Methods may be portable, but supported tools can differ. If a capability is unavailable, do not install or run it automatically. Use an equivalent manual method or approved tooling to satisfy the gate; if that is impossible, record BLOCKED, the limitation, and a fallback. Do not claim a skill was used or a result verified when it was not.

## Project-level selection matrix

The catalog identifies reusable capabilities, not anyone's installed skills. **Required gates concern outcomes; specific tools or skills are optional references.** Pin and verify external references' versions/full SHAs and local availability before use. Their current status here is reference/pending verification, not installed or security-approved.

| Trigger | Required work outcome | Candidate capabilities and public references (version pending) | Non-applicable or fallback |
| --- | --- | --- | --- |
| Ambiguous requirements or conflicting decisions | Resolve scope, decisive constraints, acceptance criteria | Clarification: [Matt Skills / Grill Me](https://github.com/mattpocock/skills); specification template | A simple clear task needs no extended interview |
| Technical design, decomposition, dependencies | Plan, independent tickets, owners, tests | [Spec Kit](https://github.com/github/spec-kit); planning methods from [Superpowers](https://github.com/obra/superpowers) | Small changes do not need a large plan |
| Implement defined behavior | When appropriate, failing test first, minimal implementation, regression (TDD) | Superpowers TDD; existing test tools | Use appropriate validation for exploratory or non-code work |
| Failure or unexpected behavior | Minimal reproduction, root-cause evidence, fix, re-test | Superpowers systematic debugging; Spec Kit bug fixing | A known low-risk issue may be verified directly |
| UI design and review | [Usability criteria](ui-review.md), real multi-width browser/relevant device checks | [Playwright Test Agents](https://playwright.dev/docs/test-agents); design checklist | Non-UI tasks need no browser; report missing devices |
| Code or content review | Independent [QA gates](quality-gate.md), test evidence, reject critical failures | Superpowers review; project tests and human review | Adapt tests to the artifact; author self-testing cannot replace independent QA |
| Stage transition or parallel handoff | [Minimal handoff](../templates/handoff.md): version, decisions, evidence, next steps | Matt Skills handoff; manual handoff template | Record direct results on simple tasks, do not replay full history |
| Release and closeout | Verify actual entry point; [Git branch lifecycle](branch-lifecycle.en.md), SHAs, cleanup or retention record | Superpowers finishing-a-development-branch; manual checklist | No automatic branch deletion; mark non-Git N/A |

## Registry, external review, and version maintenance

Record name, capability category, source URL, license, pinned version/full SHA (unknown = pending), maintainer, trigger and exclusions, inputs/outputs, platform/dependencies, permissions and risks, test evidence, last verification date, and status (reference / pending / approved / blocked / retired). Share the public capability record and expected outcomes, not private configurations, credentials, or personal installation records.

Before using an external skill, inspect the actual source, version, license, SKILL.md, referenced files, scripts, network/write behavior, dependencies, and data risks. Assess in isolation and obtain applicable authorization. Do not execute unknown code automatically, expand permissions, or send private data to external services. Referencing a public project is not approval of all its code or workflows. Avoid duplicate installations and document differences between environments.

Use the [task ticket](../templates/task-ticket.md) to record the selected skill/version or equivalent manual method, reason, inputs/outputs, actual actions/results, tests, independent QA evidence, failures and fallback. Test additions and changes using positive, negative, boundary and safety cases, then independently review before approval. Retain prior versions, rollback procedures, a maintainer and review condition. Evaluate actual quality and reproducibility, not number of installed skills.

Minimal capability record (one entry per capability):

| Name/category | Source/license/pinned version or SHA | Owner | Trigger/exclusions | Input/output | Platform/dependencies/permissions/risks | Tests/last verified/status |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

## Illustrative format (original, documentation only)

```yaml
---
name: verify-task-output
description: Verify a completed task against explicit acceptance criteria; use before claiming delivery.
---
```

The body may define inputs (specification and candidate version), steps (actual entry point and edge-case checks), and outputs (evidence, status, limitations). Review any optional scripts/resources for permissions and dependencies. If verification is impossible, stop and report. This example is not an installed skill.

## Original public references

- [Agent Skills open format](https://agentskills.io/specification) and [overview](https://agentskills.io/home): portable structure and on-demand loading.
- [GitHub Spec Kit](https://github.com/github/spec-kit): specification, planning, implementation and bug assessment.
- [Superpowers](https://github.com/obra/superpowers): testing, debugging, planning, review and branch closeout practices.
- [Matt Skills](https://github.com/mattpocock/skills): clarification and handoff.

These are methodological references, not copied or installed implementations.
