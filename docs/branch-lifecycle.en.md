# Git branch lifecycle

[简体中文](branch-lifecycle.md) | **English**

Maintain traceable task, candidate, release, and rollback references. Clean completed work without losing recoverable contributions.

## Create and register

Assign one implementation owner to each task and use a separate writable branch/worktree. Independent QA checks the approved version, not a shared writable branch. Record the ticket ID, full branch name, owner, scope, baseline ref and full base SHA, current full HEAD SHA, task status, dependencies and pull request, verification time, and next review date or release condition. Update records upon handoff or baseline changes. Do not force-push unknown changes.

Follow the task states in the [collaboration workflow](collaboration-mirror.md#7-状态). Track branch disposition separately: ACTIVE, RETAIN, CLEANUP-CANDIDATE, ARCHIVED (verified recoverable archive), REMOVED (confirmed removed). Branch names or age do not establish status.

## Merge, release, and close

- Submit a reviewable PR, or exact diff/SHA and real test evidence. Independent QA checks the candidate; re-test when its baseline or content changes. The integrator merges only after required authorization and quality gates.
- Verify the actual merge/release, user-facing entry point, and authorized mirror synchronization. Record PR, merge/release SHA, rollback reference, and evidence; release the task lease.
- The completion checklist must record cleanup status. If retention is necessary, record the reason, owner, and review date or release condition. Do not claim removal before read-back verification.

## Retention and archiving

Protect authoritative/default/protected branches, live deployment sources (including GitHub Pages source), current releases, rollback references, active tasks, open PRs, and any branch on which another task or deployment depends. Retain the current verified release and a reasonable rollback window (by default at least the preceding verified release; agree further versions or time according to risk). Use stable tags or verified recoverable snapshots and record their full SHA.

Retain unmerged, unknown, inaccessible, or independently valuable work by default. Names, inactivity, or a closed PR are not proof of safe removal; squash/rebase may change commit IDs, so check equivalent content and recoverability. Before archiving, preserve the exact SHA and a readable and recoverable reference or snapshot including necessary assets/dependencies. Have recovery independently verified; an ARCHIVED label or a SHA alone is not a sufficient backup.

## Cleanup requires approval

Automation may only inventory and produce a read-only dry-run with repository, branch, full HEAD and reasons for retention or proposed cleanup. Maintainers check merge evidence, absence of unpreserved unique work, open PRs or dependencies, protection and deployment-source settings, and rollback requirements, and confirm recoverability. Independent QA validates the classification and evidence. Only a branch satisfying all conditions becomes CLEANUP-CANDIDATE; uncertainty or dispute means retain. Never automatically delete unique work or perform unreviewed bulk cleanup.

Actual deletion requires explicit authorization for the repository and specific branch/HEAD list. Re-read state immediately before execution to confirm unchanged HEAD, protection and dependencies. Stop affected actions on any change or unverifiable state. Verify removal afterward and verify authoritative, deployment and rollback references remain intact; record actor, time, and outcome. Approval to publish, archive or read is not approval to delete. Historical inventories remain read-only; do not use them to trigger retrospective deletion.

## Minimal branch record

| Branch/task | Owner/scope | Base ref/SHA | HEAD SHA | Task/disposition state | PR/merge/release SHA/dependencies | Rollback/archive reference | Verification time/retention reason/review date or condition |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | |

Close out using the [verification checklist](../templates/verification.md). This policy installs no hooks, automatic deletion, or repository permission changes.
