# PiFlow Agent Workflows

Reusable, project-agnostic independent development governance and coordination.

## SOL-LOOP 2.0
[Stable entry](workflows/sol-pr-loop/SOL_WORKFLOW.md) · [ChatGPT setup](workflows/sol-pr-loop/PROJECT_TRIGGER.md) · [Core](workflows/sol-pr-loop/CORE.md) · [Review](workflows/sol-pr-loop/REVIEW.md) · [Monitoring](workflows/sol-pr-loop/WATCHER.md) · [First Mate adapter](workflows/sol-pr-loop/adapters/FIRSTMATE.md) · [Validation](workflows/sol-pr-loop/VALIDATION.md)

Sol is the independent architecture/review role; First Mate owns native execution. The founder owns scope and operational authority. Project-specific rules stay in target repositories. One designated coordination issue and one authorized watcher per active First Mate project; each task retains its own authorization and exact-HEAD review gates. GitHub comments alone do not wake local agents.

Use `SOL-LOOP PiFlow/ausplant` or `SOL-LOOP RESUME PiFlow/afterbell-teacher-support`. Optional modes: REVIEW (PR number), STATUS, PLAN, AUDIT, SHIP. See stable entry for read-only boundaries and module loading.

## Legacy Luna
[Legacy adapter](workflows/sol-pr-loop/adapters/LUNA.md), [verbatim v1 workflow](workflows/sol-pr-loop/legacy/SOL_WORKFLOW_V1.md) and unchanged [Luna Manager skill](skills/luna-pr-loop/SKILL.md). Only use for explicitly chosen or already authorized Luna lifecycles; never silently migrate existing work.

Install legacy skill:
```bash
mkdir -p ~/.codex/skills/luna-pr-loop
curl -fsSL https://raw.githubusercontent.com/PiFlow/agent-workflows/main/skills/luna-pr-loop/SKILL.md -o ~/.codex/skills/luna-pr-loop/SKILL.md
```
Invoke in Codex with `$luna-pr-loop issue #123` or `$luna-pr-loop`.

[Changelog](CHANGELOG.md)
