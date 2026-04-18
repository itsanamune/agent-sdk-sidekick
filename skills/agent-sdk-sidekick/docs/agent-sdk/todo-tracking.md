---
title: Todo Lists - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/agent-sdk/todo-tracking
description: Track and display todos using the Claude Agent SDK for organized task
  management
crawled_at: '2026-04-18T15:30:19.990975+00:00'
links_to:
- ../cli-reference.md
- ./custom-tools.md
- ./hosting.md
- ./observability.md
- ./overview.md
- ./python.md
- ./streaming-vs-single-mode.md
- ./typescript.md
links_from:
- title: Hosting the Agent SDK - Claude Code Docs
  path: ./hosting.md
- title: Observability with OpenTelemetry - Claude Code Docs
  path: ./observability.md
---
[Skip to main content](./todo-tracking.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

⌘KAsk AI

Search...

Navigation

Control and observability

Todo Lists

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

*   [Todo Lifecycle](./todo-tracking.md)
    
*   [When Todos Are Used](./todo-tracking.md)
    
*   [Examples](./todo-tracking.md)
    
*   [Monitoring Todo Changes](./todo-tracking.md)
    
*   [Real-time Progress Display](./todo-tracking.md)
    
*   [Related Documentation](./todo-tracking.md)
    

Todo tracking provides a structured way to manage tasks and display progress to users. The Claude Agent SDK includes built-in todo functionality that helps organize complex workflows and keep users informed about task progression.

### 

[​](./todo-tracking.md)

Todo Lifecycle

Todos follow a predictable lifecycle:

1.  **Created** as `pending` when tasks are identified
2.  **Activated** to `in_progress` when work begins
3.  **Completed** when the task finishes successfully
4.  **Removed** when all tasks in a group are completed

### 

[​](./todo-tracking.md)

When Todos Are Used

The SDK automatically creates todos for:

*   **Complex multi-step tasks** requiring 3 or more distinct actions
*   **User-provided task lists** when multiple items are mentioned
*   **Non-trivial operations** that benefit from progress tracking
*   **Explicit requests** when users ask for todo organization

[​](./todo-tracking.md)

Examples
---------------------------------------------------------------------------------

### 

[​](./todo-tracking.md)

Monitoring Todo Changes

TypeScript

Python

    import { query } from "@anthropic-ai/claude-agent-sdk";
    
    for await (const message of query({
      prompt: "Optimize my React app performance and track progress with todos",
      options: { maxTurns: 15 }
    })) {
      // Todo updates are reflected in the message stream
      if (message.type === "assistant") {
        for (const block of message.message.content) {
          if (block.type === "tool_use" && block.name === "TodoWrite") {
            const todos = block.input.todos;
    
            console.log("Todo Status Update:");
            todos.forEach((todo, index) => {
              const status =
                todo.status === "completed" ? "✅" : todo.status === "in_progress" ? "🔧" : "❌";
              console.log(`${index + 1}. ${status} ${todo.content}`);
            });
          }
        }
      }
    }
    

### 

[​](./todo-tracking.md)

Real-time Progress Display

TypeScript

Python

    import { query } from "@anthropic-ai/claude-agent-sdk";
    
    class TodoTracker {
      private todos: any[] = [];
    
      displayProgress() {
        if (this.todos.length === 0) return;
    
        const completed = this.todos.filter((t) => t.status === "completed").length;
        const inProgress = this.todos.filter((t) => t.status === "in_progress").length;
        const total = this.todos.length;
    
        console.log(`\nProgress: ${completed}/${total} completed`);
        console.log(`Currently working on: ${inProgress} task(s)\n`);
    
        this.todos.forEach((todo, index) => {
          const icon =
            todo.status === "completed" ? "✅" : todo.status === "in_progress" ? "🔧" : "❌";
          const text = todo.status === "in_progress" ? todo.activeForm : todo.content;
          console.log(`${index + 1}. ${icon} ${text}`);
        });
      }
    
      async trackQuery(prompt: string) {
        for await (const message of query({
          prompt,
          options: { maxTurns: 20 }
        })) {
          if (message.type === "assistant") {
            for (const block of message.message.content) {
              if (block.type === "tool_use" && block.name === "TodoWrite") {
                this.todos = block.input.todos;
                this.displayProgress();
              }
            }
          }
        }
      }
    }
    
    // Usage
    const tracker = new TodoTracker();
    await tracker.trackQuery("Build a complete authentication system with todos");
    

[​](./todo-tracking.md)

Related Documentation
-----------------------------------------------------------------------------------------------------------

*   [TypeScript SDK Reference](./typescript.md)
    
*   [Python SDK Reference](./python.md)
    
*   [Streaming vs Single Mode](./streaming-vs-single-mode.md)
    
*   [Custom Tools](./custom-tools.md)
    

Was this page helpful?

YesNo

[Observability with OpenTelemetry](./observability.md)
[Hosting the Agent SDK](./hosting.md)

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
  - ./hosting.md
  - ./observability.md
  - ./overview.md
  - ./python.md
  - ./streaming-vs-single-mode.md
  - ./typescript.md
Pages linking here:
  - Hosting the Agent SDK - Claude Code Docs: ./hosting.md
  - Observability with OpenTelemetry - Claude Code Docs: ./observability.md
-->
