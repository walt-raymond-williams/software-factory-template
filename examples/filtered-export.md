# Worked example of a filtered task export

This fictional example follows the [workflow index](../AGENTS.md#workflow-index). Issue numbers, branches, and test results below are illustrative.

## Requirements and use case

**US-001 · Share a status snapshot**

State is accepted. As a project coordinator, I want to export the filtered task list so I can share a snapshot of the tasks that matter to my audience.

Acceptance criteria

1. The export contains exactly the rows matching the active filters, including matches across pages.
2. Export is unavailable when there are no matching rows, and the view explains why.

**UC-001 · Export matching tasks**

The coordinator can view a list of tasks and applies one or more filters. The system updates the list and shows the match count. The coordinator selects **Export**, and the system downloads a CSV containing matching tasks. When the count is zero, the system disables **Export** and shows “No matching tasks to export.”

## Roadmap and issue

Put **Share a filtered task snapshot** in **Now** and link US-001 and UC-001. Split it into two tickets. Ticket #12 reuses the task-list filter for CSV export. Ticket #13 connects the export control and handles the empty state. Use an epic issue if the team needs one place to track the integrated outcome.

| Issue | Initial state | Deliverable and verification |
| --- | --- | --- |
| #12 | `ready` | Export only matching rows across pages. Verify with a fixture containing both matching and excluded rows. |
| #13 | `blocked` by #12 | Wire the **Export** control and explain the no-results state. Verify a download for matching rows and a disabled action when none match. |

A short decision record links US-001 and #12 and explains why the export reuses the existing filtering logic. The decision keeps list and export results consistent as filters evolve.

The issues record two scenarios that a person can follow and the automated tests can check.

1. Load tasks with known IDs, including matching tasks on two pages and at least one nonmatching task. Apply the filter and download the CSV. Verify that the exported IDs are exactly the matching IDs from both pages. Automate this with a fixture test for #12 and cover the download in Playwright for #13.
2. Apply a filter that matches no tasks. Verify that Export is disabled and the view shows “No matching tasks to export.” Automate this with a Playwright test for #13.

## Implementation and recovery

A worker claims #12, changes its label to `in-progress`, and records the branch `issue-12-filtered-export` in a comment. Before editing, the worker refreshes the issue and confirms it is open, `in-progress` is its only status label, and they are the sole assignee with no competing claim. The issue identifies `main` as the intended landing branch. The worker implements the export, keeps #12 `in-progress`, and leaves a handoff when the session ends.

> Export uses the shared filter. The single-page fixture passed. Code and test changes are committed on the task branch. Next, add the across-pages fixture and rerun the export tests.

A second agent reads #12 and that comment, checks the assignee and branch, inspects the working tree and the last commit, and compares the recorded result with the criteria. With ownership confirmed, the agent adds the across-pages fixture test and sees it fail because the export only includes the first page. The agent fixes the export and reruns the fixture and regression suite. #13 stays blocked until #12 lands.

## Verification, review, and close-out

For #12, the recorded fixture test confirms that all matching rows appear across pages, with no excluded rows. The test compares the full set of exported task IDs with the expected set. The worker opens draft PR #21 with `Refs #12`, summarizes the result, and links the CI run. Once the checks pass for the current revision, the worker marks the PR ready for review.

The ticket requires an owner to review the CSV contract. While that approval is pending, #12 stays open with `in-progress` and the PR names the reviewer. The owner checks that the same filter logic drives both views, reviews the test result, and approves the PR. An authorized repository owner merges #21 into `main`, posts the merged PR and verification in #12, removes the status label, and closes the issue. The planner then moves #13 from `blocked` to `ready`.

The #13 worker runs in a container and starts with Playwright tests for a successful download and the zero-results case. At the end of the run budget, the download passes and the zero-results scenario still fails. The worker pushes the partial change and opens draft PR #22 with `Refs #13`. CI keeps the failing check visible and reports the time limit and test output in the run summary. The draft links that run and asks the maintainer for a decision.

> The zero-results test expected Export to be disabled. It is still enabled, although the empty-state message appears. I tried using the current page's row count, which also disables export on an empty page when matching rows exist on other pages. Which API field should the control use for the total matching count across pages?

After the maintainer answers, the worker updates the same draft PR and reruns verification. The worker links the passing CI run, embeds screenshots of the enabled control and the empty state, and marks the PR ready for review.

A human reviewer checks the results and screenshots against UC-001 and approves the PR. An authorized repository owner asks the agent to merge the approved revision of #22 into `main`. The agent records the delegation in the PR, confirms the head commit, target branch, and required checks, and merges. The repository owner closes #13 with the evidence. The planner records delivery in the roadmap update. See [testing](../docs/workflows/testing.md) and [code review](../docs/workflows/code-review.md).
