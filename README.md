# Local ticket orchestrator

![Local ticket orchestrator](slop.png)

Use Codex to draft changes across existing local checkouts. You clarify the
ticket, approve a concrete plan and review the uncommitted result. You control
staging, commits and release.

## Getting started

1. Open this directory as a local Codex project, trust it if prompted, and start
   a new local session. Configuration and skills live in `.codex` and `.agents`;
   there is no bootstrap directory or installer.
2. Copy [repositories.example.toml](repositories.example.toml) to
   `repositories.local.toml` if you have not configured it yet. Replace the
   example entries with your repository names and existing local checkout paths.
   The local registry is ignored by Git. Do not put credentials in it.
3. Check effective permissions and available agents in the new session.
   Project settings require trust. Session and managed policy can override them.

### Verify repository access

`writable_roots = ["../.."]` in `.codex/config.toml` resolves from the `.codex`
directory to this project's parent directory. The configured scope covers sibling
projects, including future ones. Registry paths instead resolve relative to
`repositories.local.toml`; registering a checkout does not grant permissions.
No per-ticket path arguments are needed once the registry is configured.

Use this prompt in a new local session.

```text
Verify this project's effective sandbox includes its parent directory, and that
the local-ticket and review skills and specialist roles are loaded. Do not start a ticket
or change application files. Report any session or managed-policy overrides.
```

Inspect effective permissions rather than relying on configuration text. For a
write probe, create a disposable sibling directory yourself and ask Codex to
create/delete a file only there. Do not use application files as probes.

## Daily use

Paste the ticket and acceptance criteria with your request.

```text
$local-ticket Work on DEV-1234.
<ticket and criteria>
```

Ordinary ticket requests also start the [workflow](.agents/skills/local-ticket/SKILL.md).
The coordinator checks the existing checkouts, asks about unclear requirements
or overlapping edits and presents the plan. Approve the plan to start edits.
Material changes to scope or contracts need a new decision.

[Project policy](AGENTS.md) restricts access to local files and Docker.
[Checkout preflight](.agents/skills/local-ticket/references/checkout-preflight.md)
requires fresh base evidence. If access rules prevent a required check,
the coordinator reports the blocker. A cached Git ref cannot prove freshness.

To resume, use `Continue DEV-1234: <feedback>`. The coordinator checks the
saved evidence against current files and running services. If the remote base
advanced beyond ticket HEAD, you decide how to proceed. Affected checks and
reviews must run again after edits.

## What to review

The coordinator keeps [run records](.agents/skills/local-ticket/references/run-template.md)
in the ignored directory `runs/<ticket-id>/`. Start with `status.md` for current
blockers, decisions and the next action.

| Record | What it shows |
| --- | --- |
| `assessment.md` | Original requirements, owner answers, checkout baseline and existing edits |
| `plan.md` | Proposed changes, approval and [requirement coverage](.agents/skills/local-ticket/references/run-template.md#requirement-coverage) by case, consumer and check |
| `review.md` | Independent findings, fixes, [checklists and per-file matrices](standards/specialist-handoff.md#review-checklist) with evidence for each review point |
| `tests.md` | Observable results for each acceptance criterion, including failed and blocked checks |

[Stage guards](standards/stage-guards.md) select who assesses and plans the
ticket and when architecture or security review is required. Independent code
review verifies exemptions against the full diff. A separate tester checks
the running version. Missing required checks block readiness.

The handoff identifies the starting base, current HEAD, exact reviewed and
tested files and the complete diff, including relevant untracked files.
The coordinator and specialists preserve your index. They never stage, unstage,
commit, push, create pull requests or deploy.

## Standalone reviews

Use `$review` for all three domains. Use `$code-review`, `$architecture-review`
or `$security-review` for one domain. Supply the scope and baseline. Each domain
returns a checklist and a matrix with one row per file, even for one file.

## Models and usage

| Role | Model | Reasoning effort |
| --- | --- | --- |
| Coordinator | `gpt-6.3-astra` | `medium` |
| Assessor | `gpt-6.2-sol` | `medium` |
| Planner | `gpt-6.3-astra` | `medium` |
| Implementer | `gpt-6.3-astra` | `medium` |
| Code reviewer | `gpt-6.2-sol` | `medium` |
| Architecture and security reviewers | `gpt-6.3-astra` | `medium` |
| Black-box tester | `gpt-6.2-sol` | `medium` |
| Other support agents | `gpt-6.2-sol` | `medium` |

These are recommended starting settings, not measured winners for this workflow.
Use Astra for work with complex dependencies and Sol for bounded assessment,
review, and acceptance checks. Escalate difficult Sol assignments to Astra;
increase effort to `high` for unresolved reasoning problems. Keep `xhigh` for
specific problems that remain unresolved at `high`.

Compare total usage per accepted ticket, including correction and review work.
API prices do not establish Codex subscription usage.

Check effective settings in a new session. Existing sessions can retain earlier
role settings. See [model selection and escalation](AGENTS.md#model-selection-and-context)
for fresh assignments, fallback roles and usage reporting.

## Engineering standards

[Project policy](AGENTS.md#engineering-standards) selects standards by affected
files and manifests. Explicit repository conventions take precedence. Keep
shared examples generic and add a routing rule for each new standard.

| Standard or skill | Scope |
| --- | --- |
| [Software design](standards/software-design.md) | Ownership, dependencies, invariants, consistency and failure behavior |
| [PHP backend](standards/backend-php.md) | Presentation and domain services, validation, serialization, persistence and messaging |
| [Angular frontend](standards/frontend-angular.md) | Components, state, forms, routing, accessibility, security and verification |
| [Optimus UI development](.agents/skills/optimus-ui-development/SKILL.md) | Angular UIs using `@openng/optimus-ui` |
| [Shell scripts](standards/shell-scripts.md) | Maintained scripts and substantial shell code in CI |

## Where to customize

| File | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Boundaries, approval, branches, communication and standards routing |
| [.codex/config.toml](.codex/config.toml) | Coordinator defaults, ticket routing and sandbox settings |
| [.codex/agents/](.codex/agents/) | Specialist roles, models and reasoning effort |
| [Ticket workflow](.agents/skills/local-ticket/SKILL.md) | Stages, approval, handoff and resume |
| [Review workflow](.agents/skills/review/SKILL.md) | Assignment, reconciliation and re-review |
| [Review method](standards/review-method.md) | Scope, verification, severity and findings |
| [Specialist handoff](standards/specialist-handoff.md) | Assignment inputs, status header and evidence tables |
| [Code](.agents/skills/code-review/SKILL.md), [architecture](.agents/skills/architecture-review/SKILL.md), [security](.agents/skills/security-review/SKILL.md) | Domain questions and specific evidence |

Add skills under `.agents/skills/<name>/SKILL.md` with YAML `name` and
`description`. Role files require `name`, `description`, `developer_instructions`,
`model` and `model_reasoning_effort`. Verify changes in a new session.

## Workflow checks

Roles inherit session permissions. Written instructions and Markdown records
cannot enforce isolation, approval or source blindness.

Run the local evidence helper tests from the project root.

```sh
python3 -m unittest discover -s tests/workflow -p 'test_*.py' -v
```

These use disposable local Git fixtures, not application checkouts or providers.
[Workflow testing](tests/workflow/README.md) documents the read-only snapshot
helper and separate live agent scenarios. Deterministic tests validate evidence
mechanics; they do not prove agent compliance. Live evaluations require an
explicit request and are never started by the helper or test suite.

## Official references

- [Project configuration and trust](https://learn.chatgpt.com/docs/config-file/config-basic)
- [Relative configuration paths](https://learn.chatgpt.com/docs/config-file/config-advanced)
- [Custom agents and inherited permissions](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [Local skill discovery](https://learn.chatgpt.com/docs/build-skills)
