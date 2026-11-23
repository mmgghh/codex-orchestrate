# Codex Orchestrate

A Codex skill for turning a goal into a staged plan and picking it up again in another session. Adapted from [Claude Orchestrate](https://github.com/mmgghh/claude-orchestrate).

## Install from GitHub

Paste this into Codex:

```text
$skill-installer Install the skill from https://github.com/mmgghh/codex-orchestrate using repository path "." and install name "codex-orchestrate".
```

The installer needs read access to the GitHub repository. Once installed, you can use the skill in any project.

## Run a project

In a new session in the project where you want work done, try:

```text
$codex-orchestrate migrate our CLI configuration format and preserve existing configs
```

Review the draft, then reply `approve` for one stage per invocation or `approve auto` to continue until completion or a blocker. To resume, give Codex the saved plan:

```text
$codex-orchestrate docs/orchestrate/plan.md
```

The checklist and progress log stay in the target project. Stage summaries include the checks performed. Fresh-session reminders appear at manual checkpoints.

Both modes use Astra/high for planning, calculations and difficult decisions, Sol/medium for bounded implementation, and Luna/low for routine searches, mechanical edits and known checks. Auto mode can give a whole routine stage to Luna. Your session keeps its selected model. If you start from a different model, the skill requests an Astra/high planner when delegation is available.
