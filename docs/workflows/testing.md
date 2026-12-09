# Testing workflow

Use this when planning verification, checking an implementation, or assessing whether the evidence supports closure. Start with the issue criteria, linked scenarios, and the project's usual checks.

1. Write a human-readable verification scenario for each acceptance criterion affected by the change. Specify the app state, permissions or fixtures, actions, and expected results. Use those scenarios to guide both manual checks and automated tests. Cover meaningful alternate outcomes and regression risks.
2. For new or corrected behavior that can be automated, add or update a test first and confirm it fails for the expected reason. Implement the change, rerun the test until it passes, then run the relevant regression suite, builds, and static checks. Include the changed tests with the implementation. Tie any changed test expectation to the accepted behavior. For frontend changes, add or update Playwright tests and capture screenshots of relevant states. For documentation changes, check links, examples, and instructions.
3. Configure CI to run the project's automated suite when a PR opens and whenever its head changes, including for draft PRs. Report which checks passed, failed, or could not run, with links to the run and test output. Require passing checks for the current PR head before merge, subject to the documented [review procedure for an unavailable check](code-review.md).
4. In the PR, link the scenarios and tests that cover the acceptance criteria. Record commands, results, relevant environment details, and any manual verification. Embed relevant screenshots directly in the PR description. Use the [draft handoff procedure](implementation.md#when-verification-cannot-finish) for incomplete validation. A check explicitly reserved for cutover stays with that cutover issue.

When the feature-branch workflow uses an issue as the handoff, record the evidence there.
