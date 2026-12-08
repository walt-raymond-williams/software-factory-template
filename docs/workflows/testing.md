# Testing workflow

Use this when planning verification, checking an implementation, or assessing whether the evidence supports closure. Start with the issue criteria, linked scenarios, and the project's usual checks.

1. Match each acceptance criterion to a check. Run applicable tests, builds, or static checks and use manual scenarios for behavior that needs direct observation.
2. Cover meaningful alternate outcomes and regression risks called out in the issue. For documentation changes, check links, examples, and instructions.
3. Record the command or scenario, the result, and any relevant environment detail. Mark deferred checks explicitly and identify the issue or release gate that owns them.
4. Resolve failed required checks or document the blocker in the issue. When a required check is unavailable, keep the issue open until it can run or the designated reviewer accepts equivalent evidence. A check explicitly reserved for cutover stays with that cutover issue.

Put the evidence in the PR or issue so a reviewer can tell what was exercised and what remains.
