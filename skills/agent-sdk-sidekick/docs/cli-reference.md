---
title: CLI reference - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/cli-reference
description: Complete reference for Claude Code command-line interface, including
  commands and flags.
crawled_at: '2026-04-18T15:30:44.652688+00:00'
links_to:
- ./agent-sdk/overview.md
- ./agent-sdk/structured-outputs.md
- ./agent-teams.md
- ./authentication.md
- ./channels-reference.md
- ./channels.md
- ./chrome.md
- ./claude-code-on-the-web.md
- ./commands.md
- ./common-workflows.md
- ./env-vars.md
links_from:
- title: How the agent loop works - Claude Code Docs
  path: ./agent-sdk/agent-loop.md
- title: Use Claude Code features in the SDK - Claude Code Docs
  path: ./agent-sdk/claude-code-features.md
- title: Track cost and usage - Claude Code Docs
  path: ./agent-sdk/cost-tracking.md
- title: Give Claude custom tools - Claude Code Docs
  path: ./agent-sdk/custom-tools.md
- title: Rewind file changes with checkpointing - Claude Code Docs
  path: ./agent-sdk/file-checkpointing.md
- title: Intercept and control agent behavior with hooks - Claude Code Docs
  path: ./agent-sdk/hooks.md
- title: Hosting the Agent SDK - Claude Code Docs
  path: ./agent-sdk/hosting.md
- title: Connect to external tools with MCP - Claude Code Docs
  path: ./agent-sdk/mcp.md
- title: Migrate to Claude Agent SDK - Claude Code Docs
  path: ./agent-sdk/migration-guide.md
- title: Modifying system prompts - Claude Code Docs
  path: ./agent-sdk/modifying-system-prompts.md
- title: Observability with OpenTelemetry - Claude Code Docs
  path: ./agent-sdk/observability.md
- title: Agent SDK overview - Claude Code Docs
  path: ./agent-sdk/overview.md
- title: Configure permissions - Claude Code Docs
  path: ./agent-sdk/permissions.md
- title: Plugins in the SDK - Claude Code Docs
  path: ./agent-sdk/plugins.md
- title: Agent SDK reference - Python - Claude Code Docs
  path: ./agent-sdk/python.md
- title: Quickstart - Claude Code Docs
  path: ./agent-sdk/quickstart.md
- title: Securely deploying AI agents - Claude Code Docs
  path: ./agent-sdk/secure-deployment.md
- title: Work with sessions - Claude Code Docs
  path: ./agent-sdk/sessions.md
- title: Agent Skills in the SDK - Claude Code Docs
  path: ./agent-sdk/skills.md
- title: Slash Commands in the SDK - Claude Code Docs
  path: ./agent-sdk/slash-commands.md
- title: Stream responses in real-time - Claude Code Docs
  path: ./agent-sdk/streaming-output.md
- title: Streaming Input - Claude Code Docs
  path: ./agent-sdk/streaming-vs-single-mode.md
- title: Get structured output from agents - Claude Code Docs
  path: ./agent-sdk/structured-outputs.md
- title: Subagents in the SDK - Claude Code Docs
  path: ./agent-sdk/subagents.md
- title: Todo Lists - Claude Code Docs
  path: ./agent-sdk/todo-tracking.md
- title: Scale to many tools with tool search - Claude Code Docs
  path: ./agent-sdk/tool-search.md
- title: Agent SDK reference - TypeScript - Claude Code Docs
  path: ./agent-sdk/typescript.md
- title: TypeScript SDK V2 interface (preview) - Claude Code Docs
  path: ./agent-sdk/typescript-v2-preview.md
- title: Handle approvals and user input - Claude Code Docs
  path: ./agent-sdk/user-input.md
- title: Orchestrate teams of Claude Code sessions - Claude Code Docs
  path: ./agent-teams.md
- title: Claude Code on Amazon Bedrock - Claude Code Docs
  path: ./amazon-bedrock.md
- title: Track team usage with analytics - Claude Code Docs
  path: ./analytics.md
- title: Authentication - Claude Code Docs
  path: ./authentication.md
- title: Best Practices for Claude Code - Claude Code Docs
  path: ./best-practices.md
- title: Changelog - Claude Code Docs
  path: ./changelog.md
- title: Push events into a running session with channels - Claude Code Docs
  path: ./channels.md
- title: Channels reference - Claude Code Docs
  path: ./channels-reference.md
- title: Checkpointing - Claude Code Docs
  path: ./checkpointing.md
- title: Use Claude Code with Chrome (beta) - Claude Code Docs
  path: ./chrome.md
- title: Use Claude Code on the web - Claude Code Docs
  path: ./claude-code-on-the-web.md
- title: Explore the .claude directory - Claude Code Docs
  path: ./claude-directory.md
- title: Code Review - Claude Code Docs
  path: ./code-review.md
- title: Commands - Claude Code Docs
  path: ./commands.md
- title: Common workflows - Claude Code Docs
  path: ./common-workflows.md
- title: Let Claude use your computer from the CLI - Claude Code Docs
  path: ./computer-use.md
- title: Explore the context window - Claude Code Docs
  path: ./context-window.md
- title: Manage costs effectively - Claude Code Docs
  path: ./costs.md
- title: Data usage - Claude Code Docs
  path: ./data-usage.md
- title: Use Claude Code Desktop - Claude Code Docs
  path: ./desktop.md
- title: Get started with the desktop app - Claude Code Docs
  path: ./desktop-quickstart.md
- title: Schedule recurring tasks in Claude Code Desktop - Claude Code Docs
  path: ./desktop-scheduled-tasks.md
- title: Development containers - Claude Code Docs
  path: ./devcontainer.md
- title: Discover and install prebuilt plugins through marketplaces - Claude Code
    Docs
  path: ./discover-plugins.md
- title: Environment variables - Claude Code Docs
  path: ./env-vars.md
- title: Error reference - Claude Code Docs
  path: ./errors.md
- title: Speed up responses with fast mode - Claude Code Docs
  path: ./fast-mode.md
- title: Extend Claude Code - Claude Code Docs
  path: ./features-overview.md
- title: Fullscreen rendering - Claude Code Docs
  path: ./fullscreen.md
- title: Claude Code GitHub Actions - Claude Code Docs
  path: ./github-actions.md
---
[Skip to main content](./cli-reference.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

⌘KAsk AI

Search...

Navigation

Reference

CLI reference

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

*   [CLI commands](./cli-reference.md)
    
*   [CLI flags](./cli-reference.md)
    
*   [System prompt flags](./cli-reference.md)
    
*   [See also](./cli-reference.md)
    

[​](./cli-reference.md)

CLI commands
-------------------------------------------------------------------------------

You can start sessions, pipe content, resume conversations, and manage updates with these commands:

| Command | Description | Example |
| --- | --- | --- |
| `claude` | Start interactive session | `claude` |
| `claude "query"` | Start interactive session with initial prompt | `claude "explain this project"` |
| `claude -p "query"` | Query via SDK, then exit | `claude -p "explain this function"` |
| `cat file \| claude -p "query"` | Process piped content | `cat logs.txt \| claude -p "explain"` |
| `claude -c` | Continue most recent conversation in current directory | `claude -c` |
| `claude -c -p "query"` | Continue via SDK | `claude -c -p "Check for type errors"` |
| `claude -r "<session>" "query"` | Resume session by ID or name | `claude -r "auth-refactor" "Finish this PR"` |
| `claude update` | Update to latest version | `claude update` |
| `claude auth login` | Sign in to your Anthropic account. Use `--email` to pre-fill your email address, `--sso` to force SSO authentication, and `--console` to sign in with Anthropic Console for API usage billing instead of a Claude subscription | `claude auth login --console` |
| `claude auth logout` | Log out from your Anthropic account | `claude auth logout` |
| `claude auth status` | Show authentication status as JSON. Use `--text` for human-readable output. Exits with code 0 if logged in, 1 if not | `claude auth status` |
| `claude agents` | List all configured [subagents](https://code.claude.com/docs/en/sub-agents)<br>, grouped by source | `claude agents` |
| `claude auto-mode defaults` | Print the built-in [auto mode](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode)<br> classifier rules as JSON. Use `claude auto-mode config` to see your effective config with settings applied | `claude auto-mode defaults > rules.json` |
| `claude mcp` | Configure Model Context Protocol (MCP) servers | See the [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)<br>. |
| `claude plugin` | Manage Claude Code [plugins](https://code.claude.com/docs/en/plugins)<br>. Alias: `claude plugins`. See [plugin reference](https://code.claude.com/docs/en/plugins-reference#cli-commands-reference)<br> for subcommands | `claude plugin install code-review@claude-plugins-official` |
| `claude remote-control` | Start a [Remote Control](https://code.claude.com/docs/en/remote-control)<br> server to control Claude Code from Claude.ai or the Claude app. Runs in server mode (no local interactive session). See [Server mode flags](https://code.claude.com/docs/en/remote-control#start-a-remote-control-session) | `claude remote-control --name "My Project"` |
| `claude setup-token` | Generate a long-lived OAuth token for CI and scripts. Prints the token to the terminal without saving it. Requires a Claude subscription. See [Generate a long-lived token](./authentication.md) | `claude setup-token` |

If you mistype a subcommand, Claude Code suggests the closest match and exits without starting a session. For example, `claude udpate` prints `Did you mean claude update?`.

[​](./cli-reference.md)

CLI flags
-------------------------------------------------------------------------

Customize Claude Code’s behavior with these command-line flags. `claude --help` does not list every flag, so a flag’s absence from `--help` does not mean it is unavailable.

| Flag | Description | Example |
| --- | --- | --- |
| `--add-dir` | Add additional working directories for Claude to read and edit files. Grants file access; most `.claude/` configuration is [not discovered](https://code.claude.com/docs/en/permissions#additional-directories-grant-file-access-not-configuration)<br> from these directories. Validates each path exists as a directory | `claude --add-dir ../apps ../lib` |
| `--agent` | Specify an agent for the current session (overrides the `agent` setting) | `claude --agent my-custom-agent` |
| `--agents` | Define custom subagents dynamically via JSON. Uses the same field names as subagent [frontmatter](https://code.claude.com/docs/en/sub-agents#supported-frontmatter-fields)<br>, plus a `prompt` field for the agent’s instructions | `claude --agents '{"reviewer":{"description":"Reviews code","prompt":"You are a code reviewer"}}'` |
| `--allow-dangerously-skip-permissions` | Add `bypassPermissions` to the `Shift+Tab` mode cycle without starting in it. Lets you begin in a different mode like `plan` and switch to `bypassPermissions` later. See [permission modes](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode) | `claude --permission-mode plan --allow-dangerously-skip-permissions` |
| `--allowedTools` | Tools that execute without prompting for permission. See [permission rule syntax](https://code.claude.com/docs/en/settings#permission-rule-syntax)<br> for pattern matching. To restrict which tools are available, use `--tools` instead | `"Bash(git log *)" "Bash(git diff *)" "Read"` |
| `--append-system-prompt` | Append custom text to the end of the default system prompt | `claude --append-system-prompt "Always use TypeScript"` |
| `--append-system-prompt-file` | Load additional system prompt text from a file and append to the default prompt | `claude --append-system-prompt-file ./extra-rules.txt` |
| `--bare` | Minimal mode: skip auto-discovery of hooks, skills, plugins, MCP servers, auto memory, and CLAUDE.md so scripted calls start faster. Claude has access to Bash, file read, and file edit tools. Sets [`CLAUDE_CODE_SIMPLE`](./env-vars.md)<br>. See [bare mode](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode) | `claude --bare -p "query"` |
| `--betas` | Beta headers to include in API requests (API key users only) | `claude --betas interleaved-thinking` |
| `--channels` | (Research preview) MCP servers whose [channel](./channels.md)<br> notifications Claude should listen for in this session. Space-separated list of `plugin:<name>@<marketplace>` entries. Requires Claude.ai authentication | `claude --channels plugin:my-notifier@my-marketplace` |
| `--chrome` | Enable [Chrome browser integration](./chrome.md)<br> for web automation and testing | `claude --chrome` |
| `--continue`, `-c` | Load the most recent conversation in the current directory | `claude --continue` |
| `--dangerously-load-development-channels` | Enable [channels](./channels-reference.md)<br> that are not on the approved allowlist, for local development. Accepts `plugin:<name>@<marketplace>` and `server:<name>` entries. Prompts for confirmation | `claude --dangerously-load-development-channels server:webhook` |
| `--dangerously-skip-permissions` | Skip permission prompts. Equivalent to `--permission-mode bypassPermissions`. See [permission modes](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode)<br> for what this does and does not skip | `claude --dangerously-skip-permissions` |
| `--debug` | Enable debug mode with optional category filtering (for example, `"api,hooks"` or `"!statsig,!file"`) | `claude --debug "api,mcp"` |
| `--debug-file <path>` | Write debug logs to a specific file path. Implicitly enables debug mode. Takes precedence over `CLAUDE_CODE_DEBUG_LOGS_DIR` | `claude --debug-file /tmp/claude-debug.log` |
| `--disable-slash-commands` | Disable all skills and commands for this session | `claude --disable-slash-commands` |
| `--disallowedTools` | Tools that are removed from the model’s context and cannot be used | `"Bash(git log *)" "Bash(git diff *)" "Edit"` |
| `--effort` | Set the [effort level](https://code.claude.com/docs/en/model-config#adjust-effort-level)<br> for the current session. Options: `low`, `medium`, `high`, `xhigh`, `max`; available levels depend on the model. Session-scoped and does not persist to settings | `claude --effort high` |
| `--enable-auto-mode` | Removed in v2.1.111. Auto mode is now in the `Shift+Tab` cycle by default; use `--permission-mode auto` to start in it | `claude --permission-mode auto` |
| `--exclude-dynamic-system-prompt-sections` | Move per-machine sections from the system prompt (working directory, environment info, memory paths, git status) into the first user message. Improves prompt-cache reuse across different users and machines running the same task. Only applies with the default system prompt; ignored when `--system-prompt` or `--system-prompt-file` is set. Use with `-p` for scripted, multi-user workloads | `claude -p --exclude-dynamic-system-prompt-sections "query"` |
| `--fallback-model` | Enable automatic fallback to specified model when default model is overloaded (print mode only) | `claude -p --fallback-model sonnet "query"` |
| `--fork-session` | When resuming, create a new session ID instead of reusing the original (use with `--resume` or `--continue`) | `claude --resume abc123 --fork-session` |
| `--from-pr` | Resume sessions linked to a specific GitHub PR. Accepts a PR number or URL. Sessions are automatically linked when created via `gh pr create` | `claude --from-pr 123` |
| `--ide` | Automatically connect to IDE on startup if exactly one valid IDE is available | `claude --ide` |
| `--init` | Run initialization hooks and start interactive mode | `claude --init` |
| `--init-only` | Run initialization hooks and exit (no interactive session) | `claude --init-only` |
| `--include-hook-events` | Include all hook lifecycle events in the output stream. Requires `--output-format stream-json` | `claude -p --output-format stream-json --include-hook-events "query"` |
| `--include-partial-messages` | Include partial streaming events in output. Requires `--print` and `--output-format stream-json` | `claude -p --output-format stream-json --include-partial-messages "query"` |
| `--input-format` | Specify input format for print mode (options: `text`, `stream-json`) | `claude -p --output-format json --input-format stream-json` |
| `--json-schema` | Get validated JSON output matching a JSON Schema after agent completes its workflow (print mode only, see [structured outputs](./agent-sdk/structured-outputs.md)<br>) | `claude -p --json-schema '{"type":"object","properties":{...}}' "query"` |
| `--maintenance` | Run maintenance hooks and start interactive mode | `claude --maintenance` |
| `--max-budget-usd` | Maximum dollar amount to spend on API calls before stopping (print mode only) | `claude -p --max-budget-usd 5.00 "query"` |
| `--max-turns` | Limit the number of agentic turns (print mode only). Exits with an error when the limit is reached. No limit by default | `claude -p --max-turns 3 "query"` |
| `--mcp-config` | Load MCP servers from JSON files or strings (space-separated) | `claude --mcp-config ./mcp.json` |
| `--model` | Sets the model for the current session with an alias for the latest model (`sonnet` or `opus`) or a model’s full name | `claude --model claude-sonnet-4-6` |
| `--name`, `-n` | Set a display name for the session, shown in `/resume` and the terminal title. You can resume a named session with `claude --resume <name>`.  <br>  <br>[`/rename`](./commands.md)<br> changes the name mid-session and also shows it on the prompt bar | `claude -n "my-feature-work"` |
| `--no-chrome` | Disable [Chrome browser integration](./chrome.md)<br> for this session | `claude --no-chrome` |
| `--no-session-persistence` | Disable session persistence so sessions are not saved to disk and cannot be resumed (print mode only) | `claude -p --no-session-persistence "query"` |
| `--output-format` | Specify output format for print mode (options: `text`, `json`, `stream-json`) | `claude -p "query" --output-format json` |
| `--permission-mode` | Begin in a specified [permission mode](https://code.claude.com/docs/en/permission-modes)<br>. Accepts `default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, or `bypassPermissions`. Overrides `defaultMode` from settings files | `claude --permission-mode plan` |
| `--permission-prompt-tool` | Specify an MCP tool to handle permission prompts in non-interactive mode | `claude -p --permission-prompt-tool mcp_auth_tool "query"` |
| `--plugin-dir` | Load plugins from a directory for this session only. Each flag takes one path. Repeat the flag for multiple directories: `--plugin-dir A --plugin-dir B` | `claude --plugin-dir ./my-plugins` |
| `--print`, `-p` | Print response without interactive mode (see [Agent SDK documentation](./agent-sdk/overview.md)<br> for programmatic usage details) | `claude -p "query"` |
| `--remote` | Create a new [web session](./claude-code-on-the-web.md)<br> on claude.ai with the provided task description | `claude --remote "Fix the login bug"` |
| `--remote-control`, `--rc` | Start an interactive session with [Remote Control](https://code.claude.com/docs/en/remote-control#start-a-remote-control-session)<br> enabled so you can also control it from claude.ai or the Claude app. Optionally pass a name for the session | `claude --remote-control "My Project"` |
| `--remote-control-session-name-prefix <prefix>` | Prefix for auto-generated [Remote Control](https://code.claude.com/docs/en/remote-control)<br> session names when no explicit name is set. Defaults to your machine’s hostname, producing names like `myhost-graceful-unicorn`. Set `CLAUDE_REMOTE_CONTROL_SESSION_NAME_PREFIX` for the same effect | `claude remote-control --remote-control-session-name-prefix dev-box` |
| `--replay-user-messages` | Re-emit user messages from stdin back on stdout for acknowledgment. Requires `--input-format stream-json` and `--output-format stream-json` | `claude -p --input-format stream-json --output-format stream-json --replay-user-messages` |
| `--resume`, `-r` | Resume a specific session by ID or name, or show an interactive picker to choose a session | `claude --resume auth-refactor` |
| `--session-id` | Use a specific session ID for the conversation (must be a valid UUID) | `claude --session-id "550e8400-e29b-41d4-a716-446655440000"` |
| `--setting-sources` | Comma-separated list of setting sources to load (`user`, `project`, `local`) | `claude --setting-sources user,project` |
| `--settings` | Path to a settings JSON file or a JSON string to load additional settings from | `claude --settings ./settings.json` |
| `--strict-mcp-config` | Only use MCP servers from `--mcp-config`, ignoring all other MCP configurations | `claude --strict-mcp-config --mcp-config ./mcp.json` |
| `--system-prompt` | Replace the entire system prompt with custom text | `claude --system-prompt "You are a Python expert"` |
| `--system-prompt-file` | Load system prompt from a file, replacing the default prompt | `claude --system-prompt-file ./custom-prompt.txt` |
| `--teleport` | Resume a [web session](./claude-code-on-the-web.md)<br> in your local terminal | `claude --teleport` |
| `--teammate-mode` | Set how [agent team](./agent-teams.md)<br> teammates display: `auto` (default), `in-process`, or `tmux`. See [Choose a display mode](./agent-teams.md) | `claude --teammate-mode in-process` |
| `--tmux` | Create a tmux session for the worktree. Requires `--worktree`. Uses iTerm2 native panes when available; pass `--tmux=classic` for traditional tmux | `claude -w feature-auth --tmux` |
| `--tools` | Restrict which built-in tools Claude can use. Use `""` to disable all, `"default"` for all, or tool names like `"Bash,Edit,Read"` | `claude --tools "Bash,Edit,Read"` |
| `--verbose` | Enable verbose logging, shows full turn-by-turn output | `claude --verbose` |
| `--version`, `-v` | Output the version number | `claude -v` |
| `--worktree`, `-w` | Start Claude in an isolated [git worktree](./common-workflows.md)<br> at `<repo>/.claude/worktrees/<name>`. If no name is given, one is auto-generated | `claude -w feature-auth` |

### 

[​](./cli-reference.md)

System prompt flags

Claude Code provides four flags for customizing the system prompt. All four work in both interactive and non-interactive modes.

| Flag | Behavior | Example |
| --- | --- | --- |
| `--system-prompt` | Replaces the entire default prompt | `claude --system-prompt "You are a Python expert"` |
| `--system-prompt-file` | Replaces with file contents | `claude --system-prompt-file ./prompts/review.txt` |
| `--append-system-prompt` | Appends to the default prompt | `claude --append-system-prompt "Always use TypeScript"` |
| `--append-system-prompt-file` | Appends file contents to the default prompt | `claude --append-system-prompt-file ./style-rules.txt` |

`--system-prompt` and `--system-prompt-file` are mutually exclusive. The append flags can be combined with either replacement flag. For most use cases, use an append flag. Appending preserves Claude Code’s built-in capabilities while adding your requirements. Use a replacement flag only when you need complete control over the system prompt.

[​](./cli-reference.md)

See also
-----------------------------------------------------------------------

*   [Chrome extension](./chrome.md)
     - Browser automation and web testing
*   [Interactive mode](https://code.claude.com/docs/en/interactive-mode)
     - Shortcuts, input modes, and interactive features
*   [Quickstart guide](https://code.claude.com/docs/en/quickstart)
     - Getting started with Claude Code
*   [Common workflows](./common-workflows.md)
     - Advanced workflows and patterns
*   [Settings](https://code.claude.com/docs/en/settings)
     - Configuration options
*   [Agent SDK documentation](./agent-sdk/overview.md)
     - Programmatic usage and integrations

Was this page helpful?

YesNo

[Commands](./commands.md)

⌘I

Assistant

Responses are generated using AI and may contain mistakes.

<!-- LLM NAVIGATION: This page is part of a knowledge graph.
See frontmatter for links_to (outgoing) and links_from (incoming).
Use relative paths to traverse the graph. -->

<!-- LLM Navigation
Related pages (outgoing):
  - ./agent-sdk/overview.md
  - ./agent-sdk/structured-outputs.md
  - ./agent-teams.md
  - ./authentication.md
  - ./channels-reference.md
  - ./channels.md
  - ./chrome.md
  - ./claude-code-on-the-web.md
  - ./commands.md
  - ./common-workflows.md
  - ./env-vars.md
Pages linking here:
  - How the agent loop works - Claude Code Docs: ./agent-sdk/agent-loop.md
  - Use Claude Code features in the SDK - Claude Code Docs: ./agent-sdk/claude-code-features.md
  - Track cost and usage - Claude Code Docs: ./agent-sdk/cost-tracking.md
  - Give Claude custom tools - Claude Code Docs: ./agent-sdk/custom-tools.md
  - Rewind file changes with checkpointing - Claude Code Docs: ./agent-sdk/file-checkpointing.md
  - Intercept and control agent behavior with hooks - Claude Code Docs: ./agent-sdk/hooks.md
  - Hosting the Agent SDK - Claude Code Docs: ./agent-sdk/hosting.md
  - Connect to external tools with MCP - Claude Code Docs: ./agent-sdk/mcp.md
  - Migrate to Claude Agent SDK - Claude Code Docs: ./agent-sdk/migration-guide.md
  - Modifying system prompts - Claude Code Docs: ./agent-sdk/modifying-system-prompts.md
  - Observability with OpenTelemetry - Claude Code Docs: ./agent-sdk/observability.md
  - Agent SDK overview - Claude Code Docs: ./agent-sdk/overview.md
  - Configure permissions - Claude Code Docs: ./agent-sdk/permissions.md
  - Plugins in the SDK - Claude Code Docs: ./agent-sdk/plugins.md
  - Agent SDK reference - Python - Claude Code Docs: ./agent-sdk/python.md
  - Quickstart - Claude Code Docs: ./agent-sdk/quickstart.md
  - Securely deploying AI agents - Claude Code Docs: ./agent-sdk/secure-deployment.md
  - Work with sessions - Claude Code Docs: ./agent-sdk/sessions.md
  - Agent Skills in the SDK - Claude Code Docs: ./agent-sdk/skills.md
  - Slash Commands in the SDK - Claude Code Docs: ./agent-sdk/slash-commands.md
  - Stream responses in real-time - Claude Code Docs: ./agent-sdk/streaming-output.md
  - Streaming Input - Claude Code Docs: ./agent-sdk/streaming-vs-single-mode.md
  - Get structured output from agents - Claude Code Docs: ./agent-sdk/structured-outputs.md
  - Subagents in the SDK - Claude Code Docs: ./agent-sdk/subagents.md
  - Todo Lists - Claude Code Docs: ./agent-sdk/todo-tracking.md
  - Scale to many tools with tool search - Claude Code Docs: ./agent-sdk/tool-search.md
  - Agent SDK reference - TypeScript - Claude Code Docs: ./agent-sdk/typescript.md
  - TypeScript SDK V2 interface (preview) - Claude Code Docs: ./agent-sdk/typescript-v2-preview.md
  - Handle approvals and user input - Claude Code Docs: ./agent-sdk/user-input.md
  - Orchestrate teams of Claude Code sessions - Claude Code Docs: ./agent-teams.md
  - Claude Code on Amazon Bedrock - Claude Code Docs: ./amazon-bedrock.md
  - Track team usage with analytics - Claude Code Docs: ./analytics.md
  - Authentication - Claude Code Docs: ./authentication.md
  - Best Practices for Claude Code - Claude Code Docs: ./best-practices.md
  - Changelog - Claude Code Docs: ./changelog.md
  - Push events into a running session with channels - Claude Code Docs: ./channels.md
  - Channels reference - Claude Code Docs: ./channels-reference.md
  - Checkpointing - Claude Code Docs: ./checkpointing.md
  - Use Claude Code with Chrome (beta) - Claude Code Docs: ./chrome.md
  - Use Claude Code on the web - Claude Code Docs: ./claude-code-on-the-web.md
  - Explore the .claude directory - Claude Code Docs: ./claude-directory.md
  - Code Review - Claude Code Docs: ./code-review.md
  - Commands - Claude Code Docs: ./commands.md
  - Common workflows - Claude Code Docs: ./common-workflows.md
  - Let Claude use your computer from the CLI - Claude Code Docs: ./computer-use.md
  - Explore the context window - Claude Code Docs: ./context-window.md
  - Manage costs effectively - Claude Code Docs: ./costs.md
  - Data usage - Claude Code Docs: ./data-usage.md
  - Use Claude Code Desktop - Claude Code Docs: ./desktop.md
  - Get started with the desktop app - Claude Code Docs: ./desktop-quickstart.md
  - Schedule recurring tasks in Claude Code Desktop - Claude Code Docs: ./desktop-scheduled-tasks.md
  - Development containers - Claude Code Docs: ./devcontainer.md
  - Discover and install prebuilt plugins through marketplaces - Claude Code Docs: ./discover-plugins.md
  - Environment variables - Claude Code Docs: ./env-vars.md
  - Error reference - Claude Code Docs: ./errors.md
  - Speed up responses with fast mode - Claude Code Docs: ./fast-mode.md
  - Extend Claude Code - Claude Code Docs: ./features-overview.md
  - Fullscreen rendering - Claude Code Docs: ./fullscreen.md
  - Claude Code GitHub Actions - Claude Code Docs: ./github-actions.md
-->
