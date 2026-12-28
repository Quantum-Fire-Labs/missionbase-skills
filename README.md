# Missionbase Skills

Canonical, user-agnostic agent skills for [Missionbase](https://dash.missionbase.app).

Compatible with **Claude Code**, **OpenAI Codex**, **Antigravity CLI (`agy`)**, and any coding agent that
supports the standard `SKILL.md` format.

## Included Skills

| Skill | Purpose | Required? |
| --- | --- | --- |
| [`missionbase-onboard`](skills/missionbase-onboard/SKILL.md) | One-time setup driven by your coding agent (install CLI & optional runner, authenticate, link `.missionbase/project.json`, run `doctor`). | Recommended for first setup |
| [`missionbase`](skills/missionbase/SKILL.md) | Core workflow for Missionbase tasks, statuses, Questions, task chat, artifacts, and interactive Draft Cards for outbound emails, SMS, and external chat/messaging-platform messages. | Core |
| [`missionbase-lead`](skills/missionbase-lead/SKILL.md) | Autonomous Project Lead workflow for watching projects with `missionbase-runner` (triage, Code Review, heartbeats, follow-ups, relays). | Optional (power users) |

## Quick Install

Install the CLI and runner first:

```sh
curl -fsSL https://dash.missionbase.app/install.sh | sh
```

Download the canonical skills from `https://dash.missionbase.app/skills/`:

```sh
for skill in missionbase-onboard missionbase; do
  mkdir -p "$HOME/.agents/skills/$skill"
  curl -fsSL "https://dash.missionbase.app/skills/$skill/SKILL.md" \
    -o "$HOME/.agents/skills/$skill/SKILL.md"
done
```

For Claude Code (`~/.claude/skills/`), Codex (`~/.codex/skills/`), or Antigravity (`~/.gemini/config/skills/`),
symlink or copy the skill folders into your agent's skills directory.

> **Tip:** The full CLI command reference matching your exact installed version is always embedded in
> `missionbase-agent --skill`.

## License

MIT
