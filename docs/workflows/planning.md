# Planning workflow

Use this when prioritizing an outcome or breaking it into work that can be assigned. Start with the [roadmap](../../ROADMAP.md), accepted [requirements](../REQUIREMENTS.md), relevant [use cases](../USE_CASES.md), existing implementation, and live GitHub issues.

1. Describe the outcome and where it belongs on the roadmap. Check for existing work and note prerequisites, constraints, and user or owner decisions.
2. Split the outcome into issues that can each be implemented and verified in one focused pass. Use an epic issue to group the work when the outcome needs several dependent tickets.
3. Make the dependency order explicit. For an unresolved choice that determines later scope, create a decision or discovery ticket and link it as a dependency. Record the resulting rationale using the [decision record](../templates/decision.md).
4. Turn actionable slices into [GitHub issues](issues.md). For each, specify scope, acceptance criteria, dependencies, target branch, and any required owner sign-off. Describe the verification scenarios using the application's setup, the actions to take, and the expected results. Identify the automated tests to add or update. Link the issue from the roadmap entry. See the [testing workflow](testing.md).

For broad work, name the integration branch in the epic and child issues. Make the final review and any release or cutover checks visible on the epic or a dedicated issue.

When the outcome includes a production release, name the release owner and link the project's deployment, verification, and rollback procedures from the epic or release issue.
