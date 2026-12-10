# Codex Orchestrate: Staged Plans for OpenAI Codex

Codex Orchestrate is an Agent Skill for planning, running, and resuming multi-stage work in OpenAI Codex. Use it for refactors, migrations, or features you want to review in stages. It saves the plan and progress in the repository so a later Codex session can pick up where you left off.

For Claude Code, use [Claude Orchestrate](https://github.com/mmgghh/claude-orchestrate).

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
$codex-orchestrate docs/orchestrate/2026-11-26-cli-config-migration-plan.md
```

New plans use `docs/orchestrate/YYYY-MM-DD-some-name-plan.md`. Each plan has its own log at `docs/orchestrate/progress/<plan-stem>/log.md`. Stage summaries include the checks performed. Fresh-session reminders appear at manual checkpoints.

Both modes ask you to choose medium or high reasoning effort when they can select that effort for an Astra worker and you have yet to specify a choice. The choice is saved with the plan for later stages and resumes. Both modes use Astra for planning, calculations and difficult decisions, Sol/medium for bounded implementation, and Luna/low for routine searches, mechanical edits and known checks. Auto mode can give a whole routine stage to Luna. Your session keeps its selected model. If the requested routing is unavailable, the skill uses the closest available capability.

## Related Codex skills

- [Absolute Mode](https://github.com/mmgghh/absolute-mode) for concise technical replies and status updates.
- [Direct Human Writer](https://github.com/mmgghh/direct-human-writer) for drafting and editing team communication.
- [Pure Output](https://github.com/mmgghh/pure-output) for raw JSON, SQL, CSV, code, and other payload-only replies.
