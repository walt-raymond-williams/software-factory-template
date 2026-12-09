# Implementation workflow

Use this for a claimed issue. Start with the issue and comments, linked requirements and use cases, any shared task notes, and the repository's current state.

1. Confirm the intended branch, check `git status --short --branch`, and inspect relevant files and existing tests.
2. Confirm the deliverable, acceptance criteria, verification, and any required approvals. Raise conflicting instructions or unclear scope in the issue.
3. Make the smallest coherent change that satisfies the issue. Update durable docs when accepted requirements, behavior, or design rationale changes. Capture separate work in a linked follow-up.
4. Follow the [testing workflow](testing.md) as you implement. For a change entering a shared development or release branch, push the task branch and publish or update the [task notes](issues.md#task-notes) when opening the first PR. Use the [PR template](../../.github/PULL_REQUEST_TEMPLATE.md) and keep the PR in draft while validation is pending. When the current PR revision passes its required checks and the verification evidence is recorded, mark it ready and ask the named human reviewer to review it. Route unavailable checks through the [code review workflow](code-review.md).

## Local scratchpad

For an active issue, optionally keep `.scratch/issue-<number>.md` in the checkout. Git ignores this directory. Record the issue and branch, progress, working decisions and their rationale, checks tried, and the next step. Update it in place before a likely context compaction or a pause. When compaction ends and the worker still owns the task in the same checkout, read the scratchpad and check local Git state. Refresh the live issue when ownership, scope, or dependencies need confirmation and before a handoff or close-out. Routine checkpoints stay in the scratchpad.

When opening the first PR or handing off the task, consolidate the useful history into the issue's [task notes](issues.md#task-notes). Once close-out is complete and the shared record has the useful history, the worker may discard the local scratchpad.

## Containerized workers

Run each assigned issue in an isolated container with its own checkout and task branch. Use the project's documented setup and verification commands. Give the worker a project-defined time limit for investigating and fixing failures. Reserve time for the handoff in CI and save the latest scoped changes, task notes, test results, and run details outside the disposable container. If the worker exits or times out, CI can use that saved material to publish the handoff.

## When verification cannot finish

Investigate failing checks and retry fixes within the issue scope and the run budget. Stop and hand off when the budget is exhausted or progress needs a human decision. Keep the issue open and use the [issue workflow](issues.md) to record its status.

1. Push the scoped work in progress and open or update a draft PR. Name the failing or unavailable checks, give the expected and actual results, summarize what you tried, and ask specific questions that the next person can answer. Include the issue, test output, CI run, and the owner of the next action.
2. Report the failure or timeout in the CI run summary. Publish or update the issue's [task notes](issues.md#task-notes) and link the draft PR and CI evidence when available. If the worker exits first, have CI publish the summary from the saved material. If there is no draft PR, link the pushed revision or saved changes if available and state what the next worker can recover.
3. Resume from the same issue and its linked work. Rerun verification and mark the PR ready for human review after validation passes for its current revision.

## Resume interrupted work

1. Read the live issue, assignee, status, recent comments, and current [task notes](issues.md#task-notes). Confirm who owns the next action. Open the linked PR or saved revision. Read the local scratchpad if you have access to the same checkout.
2. Check the recorded branch, upstream, `git status --short --branch`, `git diff`, `git diff --cached`, and recent commits. Identify what is local, what has been pushed, and what has already landed. Preserve changes you cannot attribute to the task.
3. Compare the current implementation and recorded checks with the issue acceptance criteria. Continue from the first unmet criterion or missing check. If a dependency or review is pending, leave a concise note with the next action and use the [issue workflow](issues.md) to keep status current.

When pausing work between sessions, keep the issue `in-progress` while the assigned worker still owns it. Use `blocked` when a specific impediment prevents progress, as described in the [issue workflow](issues.md). Preserve uncommitted work in the working tree if the next session can access that checkout. When the next worker needs a different checkout, hand off with a pushed revision or another accessible saved copy of the scoped changes.
