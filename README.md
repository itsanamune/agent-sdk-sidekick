# Agent SDK Sidekick

A Claude Code plugin that bundles the current Claude Agent SDK documentation as a local memory graph, so Claude never guesses at SDK patterns from stale training data.

## The Problem

The Claude Agent SDK (formerly "Claude Code SDK") was renamed in late 2025. Managed Agents, plugins-in-SDK, subagents-in-SDK, checkpointing, and new hosting patterns all shipped after most models' training cutoff. When you ask Claude to deploy a prototype, it confidently generates broken code from six months ago.

## The Fix

This plugin bundles 60 pages of current Claude Code and Agent SDK documentation — crawled, cleaned, and graph-linked with bidirectional navigation. When you ask Claude to deploy something, the sidekick skill fires automatically, reads the actual current docs, and writes correct SDK code.

## Install

```
/plugin marketplace add itsanamune/agent-sdk-sidekick
/plugin install agent-sdk-sidekick@archaeus-plugins
```

## Usage

Just ask Claude to deploy your prototype:

```
Convert this Claude Code orchestration into a deployed Agent SDK project.
Use Python. Target Modal for hosting.
```

Or ask SDK questions directly:

```
How do I set up subagents in the Agent SDK?
What's the current hosting pattern for deployed agents?
How do I add hooks to an SDK agent?
```

The sidekick triggers automatically on deployment, hosting, and SDK-related requests. It reads the bundled docs before generating any code.

## What's Bundled

- **29 Agent SDK pages** — overview, quickstart, Python/TypeScript reference, hosting, subagents, hooks, plugins, skills, sessions, MCP, streaming, permissions, migration guide, and more
- **31 Claude Code pages** — agent teams, headless mode, hooks, plugins, skills, GitHub Actions, channels, and more
- **Bidirectional link graph** — 436 connections between pages for efficient traversal
- **llms.txt index** — machine-readable content discovery

## How It Was Built

This plugin was created using the [Agentic Web Memory Graph](https://github.com/itsanamune/agentic-web-memory-graph-interface) plugin — the sidekick skill pattern described in the companion blog post.

1. Crawled `code.claude.com` docs using the memory graph plugin
2. Built bidirectional link graph across all pages
3. Packaged the relevant docs inside a Claude Code skill
4. The skill's SKILL.md tells Claude: "read these docs before writing SDK code"

You can build your own sidekick for any doc site using the same pattern.

## Built With

- [Agentic Web Memory Graph](https://github.com/itsanamune/agentic-web-memory-graph-interface) — the crawl + graph plugin
- Built by Timothy Biondollo and Pete Davidsmeier at Archaeus Labs

## License

The plugin structure, SKILL.md, and original code are MIT licensed. The documentation content bundled under `skills/agent-sdk-sidekick/docs/` is the property of Anthropic, PBC and is included here for local developer tooling use. It is subject to [Anthropic's terms of use](https://www.anthropic.com/legal/terms). This project is not affiliated with or endorsed by Anthropic.
