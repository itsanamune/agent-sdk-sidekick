---
title: Explore the context window - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/context-window
description: An interactive simulation of how Claude Code's context window fills during
  a session. See what loads automatically, what each file read costs, and when rules
  and hooks fire.
crawled_at: '2026-04-18T15:30:51.500967+00:00'
links_to:
- ./agent-sdk/overview.md
- ./best-practices.md
- ./claude-directory.md
- ./cli-reference.md
- ./costs.md
- ./features-overview.md
links_from:
- title: Best Practices for Claude Code - Claude Code Docs
  path: ./best-practices.md
- title: Explore the .claude directory - Claude Code Docs
  path: ./claude-directory.md
- title: Error reference - Claude Code Docs
  path: ./errors.md
- title: Extend Claude Code - Claude Code Docs
  path: ./features-overview.md
---
[Skip to main content](./context-window.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl KAsk AI

Search...

Navigation

Core concepts

Explore the context window

[Getting started](https://code.claude.com/docs/en/overview)
[Build with Claude Code](https://code.claude.com/docs/en/sub-agents)
[Deployment](https://code.claude.com/docs/en/third-party-integrations)
[Administration](https://code.claude.com/docs/en/setup)
[Configuration](https://code.claude.com/docs/en/settings)
[Reference](./cli-reference.md)
[Agent SDK](./agent-sdk/overview.md)
[What's New](https://code.claude.com/docs/en/whats-new)
[Resources](https://code.claude.com/docs/en/legal-and-compliance)

Claude Code’s context window holds everything Claude knows about your session: your instructions, the files it reads, its own responses, and content that never appears in your terminal. The timeline below walks through what loads and when. See [the written breakdown](./context-window.md)
 for the same content as a list.

This interactive timeline works best on a larger screen. See [the written breakdown below](./context-window.md)
 for the same concepts.

Explore the context window

A simulated session showing what enters context and what it costs

~0tokens

/ 200K · illustrative

System

CLAUDE.md

Memory

Skills

MCP

Rules

You

Files

Output

Claude

Hooks

\= appears in your terminal

$claude

▶Start session

Watch what loads into context, from the moment you run `claude` through a full conversation.

👁

Hover or click any event

Hover to preview. Click to pin so you can scroll.

Key takeaway

A lot loads before you type anything. CLAUDE.md, memory, skills, and MCP tools are all in context before your first prompt.

In your terminal you see

The input box, waiting for your first message. Everything above loads silently before you type anything.

▶

0%⛶

[​](./context-window.md)

What the timeline shows
------------------------------------------------------------------------------------------------------

The session walks through a realistic flow with representative token counts:

*   **Before you type anything**: CLAUDE.md, auto memory, MCP tool names, and skill descriptions all load into context. Your own setup may add more here, like an [output style](https://code.claude.com/docs/en/output-styles)
     or text from [`--append-system-prompt`](./cli-reference.md)
    , which both go into the system prompt the same way.
*   **As Claude works**: each file read adds to context, [path-scoped rules](https://code.claude.com/docs/en/memory#path-specific-rules)
     load automatically alongside matching files, and a [PostToolUse hook](https://code.claude.com/docs/en/hooks-guide)
     fires after each edit.
*   **The follow-up prompt**: a [subagent](https://code.claude.com/docs/en/sub-agents)
     handles the research in its own separate context window, so the large file reads stay out of yours. Only the summary and a small metadata trailer come back.
*   **At the end**: `/compact` replaces the conversation with a structured summary. Most startup content reloads automatically; the table below shows what happens to each mechanism.

[​](./context-window.md)

What survives compaction
--------------------------------------------------------------------------------------------------------

When a long session compacts, Claude Code summarizes the conversation history to fit the context window. What happens to your instructions depends on how they were loaded:

| Mechanism | After compaction |
| --- | --- |
| System prompt and output style | Unchanged; not part of message history |
| Project-root CLAUDE.md and unscoped rules | Re-injected from disk |
| Auto memory | Re-injected from disk |
| Rules with `paths:` frontmatter | Lost until a matching file is read again |
| Nested CLAUDE.md in subdirectories | Lost until a file in that subdirectory is read again |
| Invoked skill bodies | Re-injected, capped at 5,000 tokens per skill and 25,000 tokens total; oldest dropped first |
| Hooks | Not applicable; hooks run as code, not context |

Path-scoped rules and nested CLAUDE.md files load into message history when their trigger file is read, so compaction summarizes them away with everything else. They reload the next time Claude reads a matching file. If a rule must persist across compaction, drop the `paths:` frontmatter or move it to the project-root CLAUDE.md. Skill bodies are re-injected after compaction, but large skills are truncated to fit the per-skill cap, and the oldest invoked skills are dropped once the total budget is exceeded. Truncation keeps the start of the file, so put the most important instructions near the top of `SKILL.md`.

[​](./context-window.md)

Check your own session
----------------------------------------------------------------------------------------------------

The visualization uses representative numbers. To see your actual context usage at any point, run `/context` for a live breakdown by category with optimization suggestions. Run `/memory` to check which CLAUDE.md and auto memory files loaded at startup.

[​](./context-window.md)

Related resources
------------------------------------------------------------------------------------------

For deeper coverage of the features shown in the timeline, see these pages:

*   [Extend Claude Code](./features-overview.md)
    : when to use CLAUDE.md vs skills vs rules vs hooks vs MCP
*   [Store instructions and memories](https://code.claude.com/docs/en/memory)
    : CLAUDE.md hierarchy and auto memory
*   [Subagents](https://code.claude.com/docs/en/sub-agents)
    : delegate research to a separate context window
*   [Best practices](./best-practices.md)
    : managing context as your primary constraint
*   [Reduce token usage](./costs.md)
    : strategies for keeping context usage low

Was this page helpful?

YesNo

[Explore the .claude directory](./claude-directory.md)
[Store instructions and memories](https://code.claude.com/docs/en/memory)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

<!-- LLM NAVIGATION: This page is part of a knowledge graph.
See frontmatter for links_to (outgoing) and links_from (incoming).
Use relative paths to traverse the graph. -->

<!-- LLM Navigation
Related pages (outgoing):
  - ./agent-sdk/overview.md
  - ./best-practices.md
  - ./claude-directory.md
  - ./cli-reference.md
  - ./costs.md
  - ./features-overview.md
Pages linking here:
  - Best Practices for Claude Code - Claude Code Docs: ./best-practices.md
  - Explore the .claude directory - Claude Code Docs: ./claude-directory.md
  - Error reference - Claude Code Docs: ./errors.md
  - Extend Claude Code - Claude Code Docs: ./features-overview.md
-->
