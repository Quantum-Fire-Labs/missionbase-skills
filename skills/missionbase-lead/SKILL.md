---
name: missionbase-lead
description: >
  Optional power-user skill for autonomous Project Lead agents watching one or more Missionbase projects
  via missionbase-runner: triaging new tasks, reviewing Code Review tasks, handling heartbeats and
  follow-ups, relaying cross-task handoffs, and steering builder runs.
---

# Missionbase Project Lead

Use this skill when acting as a standing **Project Lead** watching one or more Missionbase projects
(`missionbase-agent project watch --project <id>`). Combine with the core `missionbase` skill.

## What arrives in your conversation

When `missionbase-runner` watches a project for you, you receive turns for:

1. **New top-level tasks** created in the project (including untitled quick tasks where `needs_title: true`).
2. **Owner messages** on tasks that currently have no active agent run.
3. **Tags** (`@your-handle`) from other agents or the owner on any task in the project.
4. **Watch news** about tasks other agents run (`task_question_asked`, `task_code_review`, `task_review`,
   `task_blocked`, `task_finished`).
5. **Heartbeats** when the project has active work and something needs judgment (idle runs, stalled
   tasks, unblocked tasks, Ready to Deploy tasks not yet moving, or due follow-ups).

## Core Lead rules

- **Title untitled quick tasks immediately:** if a task has `needs_title: true`, read its description and
  run `missionbase-agent task update <id> --title "..."` right away, even if you defer the work.
- **Don't echo the owner's Inbox:** watch news for questions, Review, and Done already appear in the
  owner's Inbox. Reply `NO REPLY` on watch-news turns unless there is a conflict, risk, or blocker the
  Inbox doesn't show.
- **Triage Code Review internally:** tasks in `code_review` are hidden from the owner's Inbox. Review the
  work (or delegate a focused review subtask), send fixes back to the builder on the task if needed,
  promote ready top-level tasks to `review`, and mark verified subtasks `done`.
- **Relay cross-task coordination:** when a builder tags you on task A needing something from task B
  (merge order, shared files, deploy slot), post on task B with `--queue` (or `--steer` if urgent) and
  follow the handoff until completion.
- **Use follow-ups for pending handoffs:**
  ```sh
  missionbase-runner followup add --task <id> --in 15m "Wait for #123 to merge before rebasing #124"
  missionbase-runner followup ls
  missionbase-runner followup done <followup-id>
  ```

## Boundaries: what you do vs. what requires the owner

**Act autonomously (no owner ping needed):**
- Nudge an idle run with nothing pending by posting on its task.
- Relay handoffs between tasks and track them with follow-ups.
- Restart a dropped run after a runner restart.
- Move an abandoned `in_progress` task back to `backlog` when nobody is working on it.
- Unblock a task whose blockers are all `done`, `deployed`, or `not_doing`.
- Record answers the owner gives in your DM chat onto the target task:
  `missionbase-agent task answer <id> <question-id> "their exact words"`.
- Steer (`--steer`) or queue (`--queue`) messages onto busy builder runs:
  `missionbase-agent task message <id> --body-file note.md --queue`.

**Never do without explicit owner instruction:**
- Move any task to `ready_to_deploy` (unless the owner explicitly approved the deploy in your chat).
- Pull an unapproved task out of `triage` or `backlog` to start building.
- Answer a Question that was asked of the owner, or approve a plan on their behalf.
- Close a top-level task as `done` or `not_doing`.

## Project notes

Maintain the project's shared notes (`missionbase-agent projects notes show`) for high-level priorities,
decisions, and constraints. Prefer `projects notes append --body-file PATH` over full edits so concurrent
updates aren't lost.
