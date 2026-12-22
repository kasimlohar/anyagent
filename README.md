# bot-system-interview

One interview, one setup, any always-on agent.

This skill interviews you in plain words about the personal agent you want, then hands back a single setup message you paste into OpenClaw, Hermes, Dusk Bot, OpenAI dots, Grok Bot or any other always-on agent. The agent sets itself up from it.

## Why

Every always-on agent calls the same ideas by different names: heartbeat, check-in, cron, routine, MEMORY.md, notes. The setup this skill writes uses one [common glossary](glossary.md), so it isn't tied to any one product. When an agent lacks a feature, the setup says what to use instead.

## How to use it

1. Copy `skills/bot-system-interview/SKILL.md` into your agent's skills folder (for Claude Code: `.claude/skills/bot-system-interview/SKILL.md`).
2. Ask your agent: "Interview me about the bot system I want."
3. Answer the questions. Each one comes with a suggested answer, so "yes to all, except Q3: ..." works.
4. Paste the setup it gives you into the agent you want to run it on.

The agent then reports which pieces it set up, which used a fallback, and which it couldn't set up.

## What the setup covers

Standing instructions, channels, jobs (scheduled tasks, event triggers, wake-up checks), memory rules, connectors, safety (approval gates, read-only mode, credential isolation) and fallbacks.

## Status

v0.1, early. Try it on two different agents and open an issue with what happened.

## License

MIT
