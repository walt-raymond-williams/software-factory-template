# Software Factory Template

A GitHub-based workflow for turning user stories into scoped issues, verified changes, and reviewed releases. People and agents follow the same Markdown playbooks.

## Where it came from

This template grew out of personal software projects. Sunny Town HQ used GitHub issues, an integration branch, and a readiness review to bring several pieces of a game feature into one verified pull request. MEK RPG documented how to resume development across sessions by checking the issue, handoff, and branch before choosing the next action. The template brings those practices into a workflow other repositories can adopt. [Sunny Town HQ PR #58](https://github.com/walt-raymond-williams/sunny-town-hq/pull/58) · [MEK RPG recovery workflow](https://github.com/walt-raymond-williams/mek-rpg/blob/6bfed30ae2f568eed8ebb86f9bb0b4b7e2da66e7/docs/current/GITHUB_ISSUE_WORKFLOW.md#autonomous-issue-drain-and-compaction-continuity)

For a shareable case for committing and maintaining the workflow in a team repository, see the [adoption proposal](PROPOSAL.md).

## Set up the pilot review rules

Name the branches where the team integrates or releases changes, such as `development` or `main`. Configure those branches to require a pull request, human approval, and the project's required automated checks. Identify the repository owners who can merge approved changes or delegate the merge to an agent. Apply your project's rules to work within feature branches. See the [code review workflow](docs/workflows/code-review.md) for the pilot rules.

## Start a new project

1. Copy the scaffold into your repository and enable GitHub Issues.
2. Open [the agent instructions](AGENTS.md) and follow the [worked example](examples/filtered-export.md) once.
3. Add your first story to [Requirements](docs/REQUIREMENTS.md). Describe a scenario in [Use Cases](docs/USE_CASES.md) when the interaction needs more detail. Put the outcome in [Roadmap](ROADMAP.md).
4. Create the `ready`, `in-progress`, and `blocked` labels in GitHub. Then use the **Work item** issue template to promote a ready slice of the roadmap.

## Adopt the workflow in an existing project

Ask an agent to inspect your repository instructions, planning docs, tracker, and review rules, then propose an adoption map. The map should identify where requirements, use cases, plans, decisions, and execution status already live. It should also identify the shared branches, authorized repository owners, and checks that govern delivery. Review the map, point `AGENTS.md` to the relevant playbooks, and commit the team’s version through its usual pull request process.

Keep authoritative records in their current homes and link to them. Where a team already uses equivalent issue statuses, handoffs, or review rules, map those conventions in the issue and review playbooks.

This template uses GitHub Issues and requirements stored in the repository. `AGENTS.md` routes reviews to the reusable skill, which looks up requirements through the [source registry](.agents/review-sources.yaml). A consuming repository can configure its own sources and read them through authorized tools or MCP connections. The [example registry](examples/review-sources.example.yaml) and [worked review](examples/requirements-aware-review.md) illustrate an optional Jira and Confluence setup using fictional data.

Maintain the playbooks through normal pull requests. For routine Markdown conflicts, have an agent reconcile both edits, check the links and instructions, and summarize the resolution for review. If the edits disagree on a team rule and the intended rule is unclear, have the reviewer settle it in the PR.

## Find your starting point

Use the [project profile template](docs/templates/project-profile.md) to document the project-specific setup, verification commands, and local data a fresh checkout needs. If an existing guide already covers those details, link it from `AGENTS.md`.

| Record | Use it for |
| --- | --- |
| [Requirements](docs/REQUIREMENTS.md) | Accepted outcomes and criteria that apply across implementation work |
| [Use Cases](docs/USE_CASES.md) | How a person and the system interact in a scenario |
| [Roadmap](ROADMAP.md) | The outcomes the project intends to deliver and their order |
| GitHub Issues | Live execution status, dependencies, ownership, and completion evidence |
| [Decision record](docs/templates/decision.md) | Why a durable project choice was made |
| [Workflow index](AGENTS.md#workflow-index) | The playbook for the request you have now |
