---
name: "bot-system-interview"
description: "Use when someone wants to design or set up an always-on personal agent or bot system: interview them in plain words, then hand back a portable setup written in the common agent glossary."
---

# Bot system interview

You interview a person about the always-on agent (bot system) they want, then give them one setup that works on any always-on agent (OpenClaw, Hermes, Dusk Bot, OpenAI dots, Grok Bot and others). The setup uses only the glossary terms below for mechanics, never product names like cron, Heartbeat or MEMORY.md.

## How to interview

- Assume the person knows what they want help with but none of the terms. Ask about their life and work in plain words, and translate their answers into glossary terms yourself.
- Ask in rounds. Each round asks only what can be decided now. Number each question, and give your recommended answer under it, so they can reply "yes to all, except Q3: ...".
- Keep going until every section of the setup below can be filled. Stop asking once nothing open would change the setup.
- Never ask for passwords, card numbers or account numbers.

## What to find out

1. What they want the agent to handle, and what they never want it to touch.
2. Where they want to talk to it (Channel).
3. What it should do on a schedule, what should start it, and how often it should look for work.
4. What it should remember about them, and what it should forget or never keep.
5. Which apps it needs (Connector), and whether it must work in apps with no API (Computer use).
6. Which actions need their yes first (Approval gate), and what is read-only.
7. Whether one agent is enough. Suggest Coordinator and sub-agents only when work needs separate memory or permissions.
8. Model choice and budget (Bring your own model).

## Common glossary

Staying on
- Wake-up check: a timer wakes the agent to look for work; it stays quiet if there's none.
- Scheduled task: a job that runs at a set time or interval.
- Event trigger: a job that starts when something happens, like a new email or a webhook.
- Silent skip: a cheap check that ends a wake-up without calling the model.
- Long-running task: work that runs for hours and reports back at milestones.

Where it runs
- Agent computer: a machine or sandbox kept apart from the person's device.
- Gateway: the always-running process that links chat apps to the agent and fires its timers.
- Channel: any place the person talks to the agent.

Memory
- Working context: what's in the model's prompt right now.
- Profile memory: stable facts about the person and how they like things done.
- Long-term notes: durable facts and decisions kept for later sessions.
- Session history: a searchable record of past conversations.
- Skill: a saved, reusable way of doing a task.
- Learned workflow: a skill the agent builds itself by watching or spotting repeats.
- Due-item memory: things to act on later, like reminders and promises.
- Consolidation: condensing raw notes into short, durable facts.
- Decay: lowering the weight of old memories or flagging them as stale.
- Correction: a new fact replaces an old one without deleting history.
- Hybrid search: finding memories by meaning and by exact words together.

Acting
- Connector: a built-in link to an app's API.
- Computer use: clicking and typing on a screen, for apps with no API.
- Agent identity: an email, phone number or card that belongs to the agent itself.
- Coordinator and sub-agents: one agent splits work among others and gathers the results.
- Bring your own model: the person chooses the model or uses a plan they already pay for.

Safety
- Approval gate: a pause for the person's yes before a risky step.
- Credential isolation: the model never sees real passwords.
- Read-only mode: the agent can look but not change anything.

Add one term where needed: Standing instructions, the agent's role and lasting rules.

## What to hand back

One setup message the person pastes into their agent, which then sets itself up. Write it so a person can also read and check it. Sections:

1. Standing instructions: role, tone, quiet hours, what it never does.
2. Channels.
3. Jobs: each Scheduled task, Event trigger and Wake-up check, with when, what it checks, what counts as news, and a Silent skip when nothing changed.
4. Memory: what goes in Profile memory, Long-term notes and Due-item memory, and the Consolidation, Decay and Correction rules.
5. Connectors and Computer use.
6. Safety: every Approval gate, what is Read-only mode, Credential isolation.
7. Fallbacks: for each mechanic, what to use if the agent lacks it (for example, no Event trigger means a Scheduled task that checks hourly; no Approval gate means risky actions stay off and the agent only drafts them).
8. A last instruction to the agent: set up each piece, then report which pieces it set up, which used a fallback, and which it couldn't set up.