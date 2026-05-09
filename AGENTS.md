# Agents

## Non-Negotiable Rules

- All work must flow through the `.agents/` pipeline. Do not skip phases unless the user explicitly approves the skip and it is recorded as `skipped` in task state.
- Read `.agents/tasks/<active_task>/1-research/findings.md` before making architectural decisions when that file exists.
- Treat `.agents/AGENTS.md` as the source of truth for pipeline mechanics.
- Preserve user changes. Never revert unrelated work unless the user explicitly asks.
- Follow the project-specific rules added to this file after Orchestra is installed.

## Startup Checklist

Every session starts by reading:

1. `.agents/pipeline-state.json` to identify the active task.
2. `.agents/tasks/<active_task>/state.json` to identify the current phase and status.
3. All completed phase outputs, plus any existing output/tracker file for the current phase.
4. `.agents/AGENTS.md` for the current phase instructions.

Never advance a phase until its required output exists and the user has approved moving forward. When a phase output is ready but approval has not been granted, set that phase to `ready_for_approval`.

If the user's request does not belong to the active task, create or switch to the appropriate task under `.agents/tasks/` before editing project files. Preserve unrelated task state, especially phases waiting for approval.

After editing task state, pipeline state, schemas, templates, or pipeline instructions, run the relevant validator from `.agents/scripts/` when it exists.

## Terminology

- **Task**: A top-level unit listed in `.agents/pipeline-state.json`, with its own `state.json` and phase directories.
- **Phase**: One of `1-research`, `2-plan`, `3-implement`, or `4-review` for a task.
- **Subtask**: A numbered implementation work item created during planning and tracked in `3-implement/tasks.md`.

## Phase Order

```text
1-research/findings.md -> 2-plan/plan.md -> 3-implement/tasks.md -> 4-review/review.md
```

## Project Context

Fill this section in for each project.

### Tech Stack

- **Languages**: [project-specific]
- **Frameworks**: [project-specific]
- **Build/Test Tools**: [project-specific]
- **Runtime/Deployment**: [project-specific]

### Key Files

| File | Purpose |
|---|---|
| `.agents/AGENTS.md` | Phase instructions for the pipeline |
| `.agents/tasks/<task>/...` | Task artifacts |

### Conventions

- Source code: [project-specific]
- Tests: [project-specific]
- Generated artifacts: [project-specific]
- Files or directories agents must not edit: [project-specific]

