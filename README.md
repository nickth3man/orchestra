# Orchestra

Orchestra is a reusable agent workflow template for software projects. It gives AI coding agents a disciplined way to research, plan, implement, and review work without losing context between sessions.

The core idea is simple: every meaningful task moves through a four-phase pipeline stored on disk.

```text
Research -> Plan -> Implement -> Review
```

Each phase creates a durable artifact under `.agents/tasks/<task-id>/`, so a fresh agent can resume the project by reading files instead of relying on chat history.

## What You Get

- A root `AGENTS.md` that tells agents how to work in the project.
- A `.agents/AGENTS.md` source-of-truth guide for pipeline mechanics.
- JSON state files for active task tracking.
- Markdown templates for research, plans, implementation trackers, reviews, and decision logs.
- JSON schemas for task and pipeline state.
- A PowerShell validator for pipeline consistency.
- A starter `project-bootstrap` task.

Orchestra is intentionally domain-agnostic. It does not assume a programming language, framework, database, runtime, hosting platform, data directory, or artifact layout.

## Directory Layout

```text
Orchestra/
  AGENTS.md
  README.md
  .agents/
    AGENTS.md
    pipeline-state.json
    schema/
      pipeline-state.schema.json
      state.schema.json
    scripts/
      validate-pipeline.ps1
    templates/
      decisions.md
      findings.md
      plan.md
      review.md
      tasks.md
    tasks/
      project-bootstrap/
        state.json
        1-research/
        2-plan/
        3-implement/
        4-review/
```

## Install In A Project

Copy the contents of `Orchestra/` into the root of a project:

```powershell
Copy-Item -Recurse -Force Orchestra\* C:\path\to\your-project\
```

Then customize:

1. Edit `AGENTS.md` with project-specific rules, tech stack, paths, and non-negotiables.
2. Edit `.agents/pipeline-state.json` and `.agents/tasks/project-bootstrap/state.json` if you want a different first task id or description.
3. Run validation:

```powershell
powershell -ExecutionPolicy Bypass -File .agents/scripts/validate-pipeline.ps1
```

## Daily Workflow

Agents should start every session by reading:

1. `.agents/pipeline-state.json`
2. `.agents/tasks/<active_task>/state.json`
3. Completed phase outputs for the active task
4. Existing output for the current phase
5. `.agents/AGENTS.md`

When phase work is done, the agent writes the required output, marks the phase `ready_for_approval`, and waits for user approval before advancing.

## Phase Outputs

| Phase | Output |
|---|---|
| `1-research` | `.agents/tasks/<task>/1-research/findings.md` |
| `2-plan` | `.agents/tasks/<task>/2-plan/plan.md` |
| `3-implement` | `.agents/tasks/<task>/3-implement/tasks.md` |
| `4-review` | `.agents/tasks/<task>/4-review/review.md` |

Use `.agents/templates/decisions.md` for architecture, dependency, deployment, data model, API, interface, or other long-lived decisions.

## State Rules

- Normal transition: `pending -> in_progress -> ready_for_approval -> completed`
- User approval is required to advance from `ready_for_approval` to `completed`.
- Skipping is exceptional and must be explicitly approved and recorded.
- A task is complete when all phases are terminal and `4-review` is completed.
- `approval_history` is the durable audit trail.

## Validator

Validate pipeline state after editing task state, pipeline state, schemas, templates, or pipeline mechanics:

```powershell
powershell -ExecutionPolicy Bypass -File .agents/scripts/validate-pipeline.ps1
```

The validator checks that tasks, phases, output files, approval metadata, and phase order are internally consistent.

## Design Philosophy

Orchestra is intentionally boring in the best way. It gives agents enough structure to stay aligned while leaving the project free to choose any language, framework, data model, build tool, or deployment path.

The pipeline is especially useful when:

- Work spans multiple sessions.
- Architecture decisions need a paper trail.
- Agents need to avoid drifting into implementation before research and planning are approved.
- Review needs to trace code changes back to an approved plan.
- Multiple future agents need to understand what happened without reading the original conversation.

## Recommended First Prompt

After installing Orchestra, start a new project with:

```text
Read AGENTS.md and all files under .agents. Initialize the project-bootstrap task for this project, then begin the research phase.
```

## License

Use and adapt freely for your own projects.

