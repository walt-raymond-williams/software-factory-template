# Code review workflow

Use this when a change is ready for a second look or a decision to land. Start with the issue, PR or diff, linked project records, and [verification evidence](testing.md).

1. Check each acceptance criterion against the change. Inspect regressions, scope, tests, and affected docs. Flag specific findings with the behavior at risk and a file reference where possible.
2. Resolve findings and rerun checks affected by revisions. Record the review outcome and any remaining limitations on the PR or issue.
3. Apply the repository's review rules and any owner sign-off named in the issue. Set issue-specific gates during planning, including what needs approval and who approves it. Keep the issue open while a required approval is pending.
4. Get human review before merging broad features into `main`. A verified child issue may close when its change lands on the designated integration branch and its own gates are satisfied. The epic stays open through integrated review, required cutover checks, and final landing.
5. Once the change has landed and the required evidence is recorded, use the [issue close-out procedure](issues.md).
