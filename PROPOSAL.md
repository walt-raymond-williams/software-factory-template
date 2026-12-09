# Adopt a shared workflow for coding agents

This template grew out of personal software projects, including Sunny Town HQ and MEK RPG. A team can adapt the playbooks and commit them to its own repository, with a short `AGENTS.md` as the starting point. That gives people and coding agents a common set of instructions they can improve through pull requests.

## What to commit

- A short `AGENTS.md` that points people and agents to the right guidance for planning, implementation, verification, and review.
- Playbooks tailored to the repository. They say where work is tracked, what a handoff should capture, which checks to run, and what evidence belongs in a pull request.
- A source registry for the shared review skill. This template uses GitHub Issues and repository Markdown. Adopters can configure the sources their project uses and give the reviewer authorized read access. [Source registry](.agents/review-sources.yaml)
- Instructions for the project’s issue tracker and code host. Use the project’s access rules to spell out what agents may read, what they may update, and which actions need a person’s approval.

## How to maintain it

Update the instructions through ordinary pull requests, alongside changes to the code or checks they describe. Reviewers can see both changes together and look up earlier versions in Git.

When two branches edit the same Markdown, have an agent reconcile routine conflicts and show the result in the PR. If one branch updates a test command and the other clarifies what goes in a handoff, the agent can carry both changes forward and check that the instructions still work together. If the branches disagree about a project rule, such as who can close an issue, the reviewer can settle that question in the same PR.

## Where this came from

**Sunny Town HQ** shows the delivery pattern in use. Several focused issues came together on an integration branch. A dedicated readiness issue recorded runtime checks, and the merged PR carried that evidence alongside passing CI. [Readiness issue #56](https://github.com/walt-raymond-williams/sunny-town-hq/issues/56) · [Merged PR #58](https://github.com/walt-raymond-williams/sunny-town-hq/pull/58)

**MEK RPG** is the game I played most out of the ones I built. Its workflow documents how to pick up development in a fresh session using the live issue, the handoff, and Git history. That recovery procedure carried forward into the template. [MEK RPG workflow](https://github.com/walt-raymond-williams/mek-rpg/blob/6bfed30ae2f568eed8ebb86f9bb0b4b7e2da66e7/docs/current/GITHUB_ISSUE_WORKFLOW.md#autonomous-issue-drain-and-compaction-continuity)

To adopt the template, open a pull request with the project’s version of the instructions and playbooks. Once merged, maintain them in the repository as part of normal development.
