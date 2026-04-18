---
title: Explore the .claude directory - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/claude-directory
description: Where Claude Code reads CLAUDE.md, settings.json, hooks, skills, commands,
  subagents, rules, and auto memory. Explore the .claude directory in your project
  and ~/.claude in your home directory.
crawled_at: '2026-04-18T15:30:43.386693+00:00'
links_to:
- ./agent-sdk/overview.md
- ./checkpointing.md
- ./cli-reference.md
- ./common-workflows.md
- ./context-window.md
- ./env-vars.md
- ./features-overview.md
links_from:
- title: Explore the context window - Claude Code Docs
  path: ./context-window.md
- title: Data usage - Claude Code Docs
  path: ./data-usage.md
- title: Extend Claude Code - Claude Code Docs
  path: ./features-overview.md
---
[Skip to main content](./claude-directory.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

⌘KAsk AI

Search...

Navigation

Core concepts

Explore the .claude directory

[Getting started](https://code.claude.com/docs/en/overview)
[Build with Claude Code](https://code.claude.com/docs/en/sub-agents)
[Deployment](https://code.claude.com/docs/en/third-party-integrations)
[Administration](https://code.claude.com/docs/en/setup)
[Configuration](https://code.claude.com/docs/en/settings)
[Reference](./cli-reference.md)
[Agent SDK](./agent-sdk/overview.md)
[What's New](https://code.claude.com/docs/en/whats-new)
[Resources](https://code.claude.com/docs/en/legal-and-compliance)

Claude Code reads instructions, settings, skills, subagents, and memory from your project directory and from `~/.claude` in your home directory. Commit project files to git to share them with your team; files in `~/.claude` are personal configuration that applies across all your projects. If you set [`CLAUDE_CONFIG_DIR`](./env-vars.md)
, every `~/.claude` path on this page lives under that directory instead. Most users only edit `CLAUDE.md` and `settings.json`. The rest of the directory is optional: add skills, rules, or subagents as you need them. This page is an interactive explorer: click files in the tree to see what each one does, when it loads, and an example. For a quick reference, see the [file reference table](./claude-directory.md)
 below.

The interactive explorer works best on a larger screen. See the [file reference table](./claude-directory.md)
 below, or show the explorer anyway.

ProjectGlobal (~/)⊞⛶

CLAUDE.md

{}.mcp.json

.worktreeinclude

▾.claude/

{}settings.json

{}settings.local.json

▾rules/

testing.md

api-design.md

▾skills/

▾security-review/

SKILL.md

checklist.md

▾commands/

fix-issue.md

▸output-styles/

▾agents/

code-reviewer.md

▾agent-memory/

▾<agent-name>/

MEMORY.md

CLAUDE.md selected

your-project / CLAUDE.md

CLAUDE.md

Project instructions Claude reads every session

committed

When it loads

Loaded into context at the start of every session

Project-specific instructions that shape how Claude works in this repository. Put your conventions, common commands, and architectural context here so Claude operates with the same assumptions your team does.

Tips

●Target under 200 lines. Longer files still load in full but may reduce adherence

●CLAUDE.md loads into every session. If something only matters for specific tasks, move it to a [skill](https://code.claude.com/docs/en/skills)
 or a path-scoped [rule](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/)
 so it loads only when needed

●List the commands you run most, like build, test, and format, so Claude knows them without you spelling them out each time

●Run `/memory` to open and edit CLAUDE.md from within a session

●Also works at `.claude/CLAUDE.md` if you prefer to keep the project root clean

This example is for a TypeScript and React project. It lists the build and test commands, the framework conventions Claude should follow, and project-specific rules like export style and file layout.

CLAUDE.mdCopy

\# Project conventions

## Commands
- Build: \`npm run build\`
- Test: \`npm test\`
- Lint: \`npm run lint\`

## Stack
- TypeScript with strict mode
- React 19, functional components only

## Rules
- Named exports, never default exports
- Tests live next to source: \`foo.ts\` -> \`foo.test.ts\`
- All API routes return \`{ data, error }\` shape

[Full docs →](https://code.claude.com/docs/en/memory)

[​](./claude-directory.md)

What’s not shown
--------------------------------------------------------------------------------------------------

The explorer covers files you author and edit. A few related files live elsewhere:

| File | Location | Purpose |
| --- | --- | --- |
| `managed-settings.json` | System-level, varies by OS | Enterprise-enforced settings that you can’t override. See [server-managed settings](https://code.claude.com/docs/en/server-managed-settings)<br>. |
| `CLAUDE.local.md` | Project root | Your private preferences for this project, loaded alongside CLAUDE.md. Create it manually and add it to `.gitignore`. |
| Installed plugins | `~/.claude/plugins/` | Cloned marketplaces, installed plugin versions, and per-plugin data, managed by `claude plugin` commands. Orphaned versions are deleted 7 days after a plugin update or uninstall. See [plugin caching](https://code.claude.com/docs/en/plugins-reference#plugin-caching-and-file-resolution)<br>. |

`~/.claude` also holds data Claude Code writes as you work: transcripts, prompt history, file snapshots, caches, and logs. See [application data](./claude-directory.md)
 below.

[​](./claude-directory.md)

File reference
--------------------------------------------------------------------------------------

This table lists every file the explorer covers. Project-scope files live in your repo under `.claude/` (or at the root for `CLAUDE.md`, `.mcp.json`, and `.worktreeinclude`). Global-scope files live in `~/.claude/` and apply across all projects.

Several things can override what you put in these files:

*   [Managed settings](https://code.claude.com/docs/en/server-managed-settings)
     deployed by your organization take precedence over everything
*   CLI flags like `--permission-mode` or `--settings` override `settings.json` for that session
*   Some environment variables take precedence over their equivalent setting, but this varies: check the [environment variables reference](./env-vars.md)
     for each one

See [settings precedence](https://code.claude.com/docs/en/settings#settings-precedence)
 for the full order.

Click a filename to open that node in the explorer above.

| File | Scope | Commit | What it does | Reference |
| --- | --- | --- | --- | --- |
| [`CLAUDE.md`](./claude-directory.md) | Project and global | ✓   | Instructions loaded every session | [Memory](https://code.claude.com/docs/en/memory) |
| [`rules/*.md`](./claude-directory.md) | Project and global | ✓   | Topic-scoped instructions, optionally path-gated | [Rules](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/) |
| [`settings.json`](./claude-directory.md) | Project and global | ✓   | Permissions, hooks, env vars, model defaults | [Settings](https://code.claude.com/docs/en/settings) |
| [`settings.local.json`](./claude-directory.md) | Project only |     | Your personal overrides, auto-gitignored | [Settings scopes](https://code.claude.com/docs/en/settings#settings-files) |
| [`.mcp.json`](./claude-directory.md) | Project only | ✓   | Team-shared MCP servers | [MCP scopes](https://code.claude.com/docs/en/mcp#mcp-installation-scopes) |
| [`.worktreeinclude`](./claude-directory.md) | Project only | ✓   | Gitignored files to copy into new worktrees | [Worktrees](./common-workflows.md) |
| [`skills/<name>/SKILL.md`](./claude-directory.md) | Project and global | ✓   | Reusable prompts invoked with `/name` or auto-invoked | [Skills](https://code.claude.com/docs/en/skills) |
| [`commands/*.md`](./claude-directory.md) | Project and global | ✓   | Single-file prompts; same mechanism as skills | [Skills](https://code.claude.com/docs/en/skills) |
| [`output-styles/*.md`](./claude-directory.md) | Project and global | ✓   | Custom system-prompt sections | [Output styles](https://code.claude.com/docs/en/output-styles) |
| [`agents/*.md`](./claude-directory.md) | Project and global | ✓   | Subagent definitions with their own prompt and tools | [Subagents](https://code.claude.com/docs/en/sub-agents) |
| [`agent-memory/<name>/`](./claude-directory.md) | Project and global | ✓   | Persistent memory for subagents | [Persistent memory](https://code.claude.com/docs/en/sub-agents#enable-persistent-memory) |
| [`~/.claude.json`](./claude-directory.md) | Global only |     | App state, OAuth, UI toggles, personal MCP servers | [Global config](https://code.claude.com/docs/en/settings#global-config-settings) |
| [`projects/<project>/memory/`](./claude-directory.md) | Global only |     | Auto memory: Claude’s notes to itself across sessions | [Auto memory](https://code.claude.com/docs/en/memory#auto-memory) |
| [`keybindings.json`](./claude-directory.md) | Global only |     | Custom keyboard shortcuts | [Keybindings](https://code.claude.com/docs/en/keybindings) |

[​](./claude-directory.md)

Check what loaded
--------------------------------------------------------------------------------------------

The explorer shows what files can exist. To see what actually loaded in your current session, use these commands:

| Command | Shows |
| --- | --- |
| `/context` | Token usage by category: system prompt, memory files, skills, MCP tools, and messages |
| `/memory` | Which CLAUDE.md and rules files loaded, plus auto-memory entries |
| `/agents` | Configured subagents and their settings |
| `/hooks` | Active hook configurations |
| `/mcp` | Connected MCP servers and their status |
| `/skills` | Available skills from project, user, and plugin sources |
| `/permissions` | Current allow and deny rules |
| `/doctor` | Installation and configuration diagnostics |

Run `/context` first for the overview, then the specific command for the area you want to investigate.

[​](./claude-directory.md)

Application data
------------------------------------------------------------------------------------------

Beyond the config you author, `~/.claude` holds data Claude Code writes during sessions. These files are plaintext. Anything that passes through a tool lands in a transcript on disk: file contents, command output, pasted text.

### 

[​](./claude-directory.md)

Cleaned up automatically

Files in the paths below are deleted on startup once they’re older than [`cleanupPeriodDays`](https://code.claude.com/docs/en/settings#available-settings)
. The default is 30 days.

| Path under `~/.claude/` | Contents |
| --- | --- |
| `projects/<project>/<session>.jsonl` | Full conversation transcript: every message, tool call, and tool result |
| `projects/<project>/<session>/tool-results/` | Large tool outputs spilled to separate files |
| `file-history/<session>/` | Pre-edit snapshots of files Claude changed, used for [checkpoint restore](./checkpointing.md) |
| `plans/` | Plan files written during [plan mode](https://code.claude.com/docs/en/permission-modes#analyze-before-you-edit-with-plan-mode) |
| `debug/` | Per-session debug logs, written only when you start with `--debug` or run `/debug` |
| `paste-cache/`, `image-cache/` | Contents of large pastes and attached images |
| `session-env/` | Per-session environment metadata |

### 

[​](./claude-directory.md)

Kept until you delete them

The following paths are not covered by automatic cleanup and persist indefinitely.

| Path under `~/.claude/` | Contents |
| --- | --- |
| `history.jsonl` | Every prompt you’ve typed, with timestamp and project path. Used for up-arrow recall. |
| `stats-cache.json` | Aggregated token and cost counts shown by `/cost` |
| `backups/` | Timestamped copies of `~/.claude.json` taken before config migrations |
| `todos/` | Legacy per-session task lists. No longer written by current versions; safe to delete. |

`shell-snapshots/` holds runtime files removed when the session exits cleanly. Other small cache and lock files appear depending on which features you use and are safe to delete.

### 

[​](./claude-directory.md)

Plaintext storage

Transcripts and history are not encrypted at rest. OS file permissions are the only protection. If a tool reads a `.env` file or a command prints a credential, that value is written to `projects/<project>/<session>.jsonl`. To reduce exposure:

*   Lower `cleanupPeriodDays` to shorten how long transcripts are kept
*   Set the [`CLAUDE_CODE_SKIP_PROMPT_HISTORY`](./env-vars.md)
     environment variable to skip writing transcripts and prompt history in any mode. In non-interactive mode, you can instead pass `--no-session-persistence` alongside `-p`, or set `persistSession: false` in the Agent SDK.
*   Use [permission rules](https://code.claude.com/docs/en/permissions)
     to deny reads of credential files

### 

[​](./claude-directory.md)

Clear local data

You can delete any of the application-data paths above at any time. New sessions are unaffected. The table below shows what you lose for past sessions.

| Delete | You lose |
| --- | --- |
| `~/.claude/projects/` | Resume, continue, and rewind for past sessions |
| `~/.claude/history.jsonl` | Up-arrow prompt recall |
| `~/.claude/file-history/` | Checkpoint restore for past sessions |
| `~/.claude/stats-cache.json` | Historical totals shown by `/cost` |
| `~/.claude/backups/` | Rollback copies of `~/.claude.json` from past config migrations |
| `~/.claude/debug/`, `~/.claude/plans/`, `~/.claude/paste-cache/`, `~/.claude/image-cache/`, `~/.claude/session-env/` | Nothing user-facing |
| `~/.claude/todos/` | Nothing. Legacy directory not written by current versions. |

Don’t delete `~/.claude.json`, `~/.claude/settings.json`, or `~/.claude/plugins/`: those hold your auth, preferences, and installed plugins.

[​](./claude-directory.md)

Related resources
--------------------------------------------------------------------------------------------

*   [Manage Claude’s memory](https://code.claude.com/docs/en/memory)
    : write and organize CLAUDE.md, rules, and auto memory
*   [Configure settings](https://code.claude.com/docs/en/settings)
    : set permissions, hooks, environment variables, and model defaults
*   [Create skills](https://code.claude.com/docs/en/skills)
    : build reusable prompts and workflows
*   [Configure subagents](https://code.claude.com/docs/en/sub-agents)
    : define specialized agents with their own context

Was this page helpful?

YesNo

[Extend Claude Code](./features-overview.md)
[Explore the context window](./context-window.md)

⌘I

Assistant

Responses are generated using AI and may contain mistakes.

<!-- LLM NAVIGATION: This page is part of a knowledge graph.
See frontmatter for links_to (outgoing) and links_from (incoming).
Use relative paths to traverse the graph. -->

<!-- LLM Navigation
Related pages (outgoing):
  - ./agent-sdk/overview.md
  - ./checkpointing.md
  - ./cli-reference.md
  - ./common-workflows.md
  - ./context-window.md
  - ./env-vars.md
  - ./features-overview.md
Pages linking here:
  - Explore the context window - Claude Code Docs: ./context-window.md
  - Data usage - Claude Code Docs: ./data-usage.md
  - Extend Claude Code - Claude Code Docs: ./features-overview.md
-->
