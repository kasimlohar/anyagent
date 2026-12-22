# Common glossary for always-on agents

Each plain term is followed by what products call it.

## Staying on
- **Wake-up check:** a timer wakes the agent to look for work; it stays quiet if there's none. Heartbeat (QwenPaw), proactive check (OpenClaw), check-in (Duet), proactive research (dots).
- **Scheduled task:** a job that runs at a set time or interval. Cron (OpenClaw, Hermes, PicoClaw, ZeroClaw), routine (Dusk Bot), scheduled task (Duet), recurring task (Muse).
- **Event trigger:** a job that starts when something happens. Automations (Manus), webhooks (Dusk Bot, ZeroClaw), system event (OpenClaw).
- **Silent skip:** a cheap check that ends a wake-up without calling the model. NO_REPLY and skip-if-empty (OpenClaw), script gates (NanoClaw).
- **Long-running task:** work that runs for hours and reports back at milestones. Project (dots), sustained goal (nanobot), thread (Duet).

## Where it runs
- **Agent computer:** a machine or sandbox kept apart from your device. Cloud computer (dots, Grok Bot, Manus), Secure VM (Muse), container (NanoClaw).
- **Gateway:** the always-running process that links chat apps to the agent and fires its timers. Gateway (OpenClaw, Hermes, PicoClaw), host process (NanoClaw).
- **Channel:** any place you talk to the agent. Channels (most open projects), surfaces (Duet).

## Memory
- **Working context:** what's in the model's prompt right now. Working context (QwenPaw), context window.
- **Profile memory:** stable facts about you and how you like things done. USER.md (OpenClaw, Hermes), semantic memory (Vellum).
- **Long-term notes:** durable facts and decisions kept for later sessions. MEMORY.md (OpenClaw, Hermes, Duet), CLAUDE.md (NanoClaw), knowledge base (QwenPaw).
- **Session history:** a searchable record of past conversations. Daily notes (OpenClaw), session search (Hermes), episodic memory (Vellum).
- **Skill:** a saved, reusable way of doing a task. Skills (Hermes, OpenClaw, QwenPaw), recipes (Poke), procedural memory (Vellum).
- **Learned workflow:** a skill the agent builds itself. Routine taught by demonstration (Grok Bot), self-created skills (Hermes), workflow miner (OpenAGI).
- **Due-item memory:** things to act on later, like reminders and promises. Prospective memory (Vellum), open loops (Duet).
- **Consolidation:** condensing raw notes into short, durable facts. Nightly condensation (OpenAGI).
- **Decay:** lowering the weight of old memories or flagging them as stale. Tier decay (OpenAGI), staleness windows (Vellum).
- **Correction:** a new fact replaces an old one without deleting history. Supersede (OpenAGI), forget (Muse).
- **Hybrid search:** finding memories by meaning and by exact words together. Hybrid merge (OpenClaw), dense plus sparse (Vellum).

## Acting
- **Connector:** a built-in link to an app's API. Plugins (dots), connectors (Muse, Duet), MCP servers (ZeroClaw, Dusk Bot).
- **Computer use:** clicking and typing on a screen, for apps with no API. Screen control (OpenAGI, Dusk Bot), browser sub-agent (Muse).
- **Agent identity:** an email, phone number or card that belongs to the agent itself. Own email (Instinct), own email, phone and wallet (Manus).
- **Coordinator and sub-agents:** one agent splits work among others. Chief-of-staff bot (Grok Bot), rooms (Dusk Bot), specialists (OpenAGI).
- **Bring your own model:** you choose the model or use a plan you already pay for. API keys, plan sign-in (Dusk Bot), local models via Ollama.

## Safety
- **Approval gate:** a pause for your yes before a risky step. Auto-review (dots), Sentinel (Muse), approval level (Dusk Bot), approval gates (ZeroClaw, OpenHuman).
- **Credential isolation:** the model never sees real passwords. Stand-in tokens (Muse).
- **Read-only mode:** the agent can look but not change anything. Read-only proactive research (dots).

## Added by this project
- **Standing instructions:** the agent's role and lasting rules.

Product names come from public docs and third-party write-ups as of December 2026 and may change.
