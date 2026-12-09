# Implementation workflow

Use this for a claimed issue. Start with the issue and comments, linked requirements and use cases, any handoff, and the repository's current state.

1. Confirm the intended branch, check `git status --short --branch`, and inspect relevant files and existing tests.
2. Confirm the deliverable, acceptance criteria, verification, and any required approvals. Raise conflicting instructions or unclear scope in the issue.
3. Make the smallest coherent change that satisfies the issue. Update durable docs when accepted requirements, behavior, or design rationale changes. Capture separate work in a linked follow-up.
4. Follow the [testing workflow](testing.md) as you implement. For a change entering a shared development or release branch, push the task branch and open or update a PR using the [PR template](../../.github/PULL_REQUEST_TEMPLATE.md). Use a draft while validation is pending. When the current PR revision passes its required checks and the verification evidence is recorded, mark it ready and ask the named human reviewer to review it. Route unavailable checks through the [code review workflow](code-review.md).

## Containerized workers

Run each assigned issue in an isolated container with its own checkout and task branch. Use the project's documented setup and verification commands. Give the worker a project-defined time limit for investigating and fixing failures. Reserve time for the handoff in CI and save the latest scoped changes, test results, and run details outside the disposable container so the handoff can run if the worker exits or times out.

## When verification cannot finish

Investigate failing checks and retry fixes within the issue scope and the run budget. Stop and hand off when the budget is exhausted or progress needs a human decision. Keep the issue open and use the [issue workflow](issues.md) to record its status.

1. Push the scoped work in progress and open or update a draft PR. Name the failing or unavailable checks, give the expected and actual results, summarize what you tried, and ask specific questions that the next person can answer. Include the issue, test output, CI run, and the owner of the next action.
2. Report the same failure or timeout in the CI run summary and link to the draft PR. Have CI publish the handoff after the worker exits so the results remain available when the container is gone. If there is no diff to publish or opening the PR fails, put the handoff in the issue and CI run where available.
3. Resume from the same issue and draft PR. Rerun verification and mark the PR ready for human review after validation passes for its current revision.

## Resume interrupted work

1. Read the live issue, assignee, status, recent comments, and any linked PR or handoff. Confirm who owns the next action.
2. Check the recorded branch, upstream, `git status --short --branch`, `git diff`, `git diff --cached`, and recent commits. Identify what is local, what has been pushed, and what has already landed. Preserve changes you cannot attribute to the task.
3. Compare the current implementation and recorded checks with the issue acceptance criteria. Continue from the first unmet criterion or missing check. If a dependency or review is pending, leave a concise note with the next action and use the [issue workflow](issues.md) to keep status current.

When pausing work between sessions, keep the issue `in-progress` while the assigned worker still owns it. Use `blocked` when a specific impediment prevents progress, as described in the [issue workflow](issues.md). Record the branch or PR, what is complete, the last verification result, and the next action. Preserve uncommitted work in the working tree and tell the next agent where it is when a shared checkout is available.
