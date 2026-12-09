# Testing workflow

Use this when planning verification, checking an implementation, or assessing whether the evidence supports closure. Start with the issue criteria, linked scenarios, and the project's usual checks.

1. Match each acceptance criterion to a check. Run applicable tests, builds, or static checks and use manual scenarios for behavior that needs direct observation.
2. Cover meaningful alternate outcomes and regression risks called out in the issue. For frontend changes, add or update Playwright tests for the affected behavior and capture screenshots of the relevant states. For documentation changes, check links, examples, and instructions.
3. Record the commands or scenarios, results, and relevant environment details. Summarize the results in the PR and link the CI run when available. Embed the relevant screenshots directly in the PR description. Identify the issue or release gate that owns any deferred check.
4. Open or update the PR when a check fails or is unavailable. Flag the exact check, what happened, and the decision or action needed. Keep the issue open and follow the [code review workflow](code-review.md) for merge requirements and equivalent evidence. A check explicitly reserved for cutover stays with that cutover issue.

When the feature-branch workflow uses an issue as the handoff, record the evidence there.
