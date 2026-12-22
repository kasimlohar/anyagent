# Contributing

Thanks for helping. anyagent is a set of skills built around one glossary: Markdown that an agent reads. It has two skills so far: bot-system-interview and setup-audit. Small, focused changes are the easiest to merge.

## Where each change goes

| You have | Go to |
| --- | --- |
| A report from running the setup on an agent | [Agent report issue](https://github.com/kasimlohar/anyagent/issues/new?template=agent-report.yml) |
| A wrong or missing product name in the glossary | A pull request to [`glossary.md`](glossary.md), with a link to the product's public docs |
| A change to how a skill works | An issue first, so we can agree on the shape |
| A new example | A pull request to [`examples/`](examples/), with a made-up person |

## What ships where

| Path | Who gets it |
| --- | --- |
| `skills/` | Every user. Installers copy each skill's folder, so anything here lands in front of their agent. |
| `glossary.md`, `examples/`, `README.md` | Readers on GitHub. |
| `.claude-plugin/` | The Claude Code plugin and marketplace. Bump the version in both files together. |

## Rules for the skills

- Keep the setup in glossary terms, never product names.
- Never have a skill ask for passwords, card numbers or account numbers.
- Keep each pull request to one change.
