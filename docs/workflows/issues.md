# GitHub issue workflow

Use this to create, triage, claim, block, resume, or close an issue. Start with live GitHub state and the linked roadmap, stories, decisions, and handoff. Use the [work item template](../../.github/ISSUE_TEMPLATE/work-item.md) for new work.

| Label | When to use it |
| --- | --- |
| `ready` | Scope and verification are clear, and prerequisites are satisfied. |
| `in-progress` | A worker has claimed the issue, including when their change is awaiting review. |
| `blocked` | A specific dependency, decision, or unavailable resource prevents progress. |

1. **Create and triage.** Check for an existing issue. Link the source story, defect, or decision, and add relevant use cases, dependencies, and a handoff if needed. Apply one status label when known. Leave undecided work unlabeled until it is ready or a blocker is known.
2. **Claim.** Choose the next ready issue by roadmap priority and dependency order. Check the assignee and recent comments before claiming it. Assign the worker, replace `ready` with `in-progress`, and record the branch and handoff when applicable. If someone has already claimed the issue, coordinate before editing.
3. **Block or resume.** When work stops, replace the active label with `blocked`. Record the specific blocker, who or what can resolve it, and any work in progress. Once it clears, return the issue to `ready` for a new claim or `in-progress` when the assigned worker resumes. For an interruption, follow the [implementation recovery procedure](implementation.md#resume-interrupted-work).
4. **Close.** Confirm the change landed on the intended target, required checks passed, and applicable approval was recorded. Post the landed commit or PR link, verification results, and any follow-ups. Clear the status label and close the issue. Update roadmap links if delivery changes the outcome or sequencing.

Use `Refs #N` in PRs when closure will be recorded explicitly after landing. This keeps close-out evidence and status cleanup in the same workflow, including when child issues land on an integration branch.
