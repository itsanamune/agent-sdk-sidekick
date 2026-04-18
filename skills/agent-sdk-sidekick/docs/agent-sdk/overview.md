---
title: Agent SDK overview - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/agent-sdk/overview
description: Build production AI agents with Claude Code as a library
crawled_at: '2026-04-18T15:30:01.005082+00:00'
links_to:
- ../amazon-bedrock.md
- ../cli-reference.md
- ./hooks.md
- ./mcp.md
- ./migration-guide.md
- ./modifying-system-prompts.md
- ./permissions.md
- ./plugins.md
- ./python.md
- ./quickstart.md
- ./sessions.md
- ./skills.md
- ./slash-commands.md
- ./subagents.md
- ./typescript.md
- ./user-input.md
links_from:
- title: How the agent loop works - Claude Code Docs
  path: ./agent-loop.md
- title: Use Claude Code features in the SDK - Claude Code Docs
  path: ./claude-code-features.md
- title: Track cost and usage - Claude Code Docs
  path: ./cost-tracking.md
- title: Give Claude custom tools - Claude Code Docs
  path: ./custom-tools.md
- title: Rewind file changes with checkpointing - Claude Code Docs
  path: ./file-checkpointing.md
- title: Intercept and control agent behavior with hooks - Claude Code Docs
  path: ./hooks.md
- title: Hosting the Agent SDK - Claude Code Docs
  path: ./hosting.md
- title: Connect to external tools with MCP - Claude Code Docs
  path: ./mcp.md
- title: Migrate to Claude Agent SDK - Claude Code Docs
  path: ./migration-guide.md
- title: Modifying system prompts - Claude Code Docs
  path: ./modifying-system-prompts.md
- title: Observability with OpenTelemetry - Claude Code Docs
  path: ./observability.md
- title: Configure permissions - Claude Code Docs
  path: ./permissions.md
- title: Plugins in the SDK - Claude Code Docs
  path: ./plugins.md
- title: Agent SDK reference - Python - Claude Code Docs
  path: ./python.md
- title: Quickstart - Claude Code Docs
  path: ./quickstart.md
- title: Securely deploying AI agents - Claude Code Docs
  path: ./secure-deployment.md
- title: Work with sessions - Claude Code Docs
  path: ./sessions.md
- title: Agent Skills in the SDK - Claude Code Docs
  path: ./skills.md
- title: Slash Commands in the SDK - Claude Code Docs
  path: ./slash-commands.md
- title: Stream responses in real-time - Claude Code Docs
  path: ./streaming-output.md
- title: Streaming Input - Claude Code Docs
  path: ./streaming-vs-single-mode.md
- title: Get structured output from agents - Claude Code Docs
  path: ./structured-outputs.md
- title: Subagents in the SDK - Claude Code Docs
  path: ./subagents.md
- title: Todo Lists - Claude Code Docs
  path: ./todo-tracking.md
- title: Scale to many tools with tool search - Claude Code Docs
  path: ./tool-search.md
- title: Agent SDK reference - TypeScript - Claude Code Docs
  path: ./typescript.md
- title: TypeScript SDK V2 interface (preview) - Claude Code Docs
  path: ./typescript-v2-preview.md
- title: Handle approvals and user input - Claude Code Docs
  path: ./user-input.md
- title: Orchestrate teams of Claude Code sessions - Claude Code Docs
  path: ../agent-teams.md
- title: Claude Code on Amazon Bedrock - Claude Code Docs
  path: ../amazon-bedrock.md
- title: Track team usage with analytics - Claude Code Docs
  path: ../analytics.md
- title: Authentication - Claude Code Docs
  path: ../authentication.md
- title: Best Practices for Claude Code - Claude Code Docs
  path: ../best-practices.md
- title: Changelog - Claude Code Docs
  path: ../changelog.md
- title: Push events into a running session with channels - Claude Code Docs
  path: ../channels.md
- title: Channels reference - Claude Code Docs
  path: ../channels-reference.md
- title: Checkpointing - Claude Code Docs
  path: ../checkpointing.md
- title: Use Claude Code with Chrome (beta) - Claude Code Docs
  path: ../chrome.md
- title: Use Claude Code on the web - Claude Code Docs
  path: ../claude-code-on-the-web.md
- title: Explore the .claude directory - Claude Code Docs
  path: ../claude-directory.md
- title: CLI reference - Claude Code Docs
  path: ../cli-reference.md
- title: Code Review - Claude Code Docs
  path: ../code-review.md
- title: Commands - Claude Code Docs
  path: ../commands.md
- title: Common workflows - Claude Code Docs
  path: ../common-workflows.md
- title: Let Claude use your computer from the CLI - Claude Code Docs
  path: ../computer-use.md
- title: Explore the context window - Claude Code Docs
  path: ../context-window.md
- title: Manage costs effectively - Claude Code Docs
  path: ../costs.md
- title: Data usage - Claude Code Docs
  path: ../data-usage.md
- title: Use Claude Code Desktop - Claude Code Docs
  path: ../desktop.md
- title: Get started with the desktop app - Claude Code Docs
  path: ../desktop-quickstart.md
- title: Schedule recurring tasks in Claude Code Desktop - Claude Code Docs
  path: ../desktop-scheduled-tasks.md
- title: Development containers - Claude Code Docs
  path: ../devcontainer.md
- title: Discover and install prebuilt plugins through marketplaces - Claude Code
    Docs
  path: ../discover-plugins.md
- title: Environment variables - Claude Code Docs
  path: ../env-vars.md
- title: Error reference - Claude Code Docs
  path: ../errors.md
- title: Speed up responses with fast mode - Claude Code Docs
  path: ../fast-mode.md
- title: Extend Claude Code - Claude Code Docs
  path: ../features-overview.md
- title: Fullscreen rendering - Claude Code Docs
  path: ../fullscreen.md
- title: Claude Code GitHub Actions - Claude Code Docs
  path: ../github-actions.md
---
[Skip to main content](./overview.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl KAsk AI

Search...

Navigation

Agent SDK

Agent SDK overview

[Getting started](https://code.claude.com/docs/en/overview)
[Build with Claude Code](https://code.claude.com/docs/en/sub-agents)
[Deployment](https://code.claude.com/docs/en/third-party-integrations)
[Administration](https://code.claude.com/docs/en/setup)
[Configuration](https://code.claude.com/docs/en/settings)
[Reference](../cli-reference.md)
[Agent SDK](./overview.md)
[What's New](https://code.claude.com/docs/en/whats-new)
[Resources](https://code.claude.com/docs/en/legal-and-compliance)

On this page

*   [Get started](./overview.md)
    
*   [Capabilities](./overview.md)
    
*   [Claude Code features](./overview.md)
    
*   [Compare the Agent SDK to other Claude tools](./overview.md)
    
*   [Changelog](./overview.md)
    
*   [Reporting bugs](./overview.md)
    
*   [Branding guidelines](./overview.md)
    
*   [License and terms](./overview.md)
    
*   [Next steps](./overview.md)
    

The Claude Code SDK has been renamed to the Claude Agent SDK. If you’re migrating from the old SDK, see the [Migration Guide](./migration-guide.md)
.

Build AI agents that autonomously read files, run commands, search the web, edit code, and more. The Agent SDK gives you the same tools, agent loop, and context management that power Claude Code, programmable in Python and TypeScript.

Opus 4.7 (`claude-opus-4-7`) requires Agent SDK v0.2.111 or later. If you see a `thinking.type.enabled` API error, see [Troubleshooting](./quickstart.md)
.

Python

TypeScript

    import asyncio
    from claude_agent_sdk import query, ClaudeAgentOptions
    
    
    async def main():
        async for message in query(
            prompt="Find and fix the bug in auth.py",
            options=ClaudeAgentOptions(allowed_tools=["Read", "Edit", "Bash"]),
        ):
            print(message)  # Claude reads the file, finds the bug, edits it
    
    
    asyncio.run(main())
    

The Agent SDK includes built-in tools for reading files, running commands, and editing code, so your agent can start working immediately without you implementing tool execution. Dive into the quickstart or explore real agents built with the SDK:

[Quickstart\
----------\
\
Build a bug-fixing agent in minutes](./quickstart.md)

[Example agents\
--------------\
\
Email assistant, research agent, and more](https://github.com/anthropics/claude-agent-sdk-demos)

[​](./overview.md)

Get started
----------------------------------------------------------------------------------

1

[](./overview.md)

Install the SDK

*   TypeScript
    
*   Python
    

    npm install @anthropic-ai/claude-agent-sdk
    

    pip install claude-agent-sdk
    

The TypeScript SDK bundles a native Claude Code binary for your platform as an optional dependency, so you don’t need to install Claude Code separately.

2

[](./overview.md)

Set your API key

Get an API key from the [Console](https://platform.claude.com/)
, then set it as an environment variable:

    export ANTHROPIC_API_KEY=your-api-key
    

The SDK also supports authentication via third-party API providers:

*   **Amazon Bedrock**: set `CLAUDE_CODE_USE_BEDROCK=1` environment variable and configure AWS credentials
*   **Google Vertex AI**: set `CLAUDE_CODE_USE_VERTEX=1` environment variable and configure Google Cloud credentials
*   **Microsoft Azure**: set `CLAUDE_CODE_USE_FOUNDRY=1` environment variable and configure Azure credentials

See the setup guides for [Bedrock](../amazon-bedrock.md)
, [Vertex AI](https://code.claude.com/docs/en/google-vertex-ai)
, or [Azure AI Foundry](https://code.claude.com/docs/en/microsoft-foundry)
 for details.

Unless previously approved, Anthropic does not allow third party developers to offer claude.ai login or rate limits for their products, including agents built on the Claude Agent SDK. Please use the API key authentication methods described in this document instead.

3

[](./overview.md)

Run your first agent

This example creates an agent that lists files in your current directory using built-in tools.

Python

TypeScript

    import asyncio
    from claude_agent_sdk import query, ClaudeAgentOptions
    
    
    async def main():
        async for message in query(
            prompt="What files are in this directory?",
            options=ClaudeAgentOptions(allowed_tools=["Bash", "Glob"]),
        ):
            if hasattr(message, "result"):
                print(message.result)
    
    
    asyncio.run(main())
    

**Ready to build?** Follow the [Quickstart](./quickstart.md)
 to create an agent that finds and fixes bugs in minutes.

[​](./overview.md)

Capabilities
------------------------------------------------------------------------------------

Everything that makes Claude Code powerful is available in the SDK:

*   Built-in tools
    
*   Hooks
    
*   Subagents
    
*   MCP
    
*   Permissions
    
*   Sessions
    

Your agent can read files, run commands, and search codebases out of the box. Key tools include:

| Tool | What it does |
| --- | --- |
| **Read** | Read any file in the working directory |
| **Write** | Create new files |
| **Edit** | Make precise edits to existing files |
| **Bash** | Run terminal commands, scripts, git operations |
| **Monitor** | Watch a background script and react to each output line as an event |
| **Glob** | Find files by pattern (`**/*.ts`, `src/**/*.py`) |
| **Grep** | Search file contents with regex |
| **WebSearch** | Search the web for current information |
| **WebFetch** | Fetch and parse web page content |
| **[AskUserQuestion](./user-input.md)<br>** | Ask the user clarifying questions with multiple choice options |

This example creates an agent that searches your codebase for TODO comments:

Python

TypeScript

    import asyncio
    from claude_agent_sdk import query, ClaudeAgentOptions
    
    
    async def main():
        async for message in query(
            prompt="Find all TODO comments and create a summary",
            options=ClaudeAgentOptions(allowed_tools=["Read", "Glob", "Grep"]),
        ):
            if hasattr(message, "result"):
                print(message.result)
    
    
    asyncio.run(main())
    

Run custom code at key points in the agent lifecycle. SDK hooks use callback functions to validate, log, block, or transform agent behavior.**Available hooks:** `PreToolUse`, `PostToolUse`, `Stop`, `SessionStart`, `SessionEnd`, `UserPromptSubmit`, and more.This example logs all file changes to an audit file:

Python

TypeScript

    import asyncio
    from datetime import datetime
    from claude_agent_sdk import query, ClaudeAgentOptions, HookMatcher
    
    
    async def log_file_change(input_data, tool_use_id, context):
        file_path = input_data.get("tool_input", {}).get("file_path", "unknown")
        with open("./audit.log", "a") as f:
            f.write(f"{datetime.now()}: modified {file_path}\n")
        return {}
    
    
    async def main():
        async for message in query(
            prompt="Refactor utils.py to improve readability",
            options=ClaudeAgentOptions(
                permission_mode="acceptEdits",
                hooks={
                    "PostToolUse": [\
                        HookMatcher(matcher="Edit|Write", hooks=[log_file_change])\
                    ]
                },
            ),
        ):
            if hasattr(message, "result"):
                print(message.result)
    
    
    asyncio.run(main())
    

[Learn more about hooks →](./hooks.md)

Spawn specialized agents to handle focused subtasks. Your main agent delegates work, and subagents report back with results.Define custom agents with specialized instructions. Include `Agent` in `allowedTools` since subagents are invoked via the Agent tool:

Python

TypeScript

    import asyncio
    from claude_agent_sdk import query, ClaudeAgentOptions, AgentDefinition
    
    
    async def main():
        async for message in query(
            prompt="Use the code-reviewer agent to review this codebase",
            options=ClaudeAgentOptions(
                allowed_tools=["Read", "Glob", "Grep", "Agent"],
                agents={
                    "code-reviewer": AgentDefinition(
                        description="Expert code reviewer for quality and security reviews.",
                        prompt="Analyze code quality and suggest improvements.",
                        tools=["Read", "Glob", "Grep"],
                    )
                },
            ),
        ):
            if hasattr(message, "result"):
                print(message.result)
    
    
    asyncio.run(main())
    

Messages from within a subagent’s context include a `parent_tool_use_id` field, letting you track which messages belong to which subagent execution.[Learn more about subagents →](./subagents.md)

Connect to external systems via the Model Context Protocol: databases, browsers, APIs, and [hundreds more](https://github.com/modelcontextprotocol/servers)
.This example connects the [Playwright MCP server](https://github.com/microsoft/playwright-mcp)
 to give your agent browser automation capabilities:

Python

TypeScript

    import asyncio
    from claude_agent_sdk import query, ClaudeAgentOptions
    
    
    async def main():
        async for message in query(
            prompt="Open example.com and describe what you see",
            options=ClaudeAgentOptions(
                mcp_servers={
                    "playwright": {"command": "npx", "args": ["@playwright/mcp@latest"]}
                }
            ),
        ):
            if hasattr(message, "result"):
                print(message.result)
    
    
    asyncio.run(main())
    

[Learn more about MCP →](./mcp.md)

Control exactly which tools your agent can use. Allow safe operations, block dangerous ones, or require approval for sensitive actions.

For interactive approval prompts and the `AskUserQuestion` tool, see [Handle approvals and user input](./user-input.md)
.

This example creates a read-only agent that can analyze but not modify code. `allowed_tools` pre-approves `Read`, `Glob`, and `Grep`.

Python

TypeScript

    import asyncio
    from claude_agent_sdk import query, ClaudeAgentOptions
    
    
    async def main():
        async for message in query(
            prompt="Review this code for best practices",
            options=ClaudeAgentOptions(
                allowed_tools=["Read", "Glob", "Grep"],
            ),
        ):
            if hasattr(message, "result"):
                print(message.result)
    
    
    asyncio.run(main())
    

[Learn more about permissions →](./permissions.md)

Maintain context across multiple exchanges. Claude remembers files read, analysis done, and conversation history. Resume sessions later, or fork them to explore different approaches.This example captures the session ID from the first query, then resumes to continue with full context:

Python

TypeScript

    import asyncio
    from claude_agent_sdk import query, ClaudeAgentOptions, SystemMessage, ResultMessage
    
    
    async def main():
        session_id = None
    
        # First query: capture the session ID
        async for message in query(
            prompt="Read the authentication module",
            options=ClaudeAgentOptions(allowed_tools=["Read", "Glob"]),
        ):
            if isinstance(message, SystemMessage) and message.subtype == "init":
                session_id = message.data["session_id"]
    
        # Resume with full context from the first query
        async for message in query(
            prompt="Now find all places that call it",  # "it" = auth module
            options=ClaudeAgentOptions(resume=session_id),
        ):
            if isinstance(message, ResultMessage):
                print(message.result)
    
    
    asyncio.run(main())
    

[Learn more about sessions →](./sessions.md)

### 

[​](./overview.md)

Claude Code features

The SDK also supports Claude Code’s filesystem-based configuration. With default options the SDK loads these from `.claude/` in your working directory and `~/.claude/`. To restrict which sources load, set `setting_sources` (Python) or `settingSources` (TypeScript) in your options.

| Feature | Description | Location |
| --- | --- | --- |
| [Skills](./skills.md) | Specialized capabilities defined in Markdown | `.claude/skills/*/SKILL.md` |
| [Slash commands](./slash-commands.md) | Custom commands for common tasks | `.claude/commands/*.md` |
| [Memory](./modifying-system-prompts.md) | Project context and instructions | `CLAUDE.md` or `.claude/CLAUDE.md` |
| [Plugins](./plugins.md) | Extend with custom commands, agents, and MCP servers | Programmatic via `plugins` option |

[​](./overview.md)

Compare the Agent SDK to other Claude tools
--------------------------------------------------------------------------------------------------------------------------------------------------

The Claude Platform offers multiple ways to build with Claude. Here’s how the Agent SDK fits in:

*   Agent SDK vs Client SDK
    
*   Agent SDK vs Claude Code CLI
    

The [Anthropic Client SDK](https://platform.claude.com/docs/en/api/client-sdks)
 gives you direct API access: you send prompts and implement tool execution yourself. The **Agent SDK** gives you Claude with built-in tool execution.With the Client SDK, you implement a tool loop. With the Agent SDK, Claude handles it:

Python

TypeScript

    # Client SDK: You implement the tool loop
    response = client.messages.create(...)
    while response.stop_reason == "tool_use":
        result = your_tool_executor(response.tool_use)
        response = client.messages.create(tool_result=result, **params)
    
    # Agent SDK: Claude handles tools autonomously
    async for message in query(prompt="Fix the bug in auth.py"):
        print(message)
    

Same capabilities, different interface:

| Use case | Best choice |
| --- | --- |
| Interactive development | CLI |
| CI/CD pipelines | SDK |
| Custom applications | SDK |
| One-off tasks | CLI |
| Production automation | SDK |

Many teams use both: CLI for daily development, SDK for production. Workflows translate directly between them.

[​](./overview.md)

Changelog
------------------------------------------------------------------------------

View the full changelog for SDK updates, bug fixes, and new features:

*   **TypeScript SDK**: [view CHANGELOG.md](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md)
    
*   **Python SDK**: [view CHANGELOG.md](https://github.com/anthropics/claude-agent-sdk-python/blob/main/CHANGELOG.md)
    

[​](./overview.md)

Reporting bugs
----------------------------------------------------------------------------------------

If you encounter bugs or issues with the Agent SDK:

*   **TypeScript SDK**: [report issues on GitHub](https://github.com/anthropics/claude-agent-sdk-typescript/issues)
    
*   **Python SDK**: [report issues on GitHub](https://github.com/anthropics/claude-agent-sdk-python/issues)
    

[​](./overview.md)

Branding guidelines
--------------------------------------------------------------------------------------------------

For partners integrating the Claude Agent SDK, use of Claude branding is optional. When referencing Claude in your product: **Allowed:**

*   “Claude Agent” (preferred for dropdown menus)
*   “Claude” (when within a menu already labeled “Agents”)
*   ” Powered by Claude” (if you have an existing agent name)

**Not permitted:**

*   “Claude Code” or “Claude Code Agent”
*   Claude Code-branded ASCII art or visual elements that mimic Claude Code

Your product should maintain its own branding and not appear to be Claude Code or any Anthropic product. For questions about branding compliance, contact the Anthropic [sales team](https://www.anthropic.com/contact-sales)
.

[​](./overview.md)

License and terms
----------------------------------------------------------------------------------------------

Use of the Claude Agent SDK is governed by [Anthropic’s Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms)
, including when you use it to power products and services that you make available to your own customers and end users, except to the extent a specific component or dependency is covered by a different license as indicated in that component’s LICENSE file.

[​](./overview.md)

Next steps
--------------------------------------------------------------------------------

[Quickstart\
----------\
\
Build an agent that finds and fixes bugs in minutes](./quickstart.md)

[Example agents\
--------------\
\
Email assistant, research agent, and more](https://github.com/anthropics/claude-agent-sdk-demos)

[TypeScript SDK\
--------------\
\
Full TypeScript API reference and examples](./typescript.md)

[Python SDK\
----------\
\
Full Python API reference and examples](./python.md)

Was this page helpful?

YesNo

[Quickstart](./quickstart.md)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

<!-- LLM NAVIGATION: This page is part of a knowledge graph.
See frontmatter for links_to (outgoing) and links_from (incoming).
Use relative paths to traverse the graph. -->

<!-- LLM Navigation
Related pages (outgoing):
  - ../amazon-bedrock.md
  - ../cli-reference.md
  - ./hooks.md
  - ./mcp.md
  - ./migration-guide.md
  - ./modifying-system-prompts.md
  - ./permissions.md
  - ./plugins.md
  - ./python.md
  - ./quickstart.md
  - ./sessions.md
  - ./skills.md
  - ./slash-commands.md
  - ./subagents.md
  - ./typescript.md
  - ./user-input.md
Pages linking here:
  - How the agent loop works - Claude Code Docs: ./agent-loop.md
  - Use Claude Code features in the SDK - Claude Code Docs: ./claude-code-features.md
  - Track cost and usage - Claude Code Docs: ./cost-tracking.md
  - Give Claude custom tools - Claude Code Docs: ./custom-tools.md
  - Rewind file changes with checkpointing - Claude Code Docs: ./file-checkpointing.md
  - Intercept and control agent behavior with hooks - Claude Code Docs: ./hooks.md
  - Hosting the Agent SDK - Claude Code Docs: ./hosting.md
  - Connect to external tools with MCP - Claude Code Docs: ./mcp.md
  - Migrate to Claude Agent SDK - Claude Code Docs: ./migration-guide.md
  - Modifying system prompts - Claude Code Docs: ./modifying-system-prompts.md
  - Observability with OpenTelemetry - Claude Code Docs: ./observability.md
  - Configure permissions - Claude Code Docs: ./permissions.md
  - Plugins in the SDK - Claude Code Docs: ./plugins.md
  - Agent SDK reference - Python - Claude Code Docs: ./python.md
  - Quickstart - Claude Code Docs: ./quickstart.md
  - Securely deploying AI agents - Claude Code Docs: ./secure-deployment.md
  - Work with sessions - Claude Code Docs: ./sessions.md
  - Agent Skills in the SDK - Claude Code Docs: ./skills.md
  - Slash Commands in the SDK - Claude Code Docs: ./slash-commands.md
  - Stream responses in real-time - Claude Code Docs: ./streaming-output.md
  - Streaming Input - Claude Code Docs: ./streaming-vs-single-mode.md
  - Get structured output from agents - Claude Code Docs: ./structured-outputs.md
  - Subagents in the SDK - Claude Code Docs: ./subagents.md
  - Todo Lists - Claude Code Docs: ./todo-tracking.md
  - Scale to many tools with tool search - Claude Code Docs: ./tool-search.md
  - Agent SDK reference - TypeScript - Claude Code Docs: ./typescript.md
  - TypeScript SDK V2 interface (preview) - Claude Code Docs: ./typescript-v2-preview.md
  - Handle approvals and user input - Claude Code Docs: ./user-input.md
  - Orchestrate teams of Claude Code sessions - Claude Code Docs: ../agent-teams.md
  - Claude Code on Amazon Bedrock - Claude Code Docs: ../amazon-bedrock.md
  - Track team usage with analytics - Claude Code Docs: ../analytics.md
  - Authentication - Claude Code Docs: ../authentication.md
  - Best Practices for Claude Code - Claude Code Docs: ../best-practices.md
  - Changelog - Claude Code Docs: ../changelog.md
  - Push events into a running session with channels - Claude Code Docs: ../channels.md
  - Channels reference - Claude Code Docs: ../channels-reference.md
  - Checkpointing - Claude Code Docs: ../checkpointing.md
  - Use Claude Code with Chrome (beta) - Claude Code Docs: ../chrome.md
  - Use Claude Code on the web - Claude Code Docs: ../claude-code-on-the-web.md
  - Explore the .claude directory - Claude Code Docs: ../claude-directory.md
  - CLI reference - Claude Code Docs: ../cli-reference.md
  - Code Review - Claude Code Docs: ../code-review.md
  - Commands - Claude Code Docs: ../commands.md
  - Common workflows - Claude Code Docs: ../common-workflows.md
  - Let Claude use your computer from the CLI - Claude Code Docs: ../computer-use.md
  - Explore the context window - Claude Code Docs: ../context-window.md
  - Manage costs effectively - Claude Code Docs: ../costs.md
  - Data usage - Claude Code Docs: ../data-usage.md
  - Use Claude Code Desktop - Claude Code Docs: ../desktop.md
  - Get started with the desktop app - Claude Code Docs: ../desktop-quickstart.md
  - Schedule recurring tasks in Claude Code Desktop - Claude Code Docs: ../desktop-scheduled-tasks.md
  - Development containers - Claude Code Docs: ../devcontainer.md
  - Discover and install prebuilt plugins through marketplaces - Claude Code Docs: ../discover-plugins.md
  - Environment variables - Claude Code Docs: ../env-vars.md
  - Error reference - Claude Code Docs: ../errors.md
  - Speed up responses with fast mode - Claude Code Docs: ../fast-mode.md
  - Extend Claude Code - Claude Code Docs: ../features-overview.md
  - Fullscreen rendering - Claude Code Docs: ../fullscreen.md
  - Claude Code GitHub Actions - Claude Code Docs: ../github-actions.md
-->
