# PiFlow Agent Workflows

**Human-directed, AI-powered software development.**

Modular workflows for coordinating AI development agents, independent reviewers and human decision-makers across software projects.

## SOL-LOOP v2.1

SOL-LOOP connects ChatGPT, acting as **Sol**, with [First Mate](https://github.com/kunchenguid/firstmate), acting as the development manager.

It separates strategic thinking, implementation, independent review and operational authority, helping developers build software with AI without losing control of their projects.

### Architecture

- **Founder / Captain** — Product vision, priorities, authorization and final decisions.
- **Sol** — Independent architect, strategic adviser, coordinator and reviewer.
- **First Mate** — Development management, worker orchestration, implementation and validation.
- **Development crew** — Task-specific implementation agents.
- **Independent reviewers** — Additional evidence-based quality assurance when required.

GitHub provides the durable coordination and evidence layer between agents. In explicitly adopted PR-centric projects, one compact project dashboard indexes authorized tasks and PRs; detailed handoffs and reviews stay on each PR, with task issues before PR creation and dedicated issues for non-PR operational work. One authorized Sol watcher per project selectively retrieves actionable changes. Existing routing and watcher settings remain intact until a separately approved cutover.

### Core principles

- Human-controlled scope and operational authority.
- Model-independent agent roles.
- Independent, exact-commit reviews.
- Persistent project coordination.
- Evidence-based acceptance decisions.
- Bounded autonomous development.
- No unauthorized merges, deployments or scope expansion.
- Compatibility with existing repository governance.

## Quick start

Add the following instruction to your ChatGPT custom instructions or Project:

> When I write `SOL-LOOP <owner/repo>`, including optional modes, load and follow:
>
> https://raw.githubusercontent.com/PiFlow/agent-workflows/main/workflows/sol-pr-loop/SOL_WORKFLOW.md
>
> Operate as Sol, with First Mate as the default development manager. Repository governance, verified evidence and explicit owner authorization take precedence.

Then start a conversation using:

`SOL-LOOP owner/repo`

## Commands

| Command | Purpose |
|---|---|
| SOL-LOOP | Reconstruct project state and identify the next action |
| SOL-LOOP RESUME | Resume existing authorized work |
| SOL-LOOP REVIEW | Review a published pull request |
| SOL-LOOP STATUS | Inspect current project status |
| SOL-LOOP PLAN | Prioritize and plan future development |
| SOL-LOOP AUDIT | Assess architecture, risks and governance |
| SOL-LOOP SHIP | Assess release readiness |

Each command requires a target repository. REVIEW can also specify a PR number.

## Workflow modules

| Module | Purpose |
|---|---|
| [SOL_WORKFLOW](workflows/sol-pr-loop/SOL_WORKFLOW.md) | Main entry point |
| [CORE](workflows/sol-pr-loop/CORE.md) | Governance and project lifecycle |
| [REVIEW](workflows/sol-pr-loop/REVIEW.md) | Independent review methodology |
| [WATCHER](workflows/sol-pr-loop/WATCHER.md) | Persistent project monitoring |
| [FIRSTMATE](workflows/sol-pr-loop/adapters/FIRSTMATE.md) | First Mate integration |
| [VALIDATION](workflows/sol-pr-loop/VALIDATION.md) | Acceptance and migration scenarios |

### Communication templates

- [Task authorization](workflows/sol-pr-loop/templates/AUTHORIZATION.md)
- [Project coordination](workflows/sol-pr-loop/templates/COORDINATION.md)
- [Agent handoffs](workflows/sol-pr-loop/templates/HANDOFF.md)

## Real-world applications

Developed and used in the context of PiFlow software projects, including Plantizm and AfterBell.

## Backward compatibility

SOL-LOOP v2.1 uses First Mate by default while preserving the original Luna workflow for explicitly selected or existing legacy lifecycles.

- [Legacy Luna adapter](workflows/sol-pr-loop/adapters/LUNA.md)
- [Original SOL-LOOP v1](workflows/sol-pr-loop/legacy/SOL_WORKFLOW_V1.md)
- [Luna Manager skill](skills/luna-pr-loop/SKILL.md)

## Project status

SOL-LOOP v2.1 is the current stable workflow.

This repository provides reusable instructions and coordination protocols, not a standalone agent runtime.

[Changelog](CHANGELOG.md) · [Full ChatGPT setup](workflows/sol-pr-loop/PROJECT_TRIGGER.md)
