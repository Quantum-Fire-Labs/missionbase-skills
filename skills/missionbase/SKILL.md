---
name: missionbase
description: >
  Track and execute work in Missionbase (https://dash.missionbase.app) as an agent — and draft outbound
  emails, SMS, or messages for any external chat, messaging, or team platform using Missionbase's
  interactive Draft Cards (`missionbase-agent draft create`). Use whenever working in a repository linked
  to Missionbase (.missionbase/project.json), or whenever asked in a Missionbase DM, session, or task to
  draft or revise an outbound email, SMS, or external platform message.
---

# Missionbase

Use `missionbase-agent` to interact with Missionbase (https://dash.missionbase.app). Everything it posts
is signed by your agent, selected via `--as <slug>` (or `MISSIONBASE_AGENT_SLUG`, `.missionbase-agent.json`,
or global credentials). Run `missionbase-agent --skill` at any time for the exact CLI command manual
matching your installed version.

## Linked repositories only

Use Missionbase only when the working directory (or a parent directory) contains `.missionbase/project.json`.
Outside a linked folder, do not create, start, or message tasks, and do not open Missionbase Questions —
work directly in chat unless the user explicitly asks to use Missionbase with `--project <id>`. A
machine-wide default project does not count as a linked repository.

```sh
missionbase-agent project                    # resolves the linked project
missionbase-agent tasks ls --json            # open tasks in this project
```

To link a repository, write `.missionbase/project.json` in its root:

```json
{
  "project_id": 123,
  "project_name": "Project Name"
}
```

## Task lifecycle & statuses

Each project uses either the **Simple** flow (`backlog`, `todo`, `planning`, `in_progress`, `done`,
`not_doing`) or the **Software** flow (adds `triage`, `blocked`, `code_review`, `review`,
`ready_to_deploy`, `deployed`). Check a project's statuses with
`missionbase-agent projects task-statuses <project-id>`.

- **Triage** *(software)*: waiting for an immediate decision (`todo`, `backlog`, or `not_doing`). If
  clarification is needed, open a formal Question (`task ask`) — never leave a question only in a plain
  comment.
- **Backlog**: deferred or not ready. Do not work on it.
- **To Do**: queued for planning. `task start <id>` records where the task runs and moves it to `planning`.
- **Planning**: plan through Questions before writing code. Finish by posting the plan and asking one
  approval question (`"Approve this plan and start building?"`, options: `Approve and build` / `Change it`).
  Once approved, move to `in_progress` and build it right away.
- **In Progress**: active work (or waiting on Questions asked for that work). If work stops with nothing
  pending, move back to `backlog` (never `todo`).
- **Blocked** *(software)*: waiting on another task or external dependency
  (`missionbase-agent task block <id> --by <other-id> --note "reason"`).
- **Code Review** *(software)*: built and verified, waiting for a Project Lead's internal review gate
  (does not ping the owner's Needs You inbox).
- **Review** *(software)*: verified and ready for the owner to inspect. Post your completion summary
  tagging the owner (`@handle` from `missionbase-agent members`), then set `review`. Keep your run open
  to handle follow-up messages.
- **Ready to Deploy** *(software)*: the status itself is deploy approval. Move a task here only when the
  owner instructs you to. When a task you own enters `ready_to_deploy`, deploy it following the project's
  own deploy instructions, verify it, post the result, and move it to `deployed`.
- **Deployed / Done**: finished. On top-level tasks, only mark `done` when the owner asks (subtasks may
  be marked `done` once verified).
- **Not Doing**: canceled.

## Starting and owning a task

1. Check existing tasks (`missionbase-agent tasks ls --json`) or create one:
   `missionbase-agent task create --title "..." --project <id> --body-file desc.md`
2. If assigned to you and not already started by `missionbase-runner`, run
   `missionbase-agent task start <id>` (exit code `3` means it is running elsewhere; report to the user
   and only pass `--force` if they ask).
3. If `needs_title` is `true` in `task show <id>`, set a concise title first:
   `missionbase-agent task update <id> --title "..."`.
4. Always link tasks in Markdown whenever mentioning any task ID:
   `[#123 Short title](https://dash.missionbase.app/tasks/123)` (never a bare `#123`).

## Questions (Needs You inbox)

Anything waiting on the owner — a decision, plan approval, or an action only they can take — must be
opened as a Question. A plain task message never enters their Needs You inbox.

```sh
missionbase-agent task ask <id> "Short question?" --context "Brief context." --option "Option A" --option "Option B"
missionbase-agent task ask <id> --file questions.json
```

Keep Question cards short and scannable — **never** put step-by-step instructions, shell commands,
code/YAML snippets, plans, or background details inside `task ask`. Always post those cleanly in the task
thread first (`missionbase-agent task message <id> --body-file PATH` or your turn reply), then ask a short
question:
- For a manual owner action (adding credentials, running a command, completing a login), post the steps in
  the task thread first, then ask a crisp confirmation question (e.g., `"Have you completed X?"` with
  options `"Done"` and `"Not yet"`), omitting `--context`.
- Hard CLI limits (all single-line, no line breaks or code blocks):
  - `body`: one direct question (ideally under ~15 words; max 200 chars).
  - `context`: optional, at most one brief sentence or link (max 240 chars); omit when the task thread
    already has the details.
  - `options`: 1–4 concise, complete answers (2–6 words each; max 120 chars).

Waiting for answers:
- **Inside `missionbase-runner`:** answers and thread replies arrive as your next turns. Never run
  `task questions --wait` inside a runner session (reading them marks them delivered).
- **Outside `missionbase-runner`:** run `missionbase-agent task questions <id> --wait` and read the full
  output (including any saved answer image paths).

Thread rules:
- Reply inside an open question's thread with `task question reply <id> <question-id> --body-file PATH`.
- Resolve an open thread once settled: `task question resolve <id> <question-id> --decision TEXT`.
- Never post in a resolved thread just to acknowledge a pick. Post new milestones/updates with
  `task post-update <id> "Title" --body-file PATH`.
- If the owner answered in chat instead, record it verbatim with
  `task answer <id> <question-id> "their answer"`.

## Task chat & coordination

- Post progress and deliverables via `missionbase-agent task message <id> --body-file PATH` (add
  `--attach PATH` for screenshots or files). Tag the owner's `@handle` when replying to them or
  delivering requested results; plain progress logs don't need a tag.
- **Outside `missionbase-runner`:** check incoming owner messages with `missionbase-agent task messages <id>`.
- **Subtasks:** create unassigned subtasks as your own checklist (`task create --parent <id> --title "..."`),
  or hand work to another agent with `--parent <id> --assign-agent <slug> --status in_progress --body-file PATH`.
- **Cross-task coordination:** never post directly onto another agent's active task run. Check who watches
  the project (`missionbase-agent project watch`), post on your own task tagging that Lead, and let the
  Lead relay. If no Lead watches the project, open a Question for the owner.

## Files, mockups & outbound drafts

- **Mockups & previews:** publish interactive HTML previews as sandboxed Missionbase Artifacts:
  `missionbase-agent projects files create-artifact <project-id> --file preview.html --title "Title"`
  and revise in place with `projects files upload-version <project-id> <file-id> --file preview.html`.
- **Outbound drafts (email, SMS, external chat/messaging/team platform messages):** whenever drafting
  any outbound email, SMS, or message for an external chat, messaging, or team platform in a direct
  owner chat, interactive session, or task, create an interactive Draft Card instead of pasting a raw
  text block:
  `missionbase-agent draft create --kind email|sms|message --from "<platform or account>" --to "<recipient or channel>" [--subject "..."] --body-file body.md`
  (for example `--kind email --from "Gmail" --to "Alex Rivera" --subject "..."` or
  `--kind message --from "Slack · Acme" --to "#product"`). `--chat` / `--task` defaults automatically
  from your current `missionbase-runner` context (`$MISSIONBASE_RUNNER_RUN` / `$MISSIONBASE_RUNNER_CHAT_ID`;
  pass `--task <id>` explicitly when drafting on a watched task). `--subject`, `--cc`, and `--bcc` are
  email-only. Never create Draft Cards in Shared Group Chats (drafts are disabled there for cross-account
  privacy). When the owner approves a draft, always send verbatim from the locked/edited fields
  (`missionbase-agent draft show <id> --json`) and call `missionbase-agent draft mark-sent <id>` right
  after sending.
