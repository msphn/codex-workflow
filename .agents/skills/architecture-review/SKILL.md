---
name: architecture-review
description: Review coupling, cohesion, responsibility and contract ownership, existing patterns, clean architecture, and cross-component failure behavior. Use for focused architecture review or the architecture domain of a coordinated review; do not edit or delegate.
---

# Architecture review

Apply the [shared review method](../../../standards/review-method.md).
For standalone and delegated reviews, return the
[checklist](../../../standards/specialist-handoff.md#review-checklist) and
[per-file matrix](../../../standards/specialist-handoff.md#per-file-review-matrix)
using **What to check** below.

Read the applicable technology standards and existing code before judging the
structure. Clean architecture is a way to examine responsibilities and dependency
direction, not a mandatory folder hierarchy or a reason to add layers.

## Model selection

Use the model and reasoning effort configured for [architecture_reviewer](../../../.codex/agents/architecture_reviewer.toml). Follow the [coordinator's model selection and escalation rules](../../../AGENTS.md#model-selection-and-context).

## What to check

| Review point | What to inspect |
| --- | --- |
| Cohesion | Identify who owns each rule and the state it protects. Trace scattered rules or combined workflows and name a change that becomes harder. |
| Coupling | Follow imports, callers, listeners, configuration, and shared data. Check cycles, dependency direction, hidden dependencies, and leaked representations. |
| Existing patterns | Compare nearby implementations and repository conventions. Explain where a difference is justified or where following the pattern creates a concrete problem. |
| Clean architecture | Trace business behavior into presentation, transport, persistence, and vendor code. Check that a reusable operation is independent of its caller. Apply stack-specific patterns within their stated scope. |
| Contracts | Trace producers and consumers of APIs, events, and schemas. Check compatibility, version ownership, and representation or serialization changes. |
| Invariant coverage | Use the ownership and failure map from the plan or assessment. Derive one for standalone reviews. Trace all relevant mutation paths, including workers, retries, extensions, and relationship edits. Check the purpose of duplicated state. |
| Consistency and failure | Verify actual transaction and commit boundaries, derived-state invalidation, message snapshots versus reloads, and recovery after partial success. Trace the mechanism behind each delivery or atomicity claim. |
| Verification | Identify which tests exercise the real framework, persistence, or integration boundary behind each guarantee, and where only isolated collaboration was checked. |

## Contract cohesion

Trace which inputs each consumer uses, which identify the work and which
change its meaning. A compatible signature can still tie callers to another
workflow's conventions. Optional fields or branches alone do not justify a
split. Show the coupling it removes or the responsibilities it separates.

When a change moves, replaces or consolidates responsibilities, apply the
[refactor completeness check](references/refactor-completeness.md). Include
its before/after map and direct-call trace in the ownership analysis.

## Findings

Name the responsibility or contract, callers, dependency or state path and
consequence. Data loss or a broken core operation can be critical.
Demonstrated contract fragility or change coupling can be important.
Treat optional restructuring as an improvement.
