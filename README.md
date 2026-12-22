# anyagent

**One setup, any always-on agent.**

[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.2.0-0891b2?style=flat-square)](CHANGELOG.md)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-compatible-7C3AED?style=flat-square)](https://agentskills.io)

Skills for setting up always-on personal agents, built around one [common glossary](glossary.md), so a setup isn't tied to any one product.

## Skills

| Skill | What it does |
| --- | --- |
| [`bot-system-interview`](skills/bot-system-interview/SKILL.md) | Interviews you in plain words and hands back one setup message for any always-on agent |
| [`setup-audit`](skills/setup-audit/SKILL.md) | Checks a setup for gaps and risks, ranks what it finds and hands back a corrected setup |

## bot-system-interview

An agent skill that interviews you in plain words about the personal agent you want, then hands back a single setup message you paste into OpenClaw, Hermes, Dusk Bot, OpenAI dots, Grok Bot or any other always-on agent. The agent sets itself up from it.

You don't need to know what a heartbeat, a cron job or MEMORY.md is. You talk about your life and work; the skill does the translating.

## setup-audit

An agent skill that checks a setup before you trust an agent with it. Paste in a setup, from bot-system-interview or written by hand for any product, and it looks for what could go wrong:

- a risky step with no approval gate, like emails to anyone who isn't a client
- a job with no silent skip, so it never goes quiet
- memory with no decay or correction rule, or due items that never close
- connectors that can change things where read-only would do
- mechanics with no fallback, or safety fallbacks that fail open
- mechanics written in product names instead of glossary terms

It reports findings in plain words, ranked High, Medium and Low, each with the fix in glossary terms, then hands back the whole setup with the fixes applied, ready to paste.

## Why this exists

Every always-on agent calls the same ideas by different names: heartbeat, check-in, cron, routine, MEMORY.md, notes. A setup written for one product doesn't carry over to the next.

The setup this skill writes uses one [common glossary](glossary.md) instead of product names, so it isn't tied to any one agent. When an agent lacks a feature, the setup says what to use instead, and the agent reports back which pieces it set up, which used a fallback and which it couldn't set up.

## Install

```bash
npx skills add kasimlohar/anyagent -g
```

`-g` installs for every project; leave it off to install into the current one. It installs both skills.

| Harness | Lands in | Invoke |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/<skill>` | `/bot-system-interview`, `/setup-audit`, or "Interview me about the bot system I want" / "Audit this setup" |
| Codex CLI | `~/.agents/skills/<skill>` | `$bot-system-interview`, `$setup-audit`, or describe what you want |
| Cursor, OpenCode | find the copies above | describe what you want |

<details>
<summary><strong>As a Claude Code plugin</strong></summary>

```
/plugin marketplace add kasimlohar/anyagent
/plugin install anyagent@anyagent
```

</details>

<details>
<summary><strong>Claude.ai</strong></summary>

Zip a skill's folder, such as `skills/bot-system-interview` or `skills/setup-audit`, and upload it as a custom skill, as described in [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude).

</details>

<details>
<summary><strong>By hand, for any agent</strong></summary>

Copy a skill's `SKILL.md`, such as [`skills/setup-audit/SKILL.md`](skills/setup-audit/SKILL.md), into your agent's skills folder (for Claude Code: `.claude/skills/setup-audit/SKILL.md`).

</details>

## How it works

1. **Ask.** Tell your agent: "Interview me about the bot system I want."
2. **Answer.** Questions come in numbered rounds, each with a suggested answer, so "yes to all, except Q3: ..." works. It never asks for passwords, card numbers or account numbers.
3. **Paste.** You get one setup message. Paste it into the agent you want to run it on.
4. **Check.** The agent sets up each piece and reports what it set up, what used a fallback and what it couldn't set up.
5. **Audit.** Before or after you paste it, say "Audit this setup" and paste it in. setup-audit ranks what's missing and hands back a corrected setup.

See [`examples/`](examples/) for a sample setup message and a sample audit of it.

## What the setup covers

| Section | What it holds |
| --- | --- |
| Standing instructions | Role, tone, quiet hours, what it never does |
| Channels | Where you talk to it |
| Jobs | Each scheduled task, event trigger and wake-up check, with a silent skip when nothing changed |
| Memory | What goes in profile memory, long-term notes and due-item memory, plus consolidation, decay and correction rules |
| Connectors | The apps it links to, and computer use for apps with no API |
| Safety | Approval gates, read-only mode, credential isolation |
| Fallbacks | What to use for each mechanic the agent lacks |

## Repository layout

```
skills/bot-system-interview/SKILL.md   the interview skill
skills/setup-audit/SKILL.md            the audit skill
glossary.md                            the common glossary, with what each product calls each term
examples/                              sample setup and sample audit
.claude-plugin/                        Claude Code plugin and marketplace manifests
```

## Status

v0.2, early. Try it on two different agents and [tell us what happened](https://github.com/kasimlohar/anyagent/issues/new?template=agent-report.yml). See [CONTRIBUTING.md](CONTRIBUTING.md) for how to help.

## License

MIT. See [LICENSE](LICENSE).

Product names in the glossary come from public docs and third-party write-ups as of December 2026 and may change.
