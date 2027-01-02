# Git branch lifecycle

[简体中文](branch-lifecycle.md) | **English**

Maintain traceable task, candidate, release, and rollback references. Clean completed work without losing recoverable contributions.

## Create and register

Assign one implementation owner to each task and use a separate writable branch/worktree. Independent QA checks the approved version, not a shared writable branch. Record the ticket ID, full branch name, owner, scope, baseline ref and full base SHA, current full HEAD SHA, task status, dependencies and pull request, verification time, and next review date or release condition. Update records upon handoff or baseline changes. Do not force-push unknown changes.

Follow the task states in the [collaboration workflow](collaboration-mirror.md#7-状态). Track branch disposition separately: ACTIVE, RETAIN, CLEANUP-CANDIDATE, ARCHIVED (verified recoverable archive), REMOVED (confirmed removed). Branch names or age do not establish status.


## Reusable lanes and risk tiers (2027-01-02)

- Small, single-owner, low-risk, verifiable and recoverable repositories may use direct pushes to the authoritative branch with proportional tests and delivery evidence. Large or continuously maintained collaborative projects use a small set of stable lanes: `main`, the actual publication ref (e.g. `publish`), and on-demand `dev/<domain>` branches. Push development to the appropriate lane; large-project main receives PR merges after independent QA, not direct writes or production-only changes treated as Git merges.
- One integration owner and at most one open PR per lane; contributors prepare independent scoped patches/worktrees in parallel. After merging, verify no open PR or unpublished work, and that lane HEAD is reachable from main before fast-forwarding. Prefer merge commits to preserve ancestry; do not force-push or blindly reset divergence. Temporary branches for isolated work or fixes have an owner, deadline and explicit exit conditions.
- Where GitHub supports enforcement, protect the default, publication and domain-lane patterns (e.g. `dev/*`) using active Rulesets that forbid deletion and force pushes without blocking normal authorized updates. Verify scope and real enforcement before the maintainer explicitly authorizes native Automatically delete head branches. This applies to newly merged heads, not existing history. Check temporary heads for recovery and dependencies before merging; retain necessary branches. If protection is unsupported or unverified, use reviewed manual cleanup; do not change plans, migrate repositories or expand access. Verify actual deletion after merging.
- For historical work delivered outside Git, preserve the original changes and actual delivery evidence, classify superseded/completed work and close the original PR appropriately. Never call it a Git merge or replay an already applied database patch. Historical cleanup remains subject to reviewed per-ref dry-runs and explicit authorization.

## Merge, release, and close

- Submit a reviewable PR, or exact diff/SHA and real test evidence. Independent QA checks the candidate; re-test when its baseline or content changes. The integrator merges only after required authorization and quality gates.
- Verify the actual merge/release, user-facing entry point, and authorized mirror synchronization. Record PR, merge/release SHA, rollback reference, and evidence; release the task lease.
- The completion checklist must record cleanup status. If retention is necessary, record the reason, owner, and review date or release condition. Do not claim removal before read-back verification.

## Retention and archiving

Protect authoritative/default/protected branches, live deployment sources (including GitHub Pages source), current releases, rollback references, active tasks, open PRs, and any branch on which another task or deployment depends. Retain the current verified release and a reasonable rollback window (by default at least the preceding verified release; agree further versions or time according to risk). Use stable tags or verified recoverable snapshots and record their full SHA.

Retain unmerged, unknown, inaccessible, or independently valuable work by default. Names, inactivity, or a closed PR are not proof of safe removal; squash/rebase may change commit IDs, so check equivalent content and recoverability. Before archiving, preserve the exact SHA and a readable and recoverable reference or snapshot including necessary assets/dependencies. Have recovery independently verified; an ARCHIVED label or a SHA alone is not a sufficient backup.

## Cleanup requires approval

For historical cleanup, automation may only inventory and produce a read-only dry-run with repository, branch, full HEAD and reasons for retention or proposed cleanup. Maintainers check merge evidence, absence of unpreserved unique work, open PRs or dependencies, protection and deployment-source settings, and rollback requirements, and confirm recoverability. Independent QA validates the classification and evidence. Only a branch satisfying all conditions becomes CLEANUP-CANDIDATE; uncertainty or dispute means retain. Never automatically delete unique work or perform unreviewed bulk cleanup.

Actual deletion requires explicit authorization for the repository and specific branch/HEAD list. Re-read state immediately before execution to confirm unchanged HEAD, protection and dependencies. Stop affected actions on any change or unverifiable state. Verify removal afterward and verify authoritative, deployment and rollback references remain intact; record actor, time, and outcome. Approval to publish, archive or read is not approval to delete. Historical inventories remain read-only; do not use them to trigger retrospective deletion.

## Minimal branch record

| Branch/task | Owner/scope | Base ref/SHA | HEAD SHA | Task/disposition state | PR/merge/release SHA/dependencies | Rollback/archive reference | Verification time/retention reason/review date or condition |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | |

Close out using the [verification checklist](../templates/verification.md). This policy installs no hooks, automatic deletion, or repository permission changes.
