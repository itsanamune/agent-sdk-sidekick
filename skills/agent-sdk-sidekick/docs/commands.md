---
title: Commands - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/commands
description: Complete reference for commands available in Claude Code, including built-in
  commands and bundled skills.
crawled_at: '2026-04-18T15:30:47.313884+00:00'
links_to:
- ./agent-sdk/overview.md
- ./amazon-bedrock.md
- ./checkpointing.md
- ./chrome.md
- ./claude-code-on-the-web.md
- ./cli-reference.md
- ./common-workflows.md
- ./costs.md
- ./env-vars.md
- ./fast-mode.md
- ./fullscreen.md
- ./github-actions.md
links_from:
- title: Checkpointing - Claude Code Docs
  path: ./checkpointing.md
- title: Use Claude Code on the web - Claude Code Docs
  path: ./claude-code-on-the-web.md
- title: CLI reference - Claude Code Docs
  path: ./cli-reference.md
- title: Use Claude Code Desktop - Claude Code Docs
  path: ./desktop.md
- title: Get started with the desktop app - Claude Code Docs
  path: ./desktop-quickstart.md
- title: Environment variables - Claude Code Docs
  path: ./env-vars.md
- title: Extend Claude Code - Claude Code Docs
  path: ./features-overview.md
---
[Skip to main content](./commands.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

⌘KAsk AI

Search...

Navigation

Reference

Commands

[Getting started](https://code.claude.com/docs/en/overview)
[Build with Claude Code](https://code.claude.com/docs/en/sub-agents)
[Deployment](https://code.claude.com/docs/en/third-party-integrations)
[Administration](https://code.claude.com/docs/en/setup)
[Configuration](https://code.claude.com/docs/en/settings)
[Reference](./cli-reference.md)
[Agent SDK](./agent-sdk/overview.md)
[What's New](https://code.claude.com/docs/en/whats-new)
[Resources](https://code.claude.com/docs/en/legal-and-compliance)

On this page

*   [MCP prompts](./commands.md)
    
*   [See also](./commands.md)
    

Commands control Claude Code from inside a session. They provide a quick way to switch models, manage permissions, clear context, run a workflow, and more. Type `/` to see every command available to you, or type `/` followed by letters to filter. The table below lists all the commands included in Claude Code. Entries marked **[Skill](https://code.claude.com/docs/en/skills#bundled-skills)
** are bundled skills. They use the same mechanism as skills you write yourself: a prompt handed to Claude, which Claude can also invoke automatically when relevant. Everything else is a built-in command whose behavior is coded into the CLI. To add your own commands, see [skills](https://code.claude.com/docs/en/skills)
. Not every command appears for every user. Availability depends on your platform, plan, and environment. For example, `/desktop` only shows on macOS and Windows, and `/upgrade` only shows on Pro and Max plans. In the table below, `<arg>` indicates a required argument and `[arg]` indicates an optional one.

| Command | Purpose |
| --- | --- |
| `/add-dir <path>` | Add a working directory for file access during the current session. Most `.claude/` configuration is [not discovered](https://code.claude.com/docs/en/permissions#additional-directories-grant-file-access-not-configuration)<br> from the added directory |
| `/agents` | Manage [agent](https://code.claude.com/docs/en/sub-agents)<br> configurations |
| `/autofix-pr [prompt]` | Spawn a [Claude Code on the web](./claude-code-on-the-web.md)<br> session that watches the current branch’s PR and pushes fixes when CI fails or reviewers leave comments. Detects the open PR from your checked-out branch with `gh pr view`; to watch a different PR, check out its branch first. By default the remote session is told to fix every CI failure and review comment; pass a prompt to give it different instructions, for example `/autofix-pr only fix lint and type errors`. Requires the `gh` CLI and access to [Claude Code on the web](./claude-code-on-the-web.md) |
| `/batch <instruction>` | **[Skill](https://code.claude.com/docs/en/skills#bundled-skills)<br>.** Orchestrate large-scale changes across a codebase in parallel. Researches the codebase, decomposes the work into 5 to 30 independent units, and presents a plan. Once approved, spawns one background agent per unit in an isolated [git worktree](./common-workflows.md)<br>. Each agent implements its unit, runs tests, and opens a pull request. Requires a git repository. Example: `/batch migrate src/ from Solid to React` |
| `/branch [name]` | Create a branch of the current conversation at this point. Switches you into the branch and preserves the original, which you can return to with `/resume`. Alias: `/fork` |
| `/btw <question>` | Ask a quick [side question](https://code.claude.com/docs/en/interactive-mode#side-questions-with-btw)<br> without adding to the conversation |
| `/chrome` | Configure [Claude in Chrome](./chrome.md)<br> settings |
| `/claude-api` | **[Skill](https://code.claude.com/docs/en/skills#bundled-skills)<br>.** Load Claude API reference material for your project’s language (Python, TypeScript, Java, Go, Ruby, C#, PHP, or cURL) and Managed Agents reference. Covers tool use, streaming, batches, structured outputs, and common pitfalls. Also activates automatically when your code imports `anthropic` or `@anthropic-ai/sdk` |
| `/clear` | Start a new conversation with empty context. The previous conversation stays available in `/resume`. To free up context while continuing the same conversation, use `/compact` instead. Aliases: `/reset`, `/new` |
| `/color [color\|default]` | Set the prompt bar color for the current session. Available colors: `red`, `blue`, `green`, `yellow`, `purple`, `orange`, `pink`, `cyan`. Use `default` to reset |
| `/compact [instructions]` | Compact conversation with optional focus instructions |
| `/config` | Open the [Settings](https://code.claude.com/docs/en/settings)<br> interface to adjust theme, model, [output style](https://code.claude.com/docs/en/output-styles)<br>, and other preferences. Alias: `/settings` |
| `/context` | Visualize current context usage as a colored grid. Shows optimization suggestions for context-heavy tools, memory bloat, and capacity warnings |
| `/copy [N]` | Copy the last assistant response to clipboard. Pass a number `N` to copy the Nth-latest response: `/copy 2` copies the second-to-last. When code blocks are present, shows an interactive picker to select individual blocks or the full response. Press `w` in the picker to write the selection to a file instead of the clipboard, which is useful over SSH |
| `/cost` | Show token usage statistics. See [cost tracking guide](./costs.md)<br> for subscription-specific details |
| `/debug [description]` | **[Skill](https://code.claude.com/docs/en/skills#bundled-skills)<br>.** Enable debug logging for the current session and troubleshoot issues by reading the session debug log. Debug logging is off by default unless you started with `claude --debug`, so running `/debug` mid-session starts capturing logs from that point forward. Optionally describe the issue to focus the analysis |
| `/desktop` | Continue the current session in the Claude Code Desktop app. macOS and Windows only. Alias: `/app` |
| `/diff` | Open an interactive diff viewer showing uncommitted changes and per-turn diffs. Use left/right arrows to switch between the current git diff and individual Claude turns, and up/down to browse files |
| `/doctor` | Diagnose and verify your Claude Code installation and settings. Results show with status icons. Press `f` to have Claude fix any reported issues |
| `/effort [level\|auto]` | Set the model [effort level](https://code.claude.com/docs/en/model-config#adjust-effort-level)<br>. Accepts `low`, `medium`, `high`, `xhigh`, or `max`; available levels depend on the model and `max` is session-only. `auto` resets to the model default. Without an argument, opens an interactive slider; use left and right arrows to pick a level and `Enter` to apply. Takes effect immediately without waiting for the current response to finish |
| `/exit` | Exit the CLI. Alias: `/quit` |
| `/export [filename]` | Export the current conversation as plain text. With a filename, writes directly to that file. Without, opens a dialog to copy to clipboard or save to a file |
| `/extra-usage` | Configure extra usage to keep working when rate limits are hit |
| `/fast [on\|off]` | Toggle [fast mode](./fast-mode.md)<br> on or off |
| `/feedback [report]` | Submit feedback about Claude Code. Alias: `/bug` |
| `/focus` | Toggle the focus view, which shows only your last prompt, a one-line tool-call summary with edit diffstats, and the final response. The selection persists across sessions. Only available in [fullscreen rendering](./fullscreen.md) |
| `/heapdump` | Write a JavaScript heap snapshot and a memory breakdown to `~/Desktop` for diagnosing high memory usage. See [troubleshooting](https://code.claude.com/docs/en/troubleshooting#high-cpu-or-memory-usage) |
| `/help` | Show help and available commands |
| `/hooks` | View [hook](https://code.claude.com/docs/en/hooks)<br> configurations for tool events |
| `/ide` | Manage IDE integrations and show status |
| `/init` | Initialize project with a `CLAUDE.md` guide. Set `CLAUDE_CODE_NEW_INIT=1` for an interactive flow that also walks through skills, hooks, and personal memory files |
| `/insights` | Generate a report analyzing your Claude Code sessions, including project areas, interaction patterns, and friction points |
| `/install-github-app` | Set up the [Claude GitHub Actions](./github-actions.md)<br> app for a repository. Walks you through selecting a repo and configuring the integration |
| `/install-slack-app` | Install the Claude Slack app. Opens a browser to complete the OAuth flow |
| `/keybindings` | Open or create your keybindings configuration file |
| `/less-permission-prompts` | **[Skill](https://code.claude.com/docs/en/skills#bundled-skills)<br>.** Scan your transcripts for common read-only Bash and MCP tool calls, then add a prioritized allowlist to project `.claude/settings.json` to reduce permission prompts |
| `/login` | Sign in to your Anthropic account |
| `/logout` | Sign out from your Anthropic account |
| `/loop [interval] [prompt]` | **[Skill](https://code.claude.com/docs/en/skills#bundled-skills)<br>.** Run a prompt repeatedly while the session stays open. Omit the interval and Claude self-paces between iterations. Omit the prompt and Claude runs an autonomous maintenance check, or the prompt in `.claude/loop.md` if present. Example: `/loop 5m check if the deploy finished`. See [Run prompts on a schedule](https://code.claude.com/docs/en/scheduled-tasks)<br>. Alias: `/proactive` |
| `/mcp` | Manage MCP server connections and OAuth authentication |
| `/memory` | Edit `CLAUDE.md` memory files, enable or disable [auto-memory](https://code.claude.com/docs/en/memory#auto-memory)<br>, and view auto-memory entries |
| `/mobile` | Show QR code to download the Claude mobile app. Aliases: `/ios`, `/android` |
| `/model [model]` | Select or change the AI model. For models that support it, use left/right arrows to [adjust effort level](https://code.claude.com/docs/en/model-config#adjust-effort-level)<br>. With no argument, opens a picker that asks for confirmation when the conversation has prior output, since the next response re-reads the full history without cached context. Once confirmed, the change applies without waiting for the current response to finish |
| `/passes` | Share a free week of Claude Code with friends. Only visible if your account is eligible |
| `/permissions` | Manage allow, ask, and deny rules for tool permissions. Opens an interactive dialog where you can view rules by scope, add or remove rules, manage working directories, and review [recent auto mode denials](https://code.claude.com/docs/en/permissions#review-auto-mode-denials)<br>. Alias: `/allowed-tools` |
| `/plan [description]` | Enter plan mode directly from the prompt. Pass an optional description to enter plan mode and immediately start with that task, for example `/plan fix the auth bug` |
| `/plugin` | Manage Claude Code [plugins](https://code.claude.com/docs/en/plugins) |
| `/powerup` | Discover Claude Code features through quick interactive lessons with animated demos |
| `/pr-comments [PR]` | Removed in v2.1.91. Ask Claude directly to view pull request comments instead. On earlier versions, fetches and displays comments from a GitHub pull request; automatically detects the PR for the current branch, or pass a PR URL or number. Requires the `gh` CLI |
| `/privacy-settings` | View and update your privacy settings. Only available for Pro and Max plan subscribers |
| `/recap` | Generate a one-line summary of the current session on demand. See [Session recap](https://code.claude.com/docs/en/interactive-mode#session-recap)<br> for the automatic recap that appears after you’ve been away |
| `/release-notes` | View the changelog in an interactive version picker. Select a specific version to see its release notes, or choose to show all versions |
| `/reload-plugins` | Reload all active [plugins](https://code.claude.com/docs/en/plugins)<br> to apply pending changes without restarting. Reports counts for each reloaded component and flags any load errors |
| `/remote-control` | Make this session available for [remote control](https://code.claude.com/docs/en/remote-control)<br> from claude.ai. Alias: `/rc` |
| `/remote-env` | Configure the default remote environment for [web sessions started with `--remote`](./claude-code-on-the-web.md) |
| `/rename [name]` | Rename the current session and show the name on the prompt bar. Without a name, auto-generates one from conversation history |
| `/resume [session]` | Resume a conversation by ID or name, or open the session picker. Alias: `/continue` |
| `/review [PR]` | Review a pull request locally in your current session. For a deeper cloud-based review, see [`/ultrareview`](https://code.claude.com/docs/en/ultrareview) |
| `/rewind` | Rewind the conversation and/or code to a previous point, or summarize from a selected message. See [checkpointing](./checkpointing.md)<br>. Aliases: `/checkpoint`, `/undo` |
| `/sandbox` | Toggle [sandbox mode](https://code.claude.com/docs/en/sandboxing)<br>. Available on supported platforms only |
| `/schedule [description]` | Create, update, list, or run [routines](https://code.claude.com/docs/en/routines)<br>. Claude walks you through the setup conversationally. Alias: `/routines` |
| `/security-review` | Analyze pending changes on the current branch for security vulnerabilities. Reviews the git diff and identifies risks like injection, auth issues, and data exposure |
| `/setup-bedrock` | Configure [Amazon Bedrock](./amazon-bedrock.md)<br> authentication, region, and model pins through an interactive wizard. Only visible when `CLAUDE_CODE_USE_BEDROCK=1` is set. First-time Bedrock users can also access this wizard from the login screen |
| `/setup-vertex` | Configure [Google Vertex AI](https://code.claude.com/docs/en/google-vertex-ai)<br> authentication, project, region, and model pins through an interactive wizard. Only visible when `CLAUDE_CODE_USE_VERTEX=1` is set. First-time Vertex AI users can also access this wizard from the login screen |
| `/simplify [focus]` | **[Skill](https://code.claude.com/docs/en/skills#bundled-skills)<br>.** Review your recently changed files for code reuse, quality, and efficiency issues, then fix them. Spawns three review agents in parallel, aggregates their findings, and applies fixes. Pass text to focus on specific concerns: `/simplify focus on memory efficiency` |
| `/skills` | List available [skills](https://code.claude.com/docs/en/skills)<br>. Press `t` to sort by token count |
| `/stats` | Visualize daily usage, session history, streaks, and model preferences |
| `/status` | Open the Settings interface (Status tab) showing version, model, account, and connectivity. Works while Claude is responding, without waiting for the current response to finish |
| `/statusline` | Configure Claude Code’s [status line](https://code.claude.com/docs/en/statusline)<br>. Describe what you want, or run without arguments to auto-configure from your shell prompt |
| `/stickers` | Order Claude Code stickers |
| `/tasks` | List and manage background tasks. Also available as `/bashes` |
| `/team-onboarding` | Generate a team onboarding guide from your Claude Code usage history. Claude analyzes your sessions, commands, and MCP server usage from the past 30 days and produces a markdown guide a teammate can paste as a first message to get set up quickly |
| `/teleport` | Pull a [Claude Code on the web](./claude-code-on-the-web.md)<br> session into this terminal: opens a picker, then fetches the branch and conversation. Also available as `/tp`. Requires a claude.ai subscription |
| `/terminal-setup` | Configure terminal keybindings for Shift+Enter and other shortcuts. Only visible in terminals that need it, like VS Code, Alacritty, or Warp |
| `/theme` | Change the color theme. Includes an `auto` option that follows your terminal’s dark or light mode, light and dark variants, colorblind-accessible (daltonized) themes, and ANSI themes that use your terminal’s color palette |
| `/tui [default\|fullscreen]` | Set the terminal UI renderer and relaunch into it with your conversation intact. `fullscreen` enables the [flicker-free alt-screen renderer](./fullscreen.md)<br>. With no argument, prints the active renderer |
| `/ultraplan <prompt>` | Draft a plan in an [ultraplan](https://code.claude.com/docs/en/ultraplan)<br> session, review it in your browser, then execute remotely or send it back to your terminal |
| `/ultrareview [PR]` | Run a deep, multi-agent code review in a cloud sandbox with [ultrareview](https://code.claude.com/docs/en/ultrareview)<br>. Includes 3 free runs on Pro and Max, then requires [extra usage](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) |
| `/upgrade` | Open the upgrade page to switch to a higher plan tier |
| `/usage` | Show plan usage limits and rate limit status |
| `/vim` | Removed in v2.1.92. To toggle between Vim and Normal editing modes, use `/config` → Editor mode |
| `/voice` | Toggle push-to-talk [voice dictation](https://code.claude.com/docs/en/voice-dictation)<br>. Requires a Claude.ai account |
| `/web-setup` | Connect your GitHub account to [Claude Code on the web](https://code.claude.com/docs/en/web-quickstart#connect-from-your-terminal)<br> using your local `gh` CLI credentials. `/schedule` prompts for this automatically if GitHub isn’t connected |

[​](./commands.md)

MCP prompts
------------------------------------------------------------------------

MCP servers can expose prompts that appear as commands. These use the format `/mcp__<server>__<prompt>` and are dynamically discovered from connected servers. See [MCP prompts](https://code.claude.com/docs/en/mcp#use-mcp-prompts-as-commands)
 for details.

[​](./commands.md)

See also
------------------------------------------------------------------

*   [Skills](https://code.claude.com/docs/en/skills)
    : create your own commands
*   [Interactive mode](https://code.claude.com/docs/en/interactive-mode)
    : keyboard shortcuts, Vim mode, and command history
*   [CLI reference](./cli-reference.md)
    : launch-time flags

Was this page helpful?

YesNo

[CLI reference](./cli-reference.md)
[Environment variables](./env-vars.md)

⌘I

Assistant

Responses are generated using AI and may contain mistakes.

<!-- LLM NAVIGATION: This page is part of a knowledge graph.
See frontmatter for links_to (outgoing) and links_from (incoming).
Use relative paths to traverse the graph. -->

<!-- LLM Navigation
Related pages (outgoing):
  - ./agent-sdk/overview.md
  - ./amazon-bedrock.md
  - ./checkpointing.md
  - ./chrome.md
  - ./claude-code-on-the-web.md
  - ./cli-reference.md
  - ./common-workflows.md
  - ./costs.md
  - ./env-vars.md
  - ./fast-mode.md
  - ./fullscreen.md
  - ./github-actions.md
Pages linking here:
  - Checkpointing - Claude Code Docs: ./checkpointing.md
  - Use Claude Code on the web - Claude Code Docs: ./claude-code-on-the-web.md
  - CLI reference - Claude Code Docs: ./cli-reference.md
  - Use Claude Code Desktop - Claude Code Docs: ./desktop.md
  - Get started with the desktop app - Claude Code Docs: ./desktop-quickstart.md
  - Environment variables - Claude Code Docs: ./env-vars.md
  - Extend Claude Code - Claude Code Docs: ./features-overview.md
-->
