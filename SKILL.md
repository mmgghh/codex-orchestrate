---
name: codex-orchestrate
description: Plan and execute a multi-stage project through reviewable stages, optionally using parallel Codex workers. Use when the user wants staged orchestration or asks to resume an orchestration plan.
---

# Codex Orchestrate

A plan file carries the brief, approval, execution mode and task checklist across sessions. If assigned a single stage as a runner, go directly to **Run a stage**.

## Start or resume

- Given a goal, follow [Planning](references/planning.md).
- Given a plan path, open that plan. If an explicit path is missing, report it.
- With no argument, look for unfinished `docs/orchestrate/plan*.md` files. Resume the sole match, ask which if several match, or ask for a goal if none match.
- On resume, read the brief, status, mode, stage headings, dependencies and open items. Check the latest progress entries for this plan. Inspect the worktree and recorded checks before repeating interrupted work.
- Present a draft for review as described in Planning. A direct request to run an existing checklist without status is sufficient approval. When discovering one without status or receiving an unclear status, confirm before execution. Use manual mode if the mode is absent. For a checklist using task headings and nested steps, preserve its format. Treat a plan without stages as one stage.
- Briefly report mode, next stage, next task and any blocker. If everything is checked, report completion. Honor explicit mode changes and record them in the plan.

## Run a stage

Select the earliest unfinished stage. Run tasks within each track in order and honor explicit dependencies across tracks. Confirm referenced prerequisites exist and are complete before starting dependent work. Serialize tasks with overlapping writes, shared fixtures or dependent checks. Work directly on small edits. For independent substantial tasks use up to three fresh Codex workers within the available delegation limits.

Give each worker the workspace, plan path, task ID, allowed files, relevant constraints and check command. Use a fresh context where supported. Ask it to preserve concurrent edits, leave plan updates and commits to the stage owner, and return changed files, check results, blockers and any handoff in ten lines or fewer. Collect and close finished workers. When delegation is unavailable or restricted, complete the tasks locally within the same stage boundary.

The stage owner verifies changes and check results against the task. On failure, diagnose and try one focused recovery, using a fresh worker when appropriate. If still blocked, leave the task open, record the failing check and report what is needed. Do not repeat external actions with an unknown outcome until their state is verified.

After each verified task, tick its box and append a line with its ID, outcome and check result to `<plan-directory>/progress/<plan-stem>/log.md`. Include details another session needs to resume. When the approved workflow includes commits, commit only the verified task changes and its checkpoint. Preserve unrelated staged and unstaged work, including other edits to the same file. If repository instructions exclude plan artifacts from Git, keep checkpoints local. Verify the combined stage using its acceptance check before advancing. If integration fails, reopen the affected task or add an unchecked repair item and record the blocker.

## Stage boundaries

**Manual mode.** Run one stage, summarize verified work and stop. Give the exact resume invocation, such as `$codex-orchestrate docs/orchestrate/plan.md`, for the current or a fresh Codex session.

**Auto mode.** Assign one fresh runner at a time the skill path, plan path, stage number, and instruction to run only that stage. The runner owns its workers, checkpoints and checks, then returns a short result. It never starts the next stage. If fresh runners are unavailable, disclose that and apply the same checkpoints locally. After each stage, re-read the checklist and verify the acceptance result. Stop for a reported blocker. If a runner returns early without a blocker, reconcile its work and retry the unfinished stage once. Stop if still incomplete. Report completion after the final stage passes.

When a long session needs a context reset, finish or checkpoint the active task first. Provide the plan path and resume invocation. Automatic mode can continue through fresh runners without requiring the user to start new chats.
