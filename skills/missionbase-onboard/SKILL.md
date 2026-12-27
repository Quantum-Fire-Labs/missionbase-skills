---
name: missionbase-onboard
description: >
  One-time Missionbase setup driven by your coding agent: install missionbase-agent and optional
  missionbase-runner, authenticate with an API token, install the Missionbase workflow skill, link the
  current repository to a Missionbase project (.missionbase/project.json), and verify with doctor.
  Use when the user asks to set up, connect, onboard, or link their coding agent or repo to Missionbase.
---

# Missionbase Onboarding

Set up Missionbase (https://dash.missionbase.app) for the user in one guided pass. Work step by step,
confirming before making account-level or background-service changes.

## 1. Install the Missionbase CLI (and optional Runner)

Check what is already installed:

```sh
command -v missionbase-agent missionbase-runner
```

If either is missing, install both from the official SHA-256 verified installer:

```sh
curl -fsSL https://dash.missionbase.app/install.sh | sh
```

Or on macOS / Linux with Homebrew:

```sh
brew install Quantum-Fire-Labs/tap/missionbase
```

Ensure `~/.local/bin` (or the Homebrew bin directory) is on `$PATH`, then verify:

```sh
missionbase-agent version
```

## 2. Authenticate

Ask the user for a Missionbase API key (from **Settings -> API keys** in Missionbase) if they haven't
already provided one. Never print the token back into logs or files outside the credentials file.

```sh
missionbase-agent auth set-token --token "<TOKEN>"
missionbase-agent me --json
```

Credentials are saved to `~/.config/missionbase/credentials` with `0600` permissions.

## 3. Choose or create an Agent

Inspect the user's existing agents:

```sh
missionbase-agent agents ls --json
```

Pick the agent matching this CLI (for example `claude`, `codex`, or `gemini`), or offer to create one:

```sh
missionbase-agent agents create --name "Claude" --slug claude --kind builder
```

Use `--as <slug>` (or set `MISSIONBASE_AGENT_SLUG=<slug>`) when acting as that agent. Never create
per-agent shell wrapper scripts.

## 4. Link the current repository

Check whether the repo is already linked:

```sh
missionbase-agent project
```

If not linked:

1. List accessible projects with `missionbase-agent me --json` (the `projects` array).
2. Ask the user which project matches this repo, or offer to create one:
   `missionbase-agent projects create --name "<Project Name>"`
3. Write `.missionbase/project.json` in the repository root with exactly two keys:

```json
{
  "project_id": 123,
  "project_name": "Project Name"
}
```

4. Verify the link:

```sh
missionbase-agent project
missionbase-agent tasks ls --json
```

Ask the user if they want `.missionbase/project.json` committed so every clone and worktree shares it.

## 5. Install the Missionbase workflow skill

Install the canonical `missionbase` skill (and optionally `missionbase-lead` for autonomous project
watching) into the user's local agent skills directory (e.g. `~/.claude/skills/missionbase/SKILL.md`,
`~/.codex/skills/missionbase/SKILL.md`, or `~/.agents/skills/missionbase/SKILL.md`):

```sh
mkdir -p ~/.agents/skills/missionbase
curl -fsSL https://dash.missionbase.app/skills/missionbase/SKILL.md \
  -o ~/.agents/skills/missionbase/SKILL.md
```

(The full CLI manual is also always built into `missionbase-agent --skill`.)

## 6. Optional: Set up `missionbase-runner` (autonomous tasks & mobile sessions)

Ask the user if they want to run the always-on local daemon (`missionbase-runner`) so they can start
sessions from web/mobile, approve tool permissions from Missionbase Inbox, or run assigned tasks
headlessly.

If yes, run `init` (interactively, or non-interactively with their token and chosen workspace roots):

```sh
missionbase-runner init
# Or non-interactive (for automated/agent-driven setup):
missionbase-runner init --non-interactive --token "<TOKEN>" --roots "~/Projects,~/Code" --mode sessions
```

Then run diagnostics and report the results cleanly:

```sh
missionbase-runner doctor
```

## 7. Verify end-to-end

Confirm that:
- `missionbase-agent project` resolves the linked project.
- `missionbase-agent tasks ls --json` succeeds.
- If `missionbase-runner` was enabled, `missionbase-runner doctor` reports all checks passing and the
  machine appears online in Missionbase (**Settings -> Machines**).

Summarize what was configured in 3–5 concise bullets.
