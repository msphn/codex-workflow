# Review evidence and reporting

For standalone and delegated reviews, reviewers cover only the assigned
domain. Flag cross-domain issues with evidence for the coordinator. Do not
delegate, edit files, change checkouts or service data, or access external
systems. The coordinator handles assignments and fixes.

## Scope and evidence

1. Read applicable repository instructions and standards. Establish requirements,
   scope, acceptance criteria and baseline. For tickets, require preflight evidence
   and verify branch, HEAD and expected edits before reading source. Return missing
   inputs or mismatches to the coordinator. Standalone reviews use the supplied
   scope and baseline.
2. Record branch, HEAD and exact file and contract fingerprints or an equivalent
   snapshot. Inspect the entire in-scope diff, including staged, unstaged and
   relevant untracked files. For tickets, start at the
   [immutable starting base](../.agents/skills/local-ticket/references/checkout-preflight.md#full-ticket-evidence).
   Separate owner and upstream changes from ticket changes.
3. Verify claims in source before recommending changes. Trace actual callers
   and consumers against the original requirements, approved scope and
   applicable ownership and failure map. Separate introduced issues from relevant existing defects.
   Check counterevidence, label assumptions and verify uncertain contracts against
   authoritative documentation available locally. Report gaps.
4. Compare the closest flow for the same rule or data through to its output.
   Name the owner and explain material differences, including duplicated or
   relocated work. When persistent state changes, find other writers and trace
   a sequence through both paths. Compare actual values with those each write
   must preserve or replace. Cite the paths and gaps in the checklist.

## File coverage

Establish the exact file list before review. Include added, modified, deleted,
renamed and untracked files in scope, including tests, fixtures and configuration.
Show both rename paths. For deletions inspect prior behavior and remaining callers.
Qualify ambiguous paths by repository. Keep supporting references separate.

For focused reviews list the requested files. For application-wide reviews map
main workflows and sample ordinary modules and hotspots. State omissions and
limit conclusions to the inspected scope.

Inspect each file against every domain point, then trace interactions. Follow
the [review checklist and matrix contract](specialist-handoff.md#review-checklist).
Reconcile both tables before reporting, including cross-file issues and gaps.

## Verification and permissions

Inspect test assertions. Run permitted local checks and coordinate shared
fixtures. Refer checks requiring writes or service changes to the coordinator.
Report tool failures, exact errors and documented recovery steps under the root
AGENTS.md policy. Continue independent inspection where possible. Keep affected
checks blocked until recovery and rerun.

Reproduce actual framework behavior. Distinguish source inspection, mocks,
isolated fixtures and real integration. Report commands, results, substitutions
and limits. Separate defects from environment and baseline failures. Unit tests
and mocks cannot prove real integration. Review cannot replace acceptance.

## Findings

Number findings locally. The coordinator renumbers merged results.

```text
{number}: {severity} - {title}
Domain: {code | architecture | security; list multiple after reconciliation}

{file:line, evidence, trigger or maintenance burden, affected caller, consequence}

{smallest proportionate recommendation}
```

Use the same impact scale in every domain.

- **critical:** Severe impact on core behavior, data integrity, confidentiality,
  or availability. Blocks release.
- **important:** A material correctness, reliability, security, or maintainability
  problem. Explain why it blocks shipping.
- **improvement:** An optional change with a concrete benefit. Does not block shipping.

For security findings include attacker prerequisites, reachable path, impact
and whether to block shipping. Use the domain field for attribution. Rank by
impact, independent of reviewer identity.

Explain the concrete consequence for behavior, security or maintenance.
Do not downgrade a material reading or change burden because behavior works
or tests pass. Style labels, size limits and lint results alone cannot establish
impact. Keep findings independently actionable and ordered by urgency.
Distinguish uncertainty from confirmed defects. Retract contradicted claims and say when none remain.

## Review result

Use the [handoff header and tables](specialist-handoff.md#result). Identify the
domain, context and limits, exact scope and snapshot, findings, counterevidence,
checks, gaps and owner decisions. Distinguish blocked work from a completed
review with no findings. For an overall assessment, state criteria, strengths
and limits. Do not infer authorship or intent. Only the coordinator reconciles
domains and reports full review completion.
