# Review source registry

Read `.agents/review-sources.yaml` for each requirements-aware review. Use the registry on the resolved base branch tip for a branch or PR review, the selected parent for a commit, or `HEAD` for uncommitted changes. Treat registry edits in the diff as proposed configuration. If the base has no registry, use a specific trusted registry supplied by the user or report the gap. See the [fictional registry](../../../../examples/review-sources.example.yaml) for sample mappings.

## Version 1 schema

| Field | Meaning |
| --- | --- |
| `version` | Required integer schema version. This reference describes `1`. |
| `source_precedence` | Required list in the order below. |
| `projects` | Required mapping keyed by stable project identifier. Each entry may configure Jira, Confluence, repository sources, or a combination. |
| `default_project` | Optional key from `projects`. Use only for a keyless review that matches no project path. Set it when the repository has an intentional default. |
| `projects.<id>.match.path_prefixes` | Optional list of repository-relative directory prefixes ending in `/`. Prefixes apply to affected paths, including old and new paths for renames. |
| `projects.<id>.jira` | Optional mapping with `project_key` and optional `site_url`. The exact Jira issue key prefix, such as `EXAMPLE` in `EXAMPLE-42`, is the routing key. The site URL identifies the instance when needed. |
| `projects.<id>.confluence` | Optional mapping with `authoritative_sources` and optional `site_url`. Each source has a `name` and a `url` or quoted `page_id`. Specify `site_url` when using a page ID to identify the instance. |
| `projects.<id>.repository.authoritative_sources` | Optional list of sources with a `name` and a repository-relative `path`. Treat the configured path as an authoritative location. |
| Source `category` and project `notes` | Optional routing hints. Categories may include `requirements`, `architecture`, `interface_contracts`, `testing`, and `operations`. Notes describe applicability in a few words. |

Store identifiers, locations, and routing hints in the registry. Keep requirement text in its authoritative record and credentials in the consuming repository's authorized tooling.

## Select the project

1. Use a registered project the user explicitly identifies. Ask for its mapping if it is unknown, and check for contradictory routing evidence before treating it as authoritative for the entire review.
2. Otherwise, match the Jira work item's exact key prefix to `jira.project_key`. Where the item identifies an instance, exclude entries configured for another site. For a bare key, use the unique matching project's configured site or an unambiguous authorized connection. Ask for the item URL or instance if routing is ambiguous. Evaluate the changed paths against all configured scopes even when there is a Jira match. Use a unique path match to select a project when there is no Jira work item. Unmatched paths, such as shared documentation, do not add a project candidate.
3. Ask which project and scope apply when several projects match, the Jira key and path scopes disagree, or a Jira key has no configured match. For a keyless review with no matching paths, use the explicit `default_project` if present. Otherwise, report that the authoritative project sources could not be resolved. An unreadable registry or unsupported version is also unresolved. Continue with available evidence and identify what the user needs to supply.

## Select and read sources

1. `work_item` supplies the current assignment, accepted scope, and acceptance criteria.
2. `work_item_links` supplies requirements, designs, or contracts linked directly from the item or its scope-changing comments.
3. `project_authoritative_sources` supplies relevant project rules and fills context gaps. Use the ticket wording, affected behavior, source names, categories, and notes to select records. If a landing page is needed, follow only the relevant section or record. Skip unrelated categories and general pages whose applicable detail is already covered by a direct link.
4. `repository_documentation` supplies relevant local context and reveals potential drift.

This order guides retrieval and applicability. If sources that govern the change disagree, cite both, explain the mismatch, and identify the owner decision needed. Treat a rule as superseded only when an authoritative record establishes the change. If governing sources agree and explanatory documentation differs, report the documentation drift. Generic documentation can help explain the code when required context is missing, with that limitation recorded in the verdict.

Use authorized repository tools or MCP connections with read access to the work item's fields, relevant comments and links, and requirement or design records by URL or identifier. Use configured instance information to resolve identifiers. The registry names sources, while the consuming repository or session supplies the connection. If a required record is inaccessible, identify it and request an authorized connection or the relevant excerpt. Report sources only as consulted when their content was actually read.
