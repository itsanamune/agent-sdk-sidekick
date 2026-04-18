---
title: Streaming Input - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/agent-sdk/streaming-vs-single-mode
description: Understanding the two input modes for Claude Agent SDK and when to use
  each
crawled_at: '2026-04-18T15:30:15.807156+00:00'
links_to:
- ../cli-reference.md
- ./overview.md
- ./sessions.md
- ./user-input.md
links_from:
- title: Quickstart - Claude Code Docs
  path: ./quickstart.md
- title: Work with sessions - Claude Code Docs
  path: ./sessions.md
- title: Stream responses in real-time - Claude Code Docs
  path: ./streaming-output.md
- title: Todo Lists - Claude Code Docs
  path: ./todo-tracking.md
- title: Handle approvals and user input - Claude Code Docs
  path: ./user-input.md
---
[Skip to main content](./streaming-vs-single-mode.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

⌘KAsk AI

Search...

Navigation

Input and output

Streaming Input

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

*   [Overview](./streaming-vs-single-mode.md)
    
*   [Streaming Input Mode (Recommended)](./streaming-vs-single-mode.md)
    
*   [How It Works](./streaming-vs-single-mode.md)
    
*   [Benefits](./streaming-vs-single-mode.md)
    
*   [Implementation Example](./streaming-vs-single-mode.md)
    
*   [Single Message Input](./streaming-vs-single-mode.md)
    
*   [When to Use Single Message Input](./streaming-vs-single-mode.md)
    
*   [Limitations](./streaming-vs-single-mode.md)
    
*   [Implementation Example](./streaming-vs-single-mode.md)
    

[​](./streaming-vs-single-mode.md)

Overview
--------------------------------------------------------------------------------------------

The Claude Agent SDK supports two distinct input modes for interacting with agents:

*   **Streaming Input Mode** (Default & Recommended) - A persistent, interactive session
*   **Single Message Input** - One-shot queries that use session state and resuming

This guide explains the differences, benefits, and use cases for each mode to help you choose the right approach for your application.

[​](./streaming-vs-single-mode.md)

Streaming Input Mode (Recommended)
----------------------------------------------------------------------------------------------------------------------------------------------

Streaming input mode is the **preferred** way to use the Claude Agent SDK. It provides full access to the agent’s capabilities and enables rich, interactive experiences. It allows the agent to operate as a long lived process that takes in user input, handles interruptions, surfaces permission requests, and handles session management.

### 

[​](./streaming-vs-single-mode.md)

How It Works

### 

[​](./streaming-vs-single-mode.md)

Benefits

Image Uploads
-------------

Attach images directly to messages for visual analysis and understanding

Queued Messages
---------------

Send multiple messages that process sequentially, with ability to interrupt

Tool Integration
----------------

Full access to all tools and custom MCP servers during the session

Hooks Support
-------------

Use lifecycle hooks to customize behavior at various points

Real-time Feedback
------------------

See responses as they’re generated, not just final results

Context Persistence
-------------------

Maintain conversation context across multiple turns naturally

### 

[​](./streaming-vs-single-mode.md)

Implementation Example

TypeScript

Python

    import { query } from "@anthropic-ai/claude-agent-sdk";
    import { readFile } from "fs/promises";
    
    async function* generateMessages() {
      // First message
      yield {
        type: "user" as const,
        message: {
          role: "user" as const,
          content: "Analyze this codebase for security issues"
        }
      };
    
      // Wait for conditions or user input
      await new Promise((resolve) => setTimeout(resolve, 2000));
    
      // Follow-up with image
      yield {
        type: "user" as const,
        message: {
          role: "user" as const,
          content: [\
            {\
              type: "text",\
              text: "Review this architecture diagram"\
            },\
            {\
              type: "image",\
              source: {\
                type: "base64",\
                media_type: "image/png",\
                data: await readFile("diagram.png", "base64")\
              }\
            }\
          ]
        }
      };
    }
    
    // Process streaming responses
    for await (const message of query({
      prompt: generateMessages(),
      options: {
        maxTurns: 10,
        allowedTools: ["Read", "Grep"]
      }
    })) {
      if (message.type === "result") {
        console.log(message.result);
      }
    }
    

[​](./streaming-vs-single-mode.md)

Single Message Input
--------------------------------------------------------------------------------------------------------------------

Single message input is simpler but more limited.

### 

[​](./streaming-vs-single-mode.md)

When to Use Single Message Input

Use single message input when:

*   You need a one-shot response
*   You do not need image attachments, hooks, etc.
*   You need to operate in a stateless environment, such as a lambda function

### 

[​](./streaming-vs-single-mode.md)

Limitations

Single message input mode does **not** support:

*   Direct image attachments in messages
*   Dynamic message queueing
*   Real-time interruption
*   Hook integration
*   Natural multi-turn conversations

### 

[​](./streaming-vs-single-mode.md)

Implementation Example

TypeScript

Python

    import { query } from "@anthropic-ai/claude-agent-sdk";
    
    // Simple one-shot query
    for await (const message of query({
      prompt: "Explain the authentication flow",
      options: {
        maxTurns: 1,
        allowedTools: ["Read", "Grep"]
      }
    })) {
      if (message.type === "result") {
        console.log(message.result);
      }
    }
    
    // Continue conversation with session management
    for await (const message of query({
      prompt: "Now explain the authorization process",
      options: {
        continue: true,
        maxTurns: 1
      }
    })) {
      if (message.type === "result") {
        console.log(message.result);
      }
    }
    

Was this page helpful?

YesNo

[Work with sessions](./sessions.md)
[Handle approvals and user input](./user-input.md)

⌘I

Assistant

Responses are generated using AI and may contain mistakes.

<!-- LLM NAVIGATION: This page is part of a knowledge graph.
See frontmatter for links_to (outgoing) and links_from (incoming).
Use relative paths to traverse the graph. -->

<!-- LLM Navigation
Related pages (outgoing):
  - ../cli-reference.md
  - ./overview.md
  - ./sessions.md
  - ./user-input.md
Pages linking here:
  - Quickstart - Claude Code Docs: ./quickstart.md
  - Work with sessions - Claude Code Docs: ./sessions.md
  - Stream responses in real-time - Claude Code Docs: ./streaming-output.md
  - Todo Lists - Claude Code Docs: ./todo-tracking.md
  - Handle approvals and user input - Claude Code Docs: ./user-input.md
-->
