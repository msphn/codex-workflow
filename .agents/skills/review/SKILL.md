---
name: review
description: Coordinate independent code review and required architecture/security specialists, then reconcile evidence-backed findings. Use for a general code/change-set/application review; focused review skills can also be invoked independently.
---

# Coordinate a review

The main session coordinates. Apply [project policy](../../../AGENTS.md),
the [review method](../../../standards/review-method.md) and the
[handoff contract](../../../standards/specialist-handoff.md). Use project-local
roles and skills. Each reviewer covers only the assigned domain.

## Default review split

Standalone general reviews cover all three domains. Label focused reviews by
their actual scope. For tickets, always assign independent code review. Apply
[stage guards](../../../standards/stage-guards.md) for architecture and security.
Run all owner-requested domains. An unresolved or challenged exemption requires
the specialist. Record valid exemptions as `not required` with evidence.

| Domain | Role | Skill | Primary responsibility |
| --- | --- | --- | --- |
| Code | `code_reviewer` | [code-review](../code-review/SKILL.md) | Correctness, cognitive complexity, Clean Code, SOLID, KISS, YAGNI, DRY, tests |
| Architecture | `architecture_reviewer` | [architecture-review](../architecture-review/SKILL.md) | Coupling, cohesion, ownership, patterns, clean architecture, cross-boundary behavior |
| Security | `security_reviewer` | [security-review](../security-review/SKILL.md) | Applicable OWASP checks and concrete attack paths |

## Assign

1. Read applicable instructions and standards. Establish the exact file list
   per domain and verify the snapshot under the shared review method. For
   tickets, check preflight, approved scope and the complete ticket diff.
2. Assign a distinct independent reviewer per required domain. Exclude the
   implementer. Start fresh with `fork_turns="none"` where supported. Run in
   parallel or in waves. Keep files stable and coordinate shared service checks.
3. Supply the handoff inputs, orchestrator root, absolute role and skill paths,
   same snapshot, assigned paths, relevant interfaces, ownership and failure
   map and raw test evidence. Include ticket guard decisions for independent
   screening. Keep conclusions and implementation reasoning out of assignments.
4. Record inputs, requested and effective model and effort, context mode and
   substitutions per domain. Disclose inherited context and mark unknowns.
   If a role is unavailable, supply its TOML instructions to a separate generic
   agent. If delegation is unavailable, mark the domain blocked. Do not substitute
   self-review or launch another process to bypass restrictions.

## Reconcile and follow through

Require the handoff status header from every reviewer. Record reviewer,
scope, snapshot, checks, findings and blockers per domain. A missing required
review blocks completion. Verify each claim against the assigned source and
test evidence, even when reviewers agree.

| Evidence | Coordinator check |
| --- | --- |
| [Checklist](../../../standards/specialist-handoff.md#review-checklist) | Each **What to check** point has one row and one result, verbatim and in order. Skips and blockers have specific reasons. |
| [Per-file matrix](../../../standards/specialist-handoff.md#per-file-review-matrix) | Each assigned path appears once. Column names and order match **What to check** exactly. Every cell has a result and evidence. Findings and gaps agree across files and tables. |
| [Code decisions](../code-review/SKILL.md#local-decision-pass) | Every decision-making method in scope has separate correctness and reading evidence. Check rejection and fallback traces and comparisons with existing patterns or defaults. |
| Changed tests | Verify the cited test trace and cost of adding a case for each file. Counts and production code descriptions cannot establish test readability. |
| Ticket scope | Check requirement coverage and reconcile the code reviewer's R-A/R-S screening. Assign newly required reviewers. Record exemptions with evidence. |

Return incomplete, contradictory or unsupported results to the reviewer. Check
the cost of reading or changing the structure even without a finding. If unclear,
ask the same reviewer once about the concrete task and consumers. Leave the
point open until supported. Avoid prescribing fixes, demanding findings or
reopening settled questions.

Route cross-domain issues to the relevant reviewer. Merge duplicates by cause,
preserve domain attribution and resolve conflicts against contracts and
counterevidence. Order by impact and update finding IDs throughout.

Wait for all assigned results before reporting full coverage. Lead with the
requested focus and actionable findings, including improvements. Use the shared
findings format. Include each domain's full checklist and matrix or link large
tables. Report limits, unresolved findings and open decisions. Complete the
stage only when all required domains have current, complete results.

## Fixes and re-review

Review alone does not authorize edits. For approved work, send scoped fixes to
the implementer. Return material scope or contract changes to the owner.

After edits, reassess guards and impact across all three domains. Mark affected
results stale. Require independent re-review of each affected domain. Supply
the new snapshot, delta, findings and revised contracts. Reuse prior reviewers
where appropriate. Reconcile the file list and refresh affected rows after
checking dependent callers, consumers and assumptions.
Retain unaffected results only with reasons their assumptions still hold.

## Non-progress checkpoint

Count each fix followed by independent re-review against the merged finding
ID in `review.md`. Never reset the count when an issue is renamed or rediscovered.
After two failed attempts, require fresh diagnosis or model escalation under
AGENTS.md before a third. Record evidence, the changed approach and the next actor. Evaluate
the threshold against run evidence.

Keep the implementer for ordinary fixes. Stop all edits before reassigning files.
If no new approach has support, report the blocker and ask for the specific
decision needed. Exhausted attempts never resolve or downgrade a finding.
