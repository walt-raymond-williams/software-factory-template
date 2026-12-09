# Code review workflow

Use this when a change is ready for a second look or a decision to land. Start with the issue, PR or diff, linked project records, and [verification evidence](testing.md).

During the pilot, every change entering a branch that the project uses for shared development or release goes through a pull request, including one-line changes. At least one human reviewer checks the change and its test evidence and approves the PR. An authorized repository owner may merge the approved PR or explicitly delegate the merge to an agent. The owner may also serve as the reviewer. Follow the project's rules for work within feature branches.

1. Check each acceptance criterion against the change. Inspect regressions, scope, tests, and affected docs. Flag specific findings with the behavior at risk and a file reference where possible.
2. Resolve findings and rerun checks affected by revisions. Record the review outcome and any remaining limitations on the PR or issue.
3. Confirm that required checks passed or that a designated human reviewer accepted equivalent evidence for an unavailable check in the PR. Apply the repository's merge rules for that exception. A failed required check blocks the merge. Apply any additional sign-off named in the issue and keep the issue open while checks or approvals are pending.
4. For a delegated merge, record who approved the PR, which owner delegated the merge, and the approved head commit and target branch in the PR or merge commit. Before merging, the agent confirms the PR still matches that commit and target and satisfies the repository's review and verification requirements. If the head commit or target branch changes, get fresh approval and authorization.
5. After landing, use the [issue close-out procedure](issues.md). A verified child issue may close when its change lands on the designated integration branch and its own checks and approvals are satisfied. The epic stays open through integrated review, required cutover checks, and final landing.
