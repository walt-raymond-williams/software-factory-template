# Software Factory Template

A GitHub-based workflow for turning user stories into scoped issues, verified changes, and reviewed releases. People and agents follow the same Markdown playbooks.

## Set up the pilot review rules

Name the branches where the team integrates or releases changes, such as `development` or `main`. Configure those branches to require a pull request, human approval, and the project's required automated checks. Identify the repository owners who can merge approved changes or delegate the merge to an agent. Apply your project's rules to work within feature branches. See the [code review workflow](docs/workflows/code-review.md) for the pilot rules.

## Start a new project

1. Copy the scaffold into your repository and enable GitHub Issues.
2. Open [the agent instructions](AGENTS.md) and follow the [worked example](examples/filtered-export.md) once.
3. Add your first story to [Requirements](docs/REQUIREMENTS.md). Describe a scenario in [Use Cases](docs/USE_CASES.md) when the interaction needs more detail. Put the outcome in [Roadmap](ROADMAP.md).
4. Create the `ready`, `in-progress`, and `blocked` labels in GitHub. Then use the **Work item** issue template to promote a ready slice of the roadmap.

## Adopt the workflow in an existing project

Ask an agent to inspect your repository instructions, planning docs, tracker, and review rules, then propose an adoption map. The map should identify where requirements, use cases, plans, decisions, and execution status already live. It should also identify the shared branches, authorized repository owners, and checks that govern delivery. Review the map, point your existing `AGENTS.md` to the relevant playbooks, and pilot the workflow with one real issue.

Keep authoritative records in their current homes and link to them. Where a team already uses equivalent issue statuses, handoffs, or review rules, map those conventions in the issue and review playbooks.

## Find your starting point

| Record | Use it for |
| --- | --- |
| [Requirements](docs/REQUIREMENTS.md) | Accepted outcomes and criteria that apply across implementation work |
| [Use Cases](docs/USE_CASES.md) | How a person and the system interact in a scenario |
| [Roadmap](ROADMAP.md) | The outcomes the project intends to deliver and their order |
| GitHub Issues | Live execution status, dependencies, ownership, and completion evidence |
| [Decision record](docs/templates/decision.md) | Why a durable project choice was made |
| [Workflow index](AGENTS.md#workflow-index) | The playbook for the request you have now |
