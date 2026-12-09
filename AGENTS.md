# Agent Instructions

Read the user's request and use the workflow index to choose the next step. Follow the linked Markdown playbooks and the repository's branch and verification rules. The steps work with GitHub's web interface or CLI.

- Use [Requirements](docs/REQUIREMENTS.md) for product intent, [Use Cases](docs/USE_CASES.md) for interaction flows, and [Roadmap](ROADMAP.md) for outcome order. Use the live GitHub issue and its comments for the current assignment, status, and evidence.
- Before editing, check the branch, working tree, issue ownership, and unresolved dependencies. Preserve unrelated changes. Raise conflicts between the issue and accepted requirements with the issue owner before changing scope.
- Work one actionable issue at a time. When picking up interrupted work, use the [resume procedure](docs/workflows/implementation.md#resume-interrupted-work).
- When asked to review a change, assess PR readiness, or decide whether a change can land, use the [requirements-aware review skill](.agents/skills/requirements-aware-review/SKILL.md). Consult [the project source registry](.agents/review-sources.yaml) and follow the [code-review playbook](docs/workflows/code-review.md) for separate human approval and owner merge authorization.
- For changes entering a shared development or release branch, open a PR with verification evidence. Use the [pilot review workflow](docs/workflows/code-review.md) to hand off to a human reviewer and an authorized repository owner.
- Record only durable updates in shared records. Put lasting design rationale in a [decision record](docs/templates/decision.md) and link it from the issue.

## Workflow index

| Request | Workflow |
| --- | --- |
| Define or change what users need | [Requirements](docs/workflows/requirements.md) |
| Describe how a scenario works | [Use cases](docs/workflows/use-cases.md) |
| Prioritize outcomes or break down work | [Planning](docs/workflows/planning.md) |
| Create, triage, claim, block, resume, or close a ticket | [GitHub issues](docs/workflows/issues.md) |
| Pick up or continue a change | [Implementation](docs/workflows/implementation.md) |
| Plan checks or verify a change | [Testing](docs/workflows/testing.md) |
| Review a change or decide whether it can land | [Code review](docs/workflows/code-review.md) |
