# Agent instructions

## Install request

If a user asks you to install this skill, copy the folder `skills/dating-profile-optimizer/` into your skill library. Do not copy the repo root.

| Agent | Destination |
| --- | --- |
| Grok Bot | `~/agent-data/workflows/dating-profile-optimizer/` |
| Codex, other Agent Skills hosts | `~/.agents/skills/dating-profile-optimizer/` |
| Claude Code | `~/.claude/skills/dating-profile-optimizer/` |

Then tell the user the skill is installed, and that they start it with "help me fix my Tinder or Bumble profile", with screenshots of the current profile if they have one.

## Using this repo directly

If the repo is project context and the user wants help with their Tinder or Bumble profile, follow `SKILL.md`. Answer in the user's language. This repository is public: never commit profile texts, photos, screenshots or personal details to it.

## Maintaining this repo

The root `SKILL.md`, `agents/openai.yaml` and `references/` are the source. The copy in `skills/dating-profile-optimizer/` is generated. Edit the root files, then run `scripts/sync-plugin-skill.sh`. CI fails if the two drift.
