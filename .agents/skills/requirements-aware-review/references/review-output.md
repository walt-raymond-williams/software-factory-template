# Review output

Include these sections. Use a short entry for a section with no findings, and identify unavailable context where it affects the verdict.

1. **Review target and resolved diff** with commit IDs, base and head plus merge base, or the scope of the uncommitted changes.
2. **Work item and project** with the item identifier, selected project, and how they were resolved. State any missing or ambiguous association.
3. **Sources consulted** with the Jira or GitHub item, Confluence pages or IDs, and repository records actually read. Distinguish inaccessible records from consulted sources. Include revisions or dates when available and relevant.
4. **Acceptance-criteria coverage** using the table below. Add one row per criterion. Cite implementation lines, test references, or run results for this revision. Explain what is missing where the evidence falls short.

   | Acceptance criterion | Status | Evidence or gap |
   | --- | --- | --- |
   | Criterion ID or short label | One classification below | File and line, test or run reference, or missing evidence |

5. **Findings** ordered from highest to lowest severity. For each, state the category, impact, and whether it blocks readiness. Cite the affected file and line where possible, and the requirement or evidence that supports the finding. Separate coverage failures, implementation defects or regressions, test evidence gaps, documentation drift, and requirement conflicts.
6. **Test and verification gaps** with the missing check, its affected behavior, and any mismatch between the tested revision and the reviewed diff. Distinguish checks run from tests only inspected.
7. **Documentation drift** with the affected record and the behavior or requirement it conflicts with.
8. **Requirement conflicts or unanswered questions** with competing sources or missing records, their effect on the review, and the decision or input needed.
9. **Overall readiness verdict** with one of the exact values below and a brief reason. The verdict is advisory. Human approval and merge authorization follow the [code-review workflow](../../../../docs/workflows/code-review.md).

## Coverage classifications

- **satisfied** when the available evidence supports the full criterion.
- **partially satisfied** when evidence supports part of the criterion and another part is unmet or lacks evidence.
- **not satisfied** when the implementation is missing the required behavior or the evidence contradicts it.
- **not verifiable** when available evidence is insufficient to establish whether the criterion is met.

## Readiness verdicts

- **ready** when evidence supports the applicable criteria and required checks, with no outstanding limitations or blockers.
- **ready with non-blocking limitations** when outstanding limitations do not prevent verifying required behavior or meeting review gates. Name the limitations.
- **not ready** when evidence establishes a blocking defect, failed required check, missing required verification, or unresolved conflict affecting implementation.
- **unable to determine because required context is unavailable** when a missing diff, work item, authoritative record, or other essential context prevents a decision and available evidence establishes no blocker.
