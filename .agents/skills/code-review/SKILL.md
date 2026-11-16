---
name: code-review
description: Review implementation correctness, cognitive complexity, Clean Code, SOLID, KISS, YAGNI, DRY, and test coverage. Use for a focused code review or the code domain of a coordinated review; report findings without editing code or delegating.
---

# Code review

Apply the [shared review method](../../../standards/review-method.md).
For standalone and delegated reviews, return the
[checklist](../../../standards/specialist-handoff.md#review-checklist) and
[per-file matrix](../../../standards/specialist-handoff.md#per-file-review-matrix)
using **What to check** below.

A human should be able to follow inputs, decisions, side effects, and results.
Assess readability independently of runtime correctness. Use Robert C. Martin's
Clean Code and SOLID principles as diagnostic tools, not a demand for more classes.

## Model selection

Use the model and reasoning effort configured for [code_reviewer](../../../.codex/agents/code_reviewer.toml). Follow the [coordinator's model selection and escalation rules](../../../AGENTS.md#model-selection-and-context).

## What to check

| Review point | What to inspect |
| --- | --- |
| Correctness | Trace success and failure paths, validation, optional inputs, and caller-visible outputs, side effects, errors, and state transitions. For refactors compare against the baseline. |
| Resource use | For collection reads and transformations, compare input cardinality, transferred or materialized data, repeated work, and output cardinality. Identify actual bounds and whether growth is justified by the result; distinguish structural growth from measured operational impact. |
| Cognitive complexity | Trace the hardest changed decision path in application code and in tests, where present. Identify the branches, helper calls or shared state a reader must follow. |
| Clean Code | Use a changed method to show whether its name, inputs and visible effects explain its purpose. Apply this to test methods too. |
| SOLID | Check responsibility and reasons to change, scattered edits, substitutability, consumer needs, and dependency direction. Tie proposed interfaces or extractions to a concrete benefit. |
| KISS / YAGNI / DRY | Identify the owner of a repeated rule. Compare new mechanisms with the closest existing implementation or framework default. Explain which requirement or failure justifies any extra logic. |
| State and lifecycle | Trace mutation order, cleanup, retries, concurrency, and partial failure. For UI changes also follow effects, timers, pending work, and changing inputs using the installed framework's semantics. |
| Errors | Trace what callers observe, where failures are logged, and whether causes and diagnostics survive. Check fallbacks and silent success. |
| Tests | Check coverage of decisions, failures, persisted state and observable behavior. Identify what mocks leave unverified. Assess readability and the cost of adding a case under the software design standard. |

## Local decision pass

Start with local decisions, then trace wider failure risks. For every changed
method that makes a business decision, cite its name or lines. In a focused
file review, cover all decision-making methods in scope. Assess correctness
and reading cost separately, even when behavior matches the baseline. Trace
branches, helpers and state. For changed input contracts, compare what each
caller must supply with what each path uses. Report avoidable reading or change
costs even when every call works.

For each changed guard or fallback, trace values from construction through
actual callers. Distinguish states allowed by types from reachable states.
Check each condition against the exception, response or default it produces.
Combined conditions can hide different failures. Verify upstream guarantees
before calling a safeguard redundant.

After the checklist, include this table for changed rejection and fallback
paths. Group equivalent paths. If none changed, say so.

| Location | Assumption and provenance | Outcome |
| --- | --- | --- |
| <file and branch> | <constructor, caller or lifecycle evidence> | <whether the branch and result fit that evidence> |

For each changed test file, trace a representative nontrivial test by name
from distinguishing input through action to expected result. Explain the cost
of adding a similar case. Check whether provider rows supply values or control
test logic. One trace can cover related rows. Keep simple cases brief.

## Ticket guard screening

For tickets, start from the original requirements and owner decisions. Find
cases missing from both the plan and tests. Trace each coverage row to actual
implementation and verification evidence, including exceptions and downstream
effects. A filled table alone cannot establish coverage.

Apply [stage guards](../../../standards/stage-guards.md) to the full ticket diff,
callers, contracts and data paths. Report R-A and R-S as confirmed or challenged
with evidence. Challenge unknown applicability. Send new triggers to the
coordinator for separate review.

## Findings

Use the shared impact scale. A broken core workflow or data corruption can be
critical. A material edge-case regression or maintenance burden can be important.
Explain the specific reading or change task and suggest the smallest useful
improvement, even if tests pass.
