---
name: codex-orchestrate
description: Plan and execute a multi-stage project through reviewable stages, optionally using parallel Codex workers. Use when the user wants staged orchestration or asks to resume an orchestration plan.
---

# Codex Orchestrate

A plan file carries the brief, approval, execution mode and task checklist across sessions. If assigned a single stage as a runner, go directly to **Run a stage**.

## Choose the model by task

Apply this routing in both manual and auto mode. Honor explicit user model and effort choices when supported. Before asking about Astra effort, check whether you can select the effort for an Astra worker. If you can, use the effort specified by the user or recorded in the plan. If neither exists, ask whether to use medium or high, wait for the answer, and record it as `Astra effort` when creating or updating the plan. Pass the choice to stage runners and reuse it on resume unless the user changes it. If you cannot select Astra effort, proceed with the closest available capability and report the fallback.

| Work | Model | Reasoning effort |
| --- | --- | --- |
| Write or revise the plan, choose architecture, reason through calculations, diagnose ambiguous failures, review high-impact decisions | `gpt-6.2-astra` | User-selected (medium or high) |
| Implement a bounded change that requires coding judgment, integrate related edits, or interpret nontrivial test failures | `gpt-6.2-sol` | `medium` |
| Locate named callers, extract facts, apply specified mechanical edits, execute known checks, summarize failures | `gpt-6-luna` | `low` |

The main session coordinates and owns approval and acceptance. A skill cannot switch its host model or effort. When the host already uses Astra at the selected effort, do the planning and difficult reasoning there. Otherwise, when the selected Astra configuration is available through delegation, give the worker the brief, relevant constraints and decision to make. Use its plan or verdict.

On each agent spawn, set the actual `model` and `reasoning_effort` arguments from the table. Use a fresh context (`fork_turns: "none"` where supported) and send only the relevant paths, task and acceptance check. Group related routine work into one Luna call. The current owner can perform a single cheap command or checkpoint inline when handing it off would duplicate more context than the work needs. If model selection or delegation is unavailable, use the closest available capability and mention the fallback. Escalate unexpected design choices or ambiguous results to the appropriate tier with the evidence already gathered.

## Start or resume

- Given a goal, follow [Planning](references/planning.md).
- Given a plan path, open that plan. If an explicit path is missing, report it.
- With no argument, look for unfinished plans matching `docs/orchestrate/????-??-??-*-plan.md` or the older `docs/orchestrate/plan*.md` pattern. Resume the sole match, ask which if several match, or ask for a goal if none match.
- On resume, read the brief, status, mode, stage headings, dependencies and open items. Check the latest progress entries for this plan. Inspect the worktree and recorded checks before repeating interrupted work.
- Present a draft for review as described in Planning. A direct request to run an existing checklist without status is sufficient approval. When discovering one without status or receiving an unclear status, confirm before execution. Use manual mode if the mode is absent. For a checklist using task headings and nested steps, preserve its format. Treat a plan without stages as one stage.
- Briefly report mode, next stage, next task and any blocker. Report completion only when every task is checked and every stage has a recorded passing acceptance check. Honor explicit mode changes and record them in the plan.

## Run a stage

Select the earliest stage with unchecked tasks or without a recorded passing acceptance check. If a stage has a recorded pass and unchecked tasks, record that acceptance is pending before starting those tasks. A stage with all tasks checked and no current pass still needs acceptance verification. Before retrying a check that may have external effects, verify the outcome of any previous attempt. Run tasks within each track in order and honor explicit dependencies across tracks. Confirm referenced prerequisites exist and are complete before starting dependent work. Serialize tasks with overlapping writes, shared fixtures or dependent checks. Route work by the table above. Run up to three independent workers within the available delegation limits.

Give each worker the workspace, plan path, task ID, allowed files, relevant constraints and check command. Use a fresh context where supported. Ask it to preserve concurrent edits, leave plan updates and commits to the stage owner, and return changed files, check results, blockers and any handoff in ten lines or fewer. Collect and close finished workers. When delegation is unavailable or restricted, complete the tasks locally within the same stage boundary.

The stage owner verifies changes and check results against the task. On failure, diagnose and try one focused recovery, using a fresh worker when appropriate. If still blocked, leave the task open, record the failing check and report what is needed. Do not repeat external actions with an unknown outcome until their state is verified.

After each verified task, tick its box and create the progress directory as needed and append a line with its ID, outcome and check result to `<plan-directory>/progress/<plan-stem>/log.md`. Include details another session needs to resume. When the approved workflow includes commits, commit only the verified task changes and its checkpoint. Preserve unrelated staged and unstaged work, including other edits to the same file. If repository instructions exclude plan artifacts from Git, keep checkpoints local. Verify the combined stage using its acceptance check and record the stage ID, check and result in the progress log before advancing. Use the latest acceptance result for that stage. If integration fails, reopen the affected task or add an unchecked repair item and record the blocker.

## Stage boundaries

**Manual mode.** Run one stage, summarize verified work and stop. Give the exact resume invocation, such as `$codex-orchestrate docs/orchestrate/2026-11-26-cli-config-migration-plan.md`, for the current or a fresh Codex session.

**Auto mode.** Assign one fresh runner at a time the skill path, plan path, stage number, and instruction to run only that stage. Select the runner by the most demanding work it must do itself. A stage of mechanical edits and known checks can run entirely on Luna/low. The runner handles work at its own tier directly, delegates other tasks by the table when available, and returns checkpoint and check results. If a new decision exceeds its tier and it cannot delegate, it hands the evidence to the coordinator for resolution before advancing. It never starts the next stage. If fresh runners are unavailable, disclose that and apply the same checkpoints locally. After each stage, re-read the checklist and verify the acceptance result. Stop for a reported blocker. If a runner returns early without a blocker, reconcile its work and retry the unfinished stage once. Stop if still incomplete. Report completion after the final stage passes.

When a long session needs a context reset, finish or checkpoint the active task first. Provide the plan path and resume invocation. Automatic mode can continue through fresh runners without requiring the user to start new chats.
