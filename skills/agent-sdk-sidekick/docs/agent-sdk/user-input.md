---
title: Handle approvals and user input - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/agent-sdk/user-input
description: Surface Claude's approval requests and clarifying questions to users,
  then return their decisions to the SDK.
crawled_at: '2026-04-18T15:30:26.460690+00:00'
links_to:
- ../cli-reference.md
- ./custom-tools.md
- ./hooks.md
- ./overview.md
- ./permissions.md
- ./python.md
- ./streaming-output.md
- ./streaming-vs-single-mode.md
- ./typescript.md
links_from:
- title: Agent SDK overview - Claude Code Docs
  path: ./overview.md
- title: Configure permissions - Claude Code Docs
  path: ./permissions.md
- title: Agent SDK reference - Python - Claude Code Docs
  path: ./python.md
- title: Quickstart - Claude Code Docs
  path: ./quickstart.md
- title: Work with sessions - Claude Code Docs
  path: ./sessions.md
- title: Stream responses in real-time - Claude Code Docs
  path: ./streaming-output.md
- title: Streaming Input - Claude Code Docs
  path: ./streaming-vs-single-mode.md
- title: Agent SDK reference - TypeScript - Claude Code Docs
  path: ./typescript.md
---
[Skip to main content](./user-input.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

⌘KAsk AI

Search...

Navigation

Input and output

Handle approvals and user input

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

*   [Detect when Claude needs input](./user-input.md)
    
*   [Handle tool approval requests](./user-input.md)
    
*   [Respond to tool requests](./user-input.md)
    
*   [Handle clarifying questions](./user-input.md)
    
*   [Question format](./user-input.md)
    
*   [Option previews (TypeScript)](./user-input.md)
    
*   [Response format](./user-input.md)
    
*   [Support free-text input](./user-input.md)
    
*   [Complete example](./user-input.md)
    
*   [Limitations](./user-input.md)
    
*   [Other ways to get user input](./user-input.md)
    
*   [Streaming input](./user-input.md)
    
*   [Custom tools](./user-input.md)
    
*   [Related resources](./user-input.md)
    

While working on a task, Claude sometimes needs to check in with users. It might need permission before deleting files, or need to ask which database to use for a new project. Your application needs to surface these requests to users so Claude can continue with their input. Claude requests user input in two situations: when it needs **permission to use a tool** (like deleting files or running commands), and when it has **clarifying questions** (via the `AskUserQuestion` tool). Both trigger your `canUseTool` callback, which pauses execution until you return a response. This is different from normal conversation turns where Claude finishes and waits for your next message. For clarifying questions, Claude generates the questions and options. Your role is to present them to users and return their selections. You can’t add your own questions to this flow; if you need to ask users something yourself, do that separately in your application logic. This guide shows you how to detect each type of request and respond appropriately.

[​](./user-input.md)

Detect when Claude needs input
--------------------------------------------------------------------------------------------------------------------------

Pass a `canUseTool` callback in your query options. The callback fires whenever Claude needs user input, receiving the tool name and input as arguments:

Python

TypeScript

    async def handle_tool_request(tool_name, input_data, context):
        # Prompt user and return allow or deny
        ...
    
    
    options = ClaudeAgentOptions(can_use_tool=handle_tool_request)
    

The callback fires in two cases:

1.  **Tool needs approval**: Claude wants to use a tool that isn’t auto-approved by [permission rules](./permissions.md)
     or modes. Check `tool_name` for the tool (e.g., `"Bash"`, `"Write"`).
2.  **Claude asks a question**: Claude calls the `AskUserQuestion` tool. Check if `tool_name == "AskUserQuestion"` to handle it differently. If you specify a `tools` array, include `AskUserQuestion` for this to work. See [Handle clarifying questions](./user-input.md)
     for details.

To automatically allow or deny tools without prompting users, use [hooks](./hooks.md)
 instead. Hooks execute before `canUseTool` and can allow, deny, or modify requests based on your own logic. You can also use the [`PermissionRequest` hook](./hooks.md)
 to send external notifications (Slack, email, push) when Claude is waiting for approval.

[​](./user-input.md)

Handle tool approval requests
------------------------------------------------------------------------------------------------------------------------

Once you’ve passed a `canUseTool` callback in your query options, it fires when Claude wants to use a tool that isn’t auto-approved. Your callback receives three arguments:

| Argument | Description |
| --- | --- |
| `toolName` | The name of the tool Claude wants to use (e.g., `"Bash"`, `"Write"`, `"Edit"`) |
| `input` | The parameters Claude is passing to the tool. Contents vary by tool. |
| `options` (TS) / `context` (Python) | Additional context including optional `suggestions` (proposed `PermissionUpdate` entries to avoid re-prompting) and a cancellation signal. In TypeScript, `signal` is an `AbortSignal`; in Python, the signal field is reserved for future use. See [`ToolPermissionContext`](./python.md)<br> for Python. |

The `input` object contains tool-specific parameters. Common examples:

| Tool | Input fields |
| --- | --- |
| `Bash` | `command`, `description`, `timeout` |
| `Write` | `file_path`, `content` |
| `Edit` | `file_path`, `old_string`, `new_string` |
| `Read` | `file_path`, `offset`, `limit` |

See the SDK reference for complete input schemas: [Python](./python.md)
 | [TypeScript](./typescript.md)
. You can display this information to the user so they can decide whether to allow or reject the action, then return the appropriate response. The following example asks Claude to create and delete a test file. When Claude attempts each operation, the callback prints the tool request to the terminal and prompts for y/n approval.

Python

TypeScript

    import asyncio
    
    from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query
    from claude_agent_sdk.types import (
        HookMatcher,
        PermissionResultAllow,
        PermissionResultDeny,
        ToolPermissionContext,
    )
    
    
    async def can_use_tool(
        tool_name: str, input_data: dict, context: ToolPermissionContext
    ) -> PermissionResultAllow | PermissionResultDeny:
        # Display the tool request
        print(f"\nTool: {tool_name}")
        if tool_name == "Bash":
            print(f"Command: {input_data.get('command')}")
            if input_data.get("description"):
                print(f"Description: {input_data.get('description')}")
        else:
            print(f"Input: {input_data}")
    
        # Get user approval
        response = input("Allow this action? (y/n): ")
    
        # Return allow or deny based on user's response
        if response.lower() == "y":
            # Allow: tool executes with the original (or modified) input
            return PermissionResultAllow(updated_input=input_data)
        else:
            # Deny: tool doesn't execute, Claude sees the message
            return PermissionResultDeny(message="User denied this action")
    
    
    # Required workaround: dummy hook keeps the stream open for can_use_tool
    async def dummy_hook(input_data, tool_use_id, context):
        return {"continue_": True}
    
    
    async def prompt_stream():
        yield {
            "type": "user",
            "message": {
                "role": "user",
                "content": "Create a test file in /tmp and then delete it",
            },
        }
    
    
    async def main():
        async for message in query(
            prompt=prompt_stream(),
            options=ClaudeAgentOptions(
                can_use_tool=can_use_tool,
                hooks={"PreToolUse": [HookMatcher(matcher=None, hooks=[dummy_hook])]},
            ),
        ):
            if isinstance(message, ResultMessage) and message.subtype == "success":
                print(message.result)
    
    
    asyncio.run(main())
    

In Python, `can_use_tool` requires [streaming mode](./streaming-vs-single-mode.md)
 and a `PreToolUse` hook that returns `{"continue_": True}` to keep the stream open. Without this hook, the stream closes before the permission callback can be invoked.

This example uses a `y/n` flow where any input other than `y` is treated as a denial. In practice, you might build a richer UI that lets users modify the request, provide feedback, or redirect Claude entirely. See [Respond to tool requests](./user-input.md)
 for all the ways you can respond.

### 

[​](./user-input.md)

Respond to tool requests

Your callback returns one of two response types:

| Response | Python | TypeScript |
| --- | --- | --- |
| **Allow** | `PermissionResultAllow(updated_input=...)` | `{ behavior: "allow", updatedInput }` |
| **Deny** | `PermissionResultDeny(message=...)` | `{ behavior: "deny", message }` |

When allowing, pass the tool input (original or modified). When denying, provide a message explaining why. Claude sees this message and may adjust its approach.

Python

TypeScript

    from claude_agent_sdk.types import PermissionResultAllow, PermissionResultDeny
    
    # Allow the tool to execute
    return PermissionResultAllow(updated_input=input_data)
    
    # Block the tool
    return PermissionResultDeny(message="User rejected this action")
    

Beyond allowing or denying, you can modify the tool’s input or provide context that helps Claude adjust its approach:

*   **Approve**: let the tool execute as Claude requested
*   **Approve with changes**: modify the input before execution (e.g., sanitize paths, add constraints)
*   **Reject**: block the tool and tell Claude why
*   **Suggest alternative**: block but guide Claude toward what the user wants instead
*   **Redirect entirely**: use [streaming input](./streaming-vs-single-mode.md)
     to send Claude a completely new instruction

*   Approve
    
*   Approve with changes
    
*   Reject
    
*   Suggest alternative
    
*   Redirect entirely
    

The user approves the action as-is. Pass through the `input` from your callback unchanged and the tool executes exactly as Claude requested.

Python

TypeScript

    async def can_use_tool(tool_name, input_data, context):
        print(f"Claude wants to use {tool_name}")
        approved = await ask_user("Allow this action?")
    
        if approved:
            return PermissionResultAllow(updated_input=input_data)
        return PermissionResultDeny(message="User declined")
    

The user approves but wants to modify the request first. You can change the input before the tool executes. Claude sees the result but isn’t told you changed anything. Useful for sanitizing parameters, adding constraints, or scoping access.

Python

TypeScript

    async def can_use_tool(tool_name, input_data, context):
        if tool_name == "Bash":
            # User approved, but scope all commands to sandbox
            sandboxed_input = {**input_data}
            sandboxed_input["command"] = input_data["command"].replace(
                "/tmp", "/tmp/sandbox"
            )
            return PermissionResultAllow(updated_input=sandboxed_input)
        return PermissionResultAllow(updated_input=input_data)
    

The user doesn’t want this action to happen. Block the tool and provide a message explaining why. Claude sees this message and may try a different approach.

Python

TypeScript

    async def can_use_tool(tool_name, input_data, context):
        approved = await ask_user(f"Allow {tool_name}?")
    
        if not approved:
            return PermissionResultDeny(message="User rejected this action")
        return PermissionResultAllow(updated_input=input_data)
    

The user doesn’t want this specific action, but has a different idea. Block the tool and include guidance in your message. Claude will read this and decide how to proceed based on your feedback.

Python

TypeScript

    async def can_use_tool(tool_name, input_data, context):
        if tool_name == "Bash" and "rm" in input_data.get("command", ""):
            # User doesn't want to delete, suggest archiving instead
            return PermissionResultDeny(
                message="User doesn't want to delete files. They asked if you could compress them into an archive instead."
            )
        return PermissionResultAllow(updated_input=input_data)
    

For a complete change of direction (not just a nudge), use [streaming input](./streaming-vs-single-mode.md)
 to send Claude a new instruction directly. This bypasses the current tool request and gives Claude entirely new instructions to follow.

[​](./user-input.md)

Handle clarifying questions
--------------------------------------------------------------------------------------------------------------------

When Claude needs more direction on a task with multiple valid approaches, it calls the `AskUserQuestion` tool. This triggers your `canUseTool` callback with `toolName` set to `AskUserQuestion`. The input contains Claude’s questions as multiple-choice options, which you display to the user and return their selections.

Clarifying questions are especially common in [`plan` mode](./permissions.md)
, where Claude explores the codebase and asks questions before proposing a plan. This makes plan mode ideal for interactive workflows where you want Claude to gather requirements before making changes.

The following steps show how to handle clarifying questions:

1

[](./user-input.md)

Pass a canUseTool callback

Pass a `canUseTool` callback in your query options. By default, `AskUserQuestion` is available. If you specify a `tools` array to restrict Claude’s capabilities (for example, a read-only agent with only `Read`, `Glob`, and `Grep`), include `AskUserQuestion` in that array. Otherwise, Claude won’t be able to ask clarifying questions:

Python

TypeScript

    async for message in query(
        prompt="Analyze this codebase",
        options=ClaudeAgentOptions(
            # Include AskUserQuestion in your tools list
            tools=["Read", "Glob", "Grep", "AskUserQuestion"],
            can_use_tool=can_use_tool,
        ),
    ):
        print(message)
    

2

[](./user-input.md)

Detect AskUserQuestion

In your callback, check if `toolName` equals `AskUserQuestion` to handle it differently from other tools:

Python

TypeScript

    async def can_use_tool(tool_name: str, input_data: dict, context):
        if tool_name == "AskUserQuestion":
            # Your implementation to collect answers from the user
            return await handle_clarifying_questions(input_data)
        # Handle other tools normally
        return await prompt_for_approval(tool_name, input_data)
    

3

[](./user-input.md)

Parse the question input

The input contains Claude’s questions in a `questions` array. Each question has a `question` (the text to display), `options` (the choices), and `multiSelect` (whether multiple selections are allowed):

    {
      "questions": [\
        {\
          "question": "How should I format the output?",\
          "header": "Format",\
          "options": [\
            { "label": "Summary", "description": "Brief overview" },\
            { "label": "Detailed", "description": "Full explanation" }\
          ],\
          "multiSelect": false\
        },\
        {\
          "question": "Which sections should I include?",\
          "header": "Sections",\
          "options": [\
            { "label": "Introduction", "description": "Opening context" },\
            { "label": "Conclusion", "description": "Final summary" }\
          ],\
          "multiSelect": true\
        }\
      ]
    }
    

See [Question format](./user-input.md)
 for full field descriptions.

4

[](./user-input.md)

Collect answers from the user

Present the questions to the user and collect their selections. How you do this depends on your application: a terminal prompt, a web form, a mobile dialog, etc.

5

[](./user-input.md)

Return answers to Claude

Build the `answers` object as a record where each key is the `question` text and each value is the selected option’s `label`:

| From the question object | Use as |
| --- | --- |
| `question` field (e.g., `"How should I format the output?"`) | Key |
| Selected option’s `label` field (e.g., `"Summary"`) | Value |

For multi-select questions, join multiple labels with `", "`. If you [support free-text input](./user-input.md)
, use the user’s custom text as the value.

Python

TypeScript

    return PermissionResultAllow(
        updated_input={
            "questions": input_data.get("questions", []),
            "answers": {
                "How should I format the output?": "Summary",
                "Which sections should I include?": "Introduction, Conclusion",
            },
        }
    )
    

### 

[​](./user-input.md)

Question format

The input contains Claude’s generated questions in a `questions` array. Each question has these fields:

| Field | Description |
| --- | --- |
| `question` | The full question text to display |
| `header` | Short label for the question (max 12 characters) |
| `options` | Array of 2-4 choices, each with `label` and `description`. TypeScript: optionally `preview` (see [below](./user-input.md)<br>) |
| `multiSelect` | If `true`, users can select multiple options |

The structure your callback receives:

    {
      "questions": [\
        {\
          "question": "How should I format the output?",\
          "header": "Format",\
          "options": [\
            { "label": "Summary", "description": "Brief overview of key points" },\
            { "label": "Detailed", "description": "Full explanation with examples" }\
          ],\
          "multiSelect": false\
        }\
      ]
    }
    

#### 

[​](./user-input.md)

Option previews (TypeScript)

`toolConfig.askUserQuestion.previewFormat` adds a `preview` field to each option so your app can show a visual mockup alongside the label. Without this setting, Claude does not generate previews and the field is absent.

| `previewFormat` | `preview` contains |
| --- | --- |
| unset (default) | Field is absent. Claude does not generate previews. |
| `"markdown"` | ASCII art and fenced code blocks |
| `"html"` | A styled `<div>` fragment (the SDK rejects `<script>`, `<style>`, and `<!DOCTYPE>` before your callback runs) |

The format applies to all questions in the session. Claude includes `preview` on options where a visual comparison helps (layout choices, color schemes) and omits it where one wouldn’t (yes/no confirmations, text-only choices). Check for `undefined` before rendering.

    import { query } from "@anthropic-ai/claude-agent-sdk";
    
    for await (const message of query({
      prompt: "Help me choose a card layout",
      options: {
        toolConfig: {
          askUserQuestion: { previewFormat: "html" }
        },
        canUseTool: async (toolName, input) => {
          // input.questions[].options[].preview is an HTML string or undefined
          return { behavior: "allow", updatedInput: input };
        }
      }
    })) {
      // ...
    }
    

An option with an HTML preview:

    {
      "label": "Compact",
      "description": "Title and metric value only",
      "preview": "<div style=\"padding:12px;border:1px solid #ddd;border-radius:8px\"><div style=\"font-size:12px;color:#666\">Active users</div><div style=\"font-size:28px;font-weight:600\">1,284</div></div>"
    }
    

### 

[​](./user-input.md)

Response format

Return an `answers` object mapping each question’s `question` field to the selected option’s `label`:

| Field | Description |
| --- | --- |
| `questions` | Pass through the original questions array (required for tool processing) |
| `answers` | Object where keys are question text and values are selected labels |

For multi-select questions, join multiple labels with `", "`. For free-text input, use the user’s custom text directly.

    {
      "questions": [\
        // ...\
      ],
      "answers": {
        "How should I format the output?": "Summary",
        "Which sections should I include?": "Introduction, Conclusion"
      }
    }
    

#### 

[​](./user-input.md)

Support free-text input

Claude’s predefined options won’t always cover what users want. To let users type their own answer:

*   Display an additional “Other” choice after Claude’s options that accepts text input
*   Use the user’s custom text as the answer value (not the word “Other”)

See the [complete example](./user-input.md)
 below for a full implementation.

### 

[​](./user-input.md)

Complete example

Claude asks clarifying questions when it needs user input to proceed. For example, when asked to help decide on a tech stack for a mobile app, Claude might ask about cross-platform vs native, backend preferences, or target platforms. These questions help Claude make decisions that match the user’s preferences rather than guessing. This example handles those questions in a terminal application. Here’s what happens at each step:

1.  **Route the request**: The `canUseTool` callback checks if the tool name is `"AskUserQuestion"` and routes to a dedicated handler
2.  **Display questions**: The handler loops through the `questions` array and prints each question with numbered options
3.  **Collect input**: The user can enter a number to select an option, or type free text directly (e.g., “jquery”, “i don’t know”)
4.  **Map answers**: The code checks if input is numeric (uses the option’s label) or free text (uses the text directly)
5.  **Return to Claude**: The response includes both the original `questions` array and the `answers` mapping

Python

TypeScript

    import asyncio
    
    from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query
    from claude_agent_sdk.types import HookMatcher, PermissionResultAllow
    
    
    def parse_response(response: str, options: list) -> str:
        """Parse user input as option number(s) or free text."""
        try:
            indices = [int(s.strip()) - 1 for s in response.split(",")]
            labels = [options[i]["label"] for i in indices if 0 <= i < len(options)]
            return ", ".join(labels) if labels else response
        except ValueError:
            return response
    
    
    async def handle_ask_user_question(input_data: dict) -> PermissionResultAllow:
        """Display Claude's questions and collect user answers."""
        answers = {}
    
        for q in input_data.get("questions", []):
            print(f"\n{q['header']}: {q['question']}")
    
            options = q["options"]
            for i, opt in enumerate(options):
                print(f"  {i + 1}. {opt['label']} - {opt['description']}")
            if q.get("multiSelect"):
                print("  (Enter numbers separated by commas, or type your own answer)")
            else:
                print("  (Enter a number, or type your own answer)")
    
            response = input("Your choice: ").strip()
            answers[q["question"]] = parse_response(response, options)
    
        return PermissionResultAllow(
            updated_input={
                "questions": input_data.get("questions", []),
                "answers": answers,
            }
        )
    
    
    async def can_use_tool(
        tool_name: str, input_data: dict, context
    ) -> PermissionResultAllow:
        # Route AskUserQuestion to our question handler
        if tool_name == "AskUserQuestion":
            return await handle_ask_user_question(input_data)
        # Auto-approve other tools for this example
        return PermissionResultAllow(updated_input=input_data)
    
    
    async def prompt_stream():
        yield {
            "type": "user",
            "message": {
                "role": "user",
                "content": "Help me decide on the tech stack for a new mobile app",
            },
        }
    
    
    # Required workaround: dummy hook keeps the stream open for can_use_tool
    async def dummy_hook(input_data, tool_use_id, context):
        return {"continue_": True}
    
    
    async def main():
        async for message in query(
            prompt=prompt_stream(),
            options=ClaudeAgentOptions(
                can_use_tool=can_use_tool,
                hooks={"PreToolUse": [HookMatcher(matcher=None, hooks=[dummy_hook])]},
            ),
        ):
            if isinstance(message, ResultMessage) and message.subtype == "success":
                print(message.result)
    
    
    asyncio.run(main())
    

[​](./user-input.md)

Limitations
------------------------------------------------------------------------------------

*   **Subagents**: `AskUserQuestion` is not currently available in subagents spawned via the Agent tool
*   **Question limits**: each `AskUserQuestion` call supports 1-4 questions with 2-4 options each

[​](./user-input.md)

Other ways to get user input
----------------------------------------------------------------------------------------------------------------------

The `canUseTool` callback and `AskUserQuestion` tool cover most approval and clarification scenarios, but the SDK offers other ways to get input from users:

### 

[​](./user-input.md)

Streaming input

Use [streaming input](./streaming-vs-single-mode.md)
 when you need to:

*   **Interrupt the agent mid-task**: send a cancel signal or change direction while Claude is working
*   **Provide additional context**: add information Claude needs without waiting for it to ask
*   **Build chat interfaces**: let users send follow-up messages during long-running operations

Streaming input is ideal for conversational UIs where users interact with the agent throughout execution, not just at approval checkpoints.

### 

[​](./user-input.md)

Custom tools

Use [custom tools](./custom-tools.md)
 when you need to:

*   **Collect structured input**: build forms, wizards, or multi-step workflows that go beyond `AskUserQuestion`’s multiple-choice format
*   **Integrate external approval systems**: connect to existing ticketing, workflow, or approval platforms
*   **Implement domain-specific interactions**: create tools tailored to your application’s needs, like code review interfaces or deployment checklists

Custom tools give you full control over the interaction, but require more implementation work than using the built-in `canUseTool` callback.

[​](./user-input.md)

Related resources
------------------------------------------------------------------------------------------------

*   [Configure permissions](./permissions.md)
    : set up permission modes and rules
*   [Control execution with hooks](./hooks.md)
    : run custom code at key points in the agent lifecycle
*   [TypeScript SDK reference](./typescript.md)
    : full canUseTool API documentation

Was this page helpful?

YesNo

[Streaming Input](./streaming-vs-single-mode.md)
[Stream responses in real-time](./streaming-output.md)

⌘I

Assistant

Responses are generated using AI and may contain mistakes.

<!-- LLM NAVIGATION: This page is part of a knowledge graph.
See frontmatter for links_to (outgoing) and links_from (incoming).
Use relative paths to traverse the graph. -->

<!-- LLM Navigation
Related pages (outgoing):
  - ../cli-reference.md
  - ./custom-tools.md
  - ./hooks.md
  - ./overview.md
  - ./permissions.md
  - ./python.md
  - ./streaming-output.md
  - ./streaming-vs-single-mode.md
  - ./typescript.md
Pages linking here:
  - Agent SDK overview - Claude Code Docs: ./overview.md
  - Configure permissions - Claude Code Docs: ./permissions.md
  - Agent SDK reference - Python - Claude Code Docs: ./python.md
  - Quickstart - Claude Code Docs: ./quickstart.md
  - Work with sessions - Claude Code Docs: ./sessions.md
  - Stream responses in real-time - Claude Code Docs: ./streaming-output.md
  - Streaming Input - Claude Code Docs: ./streaming-vs-single-mode.md
  - Agent SDK reference - TypeScript - Claude Code Docs: ./typescript.md
-->
