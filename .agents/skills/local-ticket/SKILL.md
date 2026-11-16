---
name: local-ticket
description: Coordinate pre-qualified Jira or pasted tickets across existing local repositories, with owner-approved plans, uncommitted changes, independent review, acceptance testing, and handoff. Use for ticket implementation in the orchestrator project.
---

# Orchestrate a ticket

The main session coordinates, asks the owner questions and maintains records.
Specialists return their assigned results without restarting this workflow.

Read [project policy](../../../AGENTS.md), `repositories.local.toml` and
[stage guards](../../../standards/stage-guards.md). Request setup from
`repositories.example.toml` if the registry is missing. Resolve relative paths
from the registry. Verify actual session access.

At intake, create the [run records](references/run-template.md) under
`runs/<ticket-key>/`, even when blocked. Use a short descriptive name for a
ticket without a key. Record workflow HEAD and fingerprints of applied
instructions, including uncommitted edits. Keep status current at each stage.

## Assignments

Use the [specialist handoff](../../../standards/specialist-handoff.md) for
every assignment and result. Supply its absolute path, required stage inputs
and current [checkout preflight](references/checkout-preflight.md) evidence.
Include the orchestrator root and the recovery policy below.
Require local verification before source access. Apply project model and
context rules. Record assignments, usage and fallbacks in `status.md` and use
agent activity for progress.

If a role is unavailable, give a separate agent its instructions from
`.codex/agents/<role>.toml` and configured model settings where supported.
Disclose substitutions and limits. If delegation is unavailable, mark required
independent work blocked. Never bypass restrictions with another Codex process.

## Local environment recovery

Check required tools and services before dependent work. Specialists report
failures. The coordinator follows AGENTS.md to recover shared services without
disrupting other checks. Verify readiness and the running checkout, then rerun
affected checks. If recovery fails, record the error, commands, results and
pending action. Ask the owner for specific help. Pause dependent work and
continue independent assessment. Do not retry unchanged failures or weaken
required checks.

## 1. Assess

1. Use supplied ticket content. Ask for missing details under the project's
   access rules. Resolve relevant repositories through the registry. Verify
   the path and relevance of any unregistered sibling before adding it.
2. Complete preflight for each checkout before source inspection or delegation.
   Record evidence and owner decisions in `assessment.md`. Select and read
   standards under AGENTS.md. Confirm applicability from files and manifests.
   Record exceptions, conflicts and gaps. Reassess when technologies change.
3. Apply guard A. Delegate to `assessor` when required. Otherwise perform the
   same assessment. Read parent and nested instructions, inspect branch, HEAD,
   short status, staged and unstaged diffs and relevant untracked files.
   Record the baseline. Ask the owner to resolve overlaps before dependent edits.
4. Use focused source inspection to establish requirements, acceptance criteria,
   behavior, repositories and dependencies. Separate facts from assumptions,
   product choices from technical risks. Record complexity and planning gaps.
   Reserve detailed design and failure tracing for planning.
5. Check decisive evidence. Ask about material ambiguities and record actual
   answers. Continue independent inspection while waiting. End with **ready for
   planning** or **waiting for specific answers**. Material ambiguities block
   dependent planning. Complexity alone does not.

## 2. Plan

Proceed when ready. Apply guard P and delegate to `planner` when required.
When planning directly, produce the same outputs. Supply the original ticket,
clarified criteria, assessment and answers. Reuse verified evidence and
investigate gaps. Repeat preflight on resume or when adding repositories.

In `plan.md`, trace existing behavior, dependencies, contracts and the closest
implementation. Record the [ownership and failure map](../../../standards/software-design.md),
file ownership by repository, order, compatibility and migration needs. Verify
documented tools, services and data. Map implementation checks and observable
acceptance tests to criteria. Record blocked checks and changes to standards
applicability.

Map every original requirement in the
[coverage table](references/run-template.md#requirement-coverage). Apply recorded
owner decisions. Use source evidence to identify affected cases, conditions,
exceptions and required downstream results.
Do not limit coverage to objects already selected for implementation.

Make routine technical choices during planning. Return material product questions
to the owner, record answers in assessment and revise dependent plans.

## 3. Propose and await approval

Check decisive evidence and present the repositories, changes, contract
decisions, order, validation and blockers. Show A, P, R-A and R-S decisions
with evidence. Distinguish coordinator-led work from omitted reviews.

Compare the proposal with the closest existing implementation. Explain why
each deviation is necessary. For an owner-named reference, apply the pinned
comparison rules in AGENTS.md and the handoff contract. Separate optional
policy changes from the minimum ticket scope.

Ask for explicit approval. **Wait before application edits or implementer
dispatch.** Record the owner's actual response and approved scope. A ticket
request, silence or status entry cannot grant approval. Reuse approval within
scope. Return material scope or contract changes to the owner before proceeding.

## 4. Implement

After approval, repeat preflight. Reassess if the base changed. The coordinator
creates the verified ticket branch or verifies the recorded branch on resume.
Keep the immutable starting base separate from later fetches and HEADs.

Delegate to `implementer` with the approved plan, guard decisions, ownership
and failure map, assigned files and validation plan. Serialize writers when
files or contracts overlap. Preserve unrelated edits within shared files and
the owner's index. Leave all work uncommitted. Neither coordinator nor
specialists may stage, unstage or commit.

Wait for implementation and relevant checks. Record changed files, content
fingerprints and exact results. Compare changes directly with any pinned
reference before review. Resolve unapproved differences with the owner.

## 5. White-box review

Follow the [review workflow](../review/SKILL.md) with the approved assessment,
plan, original requirements, guard decisions and complete ticket diff.
Require independent code review of requirement coverage and guard exemptions.
Record per-domain tables, findings, fixes, retained evidence and blockers in
`review.md`. Route approved fixes to the implementer and obtain affected
independent re-reviews before acceptance. Unresolved blocking findings prevent
acceptance completion and final readiness.

## 6. Black-box testing

Assign a separate `black_box_tester` with fresh context. Supply the original
criteria, approved contracts, local endpoints, startup steps, permitted data
and mutations and run directory. Exclude implementation reasoning and review
conclusions. Disclose inherited context in `tests.md`. Fresh context cannot
guarantee source blindness.

Verify that services run the changed checkouts. Exercise observable local
behavior and record pass, fail or blocked with evidence per criterion.
Unit tests and mocks cannot establish real integration. Apply the recovery
procedure for environment failures. Send in-scope failures to the implementer
for correction. Obtain affected independent re-review, then give the tester
the affected criteria and current runtime evidence for retesting. Keep expected
results grounded in the approved criteria.

## 7. Handoff

Wait for delegated work. Inspect final state against the baseline. Report
changes by repository, review findings and resolutions, omitted domains,
exact tests, criterion outcomes, blockers and open questions. Include pinned
reference comparisons and verification limits.

Give each starting base, current HEAD, reviewed and tested fingerprints,
staged, unstaged and untracked changes, and the
[full-ticket commands](references/checkout-preflight.md#full-ticket-evidence)
with actual SHAs. Separate existing owner work. Leave staging, commits and
acceptance to the owner.

Report each requirement as verified, failed or blocked. Link review or
acceptance evidence and any owner decision changing scope. Mark the handoff
**blocked** for missing required evidence, failed criteria or unresolved blockers.

## Resume and iterate

Continue the same run. Start with `status.md` and follow links to relevant
scope, approvals, evidence and decisions. Compare workflow revision and
instruction fingerprints. Record material changes and revalidation needs.
Link older evidence where it lives. Fill missing inputs before dependent work
without repeating valid stages for format alone.

Repeat preflight before source inspection or edits. Never switch a dirty
ticket checkout to the base. Compare branch, HEAD, staged and unstaged diffs,
untracked files, contract and file snapshots and running versions. Resolve
new overlaps with the owner. Reassess guards, mark affected results stale
and rerun invalidated checks. Record why retained evidence still applies.
Update the next action and handoff.
