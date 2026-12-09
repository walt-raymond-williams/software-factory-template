# GitHub issue workflow

Use this to create, triage, claim, block, resume, or close an issue. Start with live GitHub state and the linked roadmap, stories, decisions, and task notes. Use the [work item template](../../.github/ISSUE_TEMPLATE/work-item.md) for new work. Maintain current scope and acceptance criteria in the issue description.

| Label | When to use it |
| --- | --- |
| `ready` | Scope and verification are clear, and prerequisites are satisfied. |
| `in-progress` | A worker owns the issue, including during a session pause or while the change awaits review. |
| `blocked` | A specific dependency, decision, or unavailable resource prevents progress. |

1. **Create and triage.** Check for an existing issue, including closed issues if the work has come up before. Link the source story, defect, or decision, and add relevant use cases and dependencies. Apply one status label when known. Leave undecided work unlabeled until it is ready or a blocker is known.
2. **Claim.** Choose the next ready issue by roadmap priority and dependency order. Confirm the issue is still open and marked `ready`, and check its assignees and recent comments. If another worker has claimed it, coordinate with them first. Add the intended worker as an assignee and replace `ready` with `in-progress`. Post a claim comment that identifies the worker, or the work session if workers share a GitHub account. Include the branch when available.

   Refresh the issue before editing. Start only when the issue is open, `in-progress` is its only status label, the worker is the sole assignee, and the comments show no unresolved competing claim. If ownership is disputed, pause work, coordinate in the issue, and repeat these checks once ownership is resolved.
3. **Block or resume.** Use `blocked` as the sole status label when a specific dependency, decision, or unavailable resource prevents progress. Record the blocker, who or what can resolve it, and any work in progress. Once it clears, return the issue to `in-progress` when the assigned worker resumes, or clear the assignment and return it to `ready` for a new claim. During a session pause or while awaiting review, keep `in-progress` and record the next action. For an interruption, follow the [implementation recovery procedure](implementation.md#resume-interrupted-work).
4. **Close.** Confirm the change landed on the intended target and met the [review and verification requirements](code-review.md), including any recorded acceptance of equivalent evidence. For a shared development or release branch, the repository owner who performed or delegated the merge records the close-out. Link the final task notes, when available, and the landed commit or PR. Record final verification and any follow-ups. Clear the status label and close the issue. Update roadmap links if delivery changes the outcome or sequencing.
5. **Reopen or follow up.** Find past work by searching closed issues by feature or outcome. Start with the close-out comment and follow its links to the task notes and landed change. Reopen the issue if the same scope needs more work and record why. Reassess prerequisites and ownership, then apply the triage and claim rules above. For changed scope, create a follow-up issue and link the original.

Use `Refs #N` in PRs when closure will be recorded explicitly after landing. This keeps close-out evidence and status cleanup in the same workflow, including when child issues land on an integration branch.

## Task notes

Use the [task notes template](../templates/handoff.md) to post a consolidated `Task notes` comment when opening the first PR, including a draft, or handing off the work, whichever comes first. A handoff is needed when another worker takes over, a blocker needs someone else's action, or the next session will lack access to the checkout. Record recoverable work, progress, decisions and their rationale, meaningful alternatives or failed attempts, verification, and the next action and owner. Link detailed evidence and versioned decision records when available.

Keep one current summary. Update the comment when the decisions, results, or next action change materially. If the current worker cannot edit the comment, post a complete replacement and link the comment it supersedes. Use the issue's later comments and live state for any newer decisions or changes in ownership.
