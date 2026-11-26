# Planning

Inspect the repository instructions, top-level layout and README briefly. Reflect the goal in one or two lines. Invite constraints and ask only questions that change scope, priorities or hard-to-reverse choices. Give a recommended answer for each. If the user already supplied a complete brief, proceed to the draft. A reply of `go` during intake accepts the proposed defaults.

Save the brief and stages in `docs/orchestrate/YYYY-MM-DD-some-name-plan.md` unless repository instructions or the user specify another location. Use the local creation date and a short lowercase, hyphenated name describing the goal. If the path exists for a different plan, add a numeric suffix to the name before `-plan.md`. Create the parent directory as needed. Preserve the user's constraints and wording where it matters. Use the Astra planner at the effort selected under SKILL.md to write the stages, dependencies and checks. It can ask Luna/low for focused repository facts. Keep the draft at the agreed path and use the same planner tier for substantive revisions.

```markdown
# Plan — <goal>
Status: draft

## Brief
<Goal, constraints, decisions, acceptance criteria and user notes>

## Stage 1 — <working outcome>
Stage check: <command or observable acceptance check>
- [ ] 1.A1 <task> · files: <paths> · check: <command or observable result>
- [ ] 1.B1 <independent task> · files: <paths> · check: <command or observable result>
- [ ] 1.A2 <integration task> · depends on 1.B1 · files: <paths> · check: <command>
```

Size each task for one worker. Use distinct tracks for independent tasks and identify cross-track prerequisites by ID. Record any intended commits or external operations for review.

Show the plan path, stages, tasks, assumptions and unresolved decisions. For long plans, summarize stages with task counts. Offer `approve` for one stage at a time, `approve auto` to continue across stages, or revisions. Wait for the user's decision on this draft before executing it. Incorporate revisions and present the updated plan. Re-read user edits before starting. On approval, set `Status: approved` and add `Mode: manual` or `Mode: auto` beneath it. Start the first unfinished stage.
