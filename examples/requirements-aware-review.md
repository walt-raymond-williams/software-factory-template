# Worked example of a requirements-aware branch review

This walkthrough illustrates optional Jira and Confluence support in a fictional repository. It uses the [example registry](review-sources.example.yaml) on `main`. The work items, pages, paths, and test results are invented for the walkthrough.

## Resolve the review

The request is “Review `feature/EXAMPLE-42-filtered-export` against `main`.” The reviewer resolves `main` to `a1b2c3d`, the head to `e4f5a6b`, and their merge base to `b2c3d4e`. The review compares `b2c3d4e` with `e4f5a6b`. The registry comes from `main` at `a1b2c3d`.

The branch names Jira work item `EXAMPLE-42`. Its key prefix and the changed path `src/example/export.ts` both select `example_project`. The issue says to preserve the filter across pages and to return a header-only CSV when the filter has no matches. It calls for CI coverage of both scenarios.

The reviewer consults Jira item `EXAMPLE-42` on `jira.example.invalid` and reads its linked requirement `REQ-17` at `https://confluence.example.invalid/pages/REQ-17`, which defines the across-pages behavior. The issue and direct link establish the filtering behavior. The reviewer also reads Confluence page `1002`, the configured CSV interface contract, because the header is part of that contract. The product requirements index and operations guide are outside this review's retrieval scope. The reviewer inspects the export code, the relevant tests, and the CI results for `e4f5a6b`.

## Report the result

| Acceptance criterion | Status | Evidence or gap |
| --- | --- | --- |
| AC-1. Export exactly the matching rows across all pages. | satisfied | `src/example/export.ts:28` iterates through the filtered pages. `src/example/export.test.ts:19` asserts the exact IDs across two pages and passes in CI for `e4f5a6b`. |
| AC-2. With zero matches, the download contains only the `id,status` header. | not verifiable | `src/example/export.ts:41` writes the header. The available tests exercise a nonempty export, so there is no result for the required empty download scenario. |

**Findings.** Medium, blocking test evidence gap. `src/example/export.test.ts:19` exercises only a nonempty export. Add a CI test for a zero-match download and assert that the header is the only row, as required by `EXAMPLE-42` and page `1002`.

**Test and verification gaps.** CI confirms the across-pages scenario on the reviewed revision. The empty-download assertion still needs coverage.

**Documentation drift.** None observed in the records consulted.

**Requirement conflicts or unanswered questions.** None identified.

**Overall readiness verdict.** **not ready** because the work item requires CI evidence for the empty-download scenario.
