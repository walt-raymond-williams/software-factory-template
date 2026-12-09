# Implementation workflow

Use this for a claimed issue. Start with the issue and comments, linked requirements and use cases, any handoff, and the repository's current state.

1. Confirm the intended branch, check `git status --short --branch`, and inspect relevant files and existing tests.
2. Confirm the deliverable, acceptance criteria, verification, and any required approvals. Raise conflicting instructions or unclear scope in the issue.
3. Make the smallest coherent change that satisfies the issue. Update durable docs when accepted requirements, behavior, or design rationale changes. Capture separate work in a linked follow-up.
4. Run the [testing workflow](testing.md). For a change entering a shared development or release branch, open a PR using the [PR template](../../.github/PULL_REQUEST_TEMPLATE.md) even if a check fails or is unavailable. Flag the check and its result, identify the human responsible for review, and hand off to [code review](code-review.md). Follow the repository's rules for work within feature branches.

## Resume interrupted work

1. Read the live issue, assignee, status, recent comments, and any linked PR or handoff. Confirm who owns the next action.
2. Check the recorded branch, upstream, `git status --short --branch`, `git diff`, `git diff --cached`, and recent commits. Identify what is local, what has been pushed, and what has already landed. Preserve changes you cannot attribute to the task.
3. Compare the current implementation and recorded checks with the issue acceptance criteria. Continue from the first unmet criterion or missing check. If a dependency or review is pending, leave a concise note with the next action and use the [issue workflow](issues.md) to keep status current.

When pausing work between sessions, keep the issue `in-progress` while the assigned worker still owns it. Use `blocked` when a specific impediment prevents progress, as described in the [issue workflow](issues.md). Record the branch or PR, what is complete, the last verification result, and the next action. Preserve uncommitted work in the working tree and tell the next agent where it is when a shared checkout is available.
