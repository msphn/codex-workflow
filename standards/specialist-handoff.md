# Specialist assignments and results

## Assignment

Supply this file's absolute path and only the inputs needed for the stage.
Use absolute paths and named sections for files. Omit the session transcript
by default.

- Task, role, scope, files, constraints and expected result.
- Original requirements, approved contracts and open decisions. Include actual
  owner approval for implementation.
- Checkout path, branch, HEAD, existing changes and exact snapshot. For tickets,
  include current preflight evidence and the immutable starting base once set.
  For standalone reviews, supply the requested baseline.
- Role, skill and repository instructions, standards and exceptions.
- Evidence locations, available tools and services, permitted tests and mutations.

Require explicit reads and local state verification. Missing or stale essential
inputs block dependent work. Omit unrelated history and keep implementation
reasoning out of independent reviews and acceptance.

### Owner-named reference

Treat matching the reference as an acceptance criterion. Supply its commit,
exact paths and approved differences for implementation, review and follow-ups.

- The implementer starts from the reference and adapts it to the ticket and
  target behavior. Report new material differences for an owner decision first.
- The coordinator compares changed files directly with the pinned reference
  and resolves unapproved differences before review.
- The reviewer independently compares behavior, including apply or deployment
  effects where relevant. Record compared paths, differences and any behavior
  verified only by source inspection.

## Result

Start results with this header, followed by role-specific evidence:

```text
Status: COMPLETE | COMPLETE_WITH_CONCERNS | NEEDS_CONTEXT | BLOCKED
Scope and snapshot: assigned scope; branch/HEAD and relevant file fingerprints
Result: stage outcome, including findings or failed acceptance criteria
Evidence / checks: commands, outcomes, and exact evidence references
Concerns or missing inputs: specific unresolved issues, or none
Next action: concrete action and responsible actor
```

- `COMPLETE`: assigned work finished, with no unresolved concern. It never means
  the entire ticket passed all stages.
- `COMPLETE_WITH_CONCERNS`: assigned investigation/review/testing finished but
  findings, failures, uncertainty, or owner decisions remain. Include their impact.
- `NEEDS_CONTEXT`: required information is missing; name it and who can supply it.
- `BLOCKED`: the stage cannot finish, for example because a required service,
  permission, model, or check is unavailable. State what would unblock it.

Completed reviews or test executions may still have blocking findings or
failures. Missing runtime checks are blocked, never passed. Assessor
results still distinguish ready for planning from waiting for specific answers.

### Review checklist

Every domain returns a **checklist and per-file matrix** for delegated,
standalone and single-file reviews. Use the skill's **What to check** points
verbatim and in order for both tables. Build the matrix first. Return the
Markdown checklist after the status header, one row and one result per point.

| Review point | Result | Evidence or reason |
| --- | --- | --- |
| <exact review point> | <outcome> | <evidence, finding IDs or reason> |

Use full labels in the checklist. The matrix may use the short codes.

| Result | Code | Required evidence |
| --- | --- | --- |
| Checked | C | Inspected behavior and conclusion that no actionable issue was found |
| Found problems | F | Numbered finding IDs and any remaining verification gaps |
| Skipped | S | Specific reason the point does not apply |
| Blocked | B | Missing evidence or unavailable check and its impact |

### Per-file review matrix

Return a Markdown matrix with one row per assigned file and one column per
review point in skill order. Use repository-relative paths. Split large matrices
by file groups with repeated headers. Never combine files in one row.

Give every cell an outcome and evidence, inline or by keyed note. Reuse a note
only where it supports each conclusion. Cite cross-file findings in every
affected row.

The example shows two columns from a code review.

| File | Correctness | Cognitive complexity |
| --- | --- | --- |
| src/Eligibility.php | C E1 | F 1 |
| tests/EligibilityTest.php | C E2 | C E2 |

- E1 - `selectCurrent` ignores cancelled entries and rejects a second current entry.
- E2 - `testSecondCurrentIsRejected` passes two active entries directly and
  asserts rejection without branching on a scenario label.
- 1 - `selectCurrent` splits the definition of current across two nested branches.

Carry every finding and gap into its checklist row. Use **Skipped** only if
no file or interaction needs that check. Missing evidence for an applicable
check means **Blocked**. If the point also has a finding, use **Found problems**
and describe the gap in the same row. Name all blockers in the status header.
A blocked required check keeps the domain **BLOCKED** even with findings.
