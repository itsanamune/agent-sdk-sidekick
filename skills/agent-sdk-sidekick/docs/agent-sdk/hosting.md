---
title: Hosting the Agent SDK - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/agent-sdk/hosting
description: Deploy and host Claude Agent SDK in production environments
crawled_at: '2026-04-18T15:29:54.562952+00:00'
links_to:
- ../cli-reference.md
- ./cost-tracking.md
- ./mcp.md
- ./overview.md
- ./permissions.md
- ./secure-deployment.md
- ./sessions.md
- ./todo-tracking.md
- ./typescript.md
links_from:
- title: Observability with OpenTelemetry - Claude Code Docs
  path: ./observability.md
- title: Quickstart - Claude Code Docs
  path: ./quickstart.md
- title: Securely deploying AI agents - Claude Code Docs
  path: ./secure-deployment.md
- title: Todo Lists - Claude Code Docs
  path: ./todo-tracking.md
---
[Skip to main content](./hosting.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl KAsk AI

Search...

Navigation

Deployment

Hosting the Agent SDK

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

*   [Hosting Requirements](./hosting.md)
    
*   [Container-Based Sandboxing](./hosting.md)
    
*   [System Requirements](./hosting.md)
    
*   [Understanding the SDK Architecture](./hosting.md)
    
*   [Sandbox Provider Options](./hosting.md)
    
*   [Production Deployment Patterns](./hosting.md)
    
*   [Pattern 1: Ephemeral Sessions](./hosting.md)
    
*   [Pattern 2: Long-Running Sessions](./hosting.md)
    
*   [Pattern 3: Hybrid Sessions](./hosting.md)
    
*   [Pattern 4: Single Containers](./hosting.md)
    
*   [FAQ](./hosting.md)
    
*   [How do I communicate with my sandboxes?](./hosting.md)
    
*   [What is the cost of hosting a container?](./hosting.md)
    
*   [When should I shut down idle containers vs. keeping them warm?](./hosting.md)
    
*   [How often should I update the Claude Code CLI?](./hosting.md)
    
*   [How do I monitor container health and agent performance?](./hosting.md)
    
*   [How long can an agent session run before timing out?](./hosting.md)
    
*   [Next Steps](./hosting.md)
    

The Claude Agent SDK differs from traditional stateless LLM APIs in that it maintains conversational state and executes commands in a persistent environment. This guide covers the architecture, hosting considerations, and best practices for deploying SDK-based agents in production.

For security hardening beyond basic sandboxing (including network controls, credential management, and isolation options), see [Secure Deployment](./secure-deployment.md)
.

[​](./hosting.md)

Hosting Requirements
---------------------------------------------------------------------------------------------------

### 

[​](./hosting.md)

Container-Based Sandboxing

For security and isolation, the SDK should run inside a sandboxed container environment. This provides process isolation, resource limits, network control, and ephemeral filesystems. The SDK also supports [programmatic sandbox configuration](./typescript.md)
 for command execution.

### 

[​](./hosting.md)

System Requirements

Each SDK instance requires:

*   **Runtime dependencies**
    *   Python 3.10+ for the Python SDK, or Node.js 18+ for the TypeScript SDK
    *   Both SDK packages bundle a native Claude Code binary for the host platform, so no separate Claude Code or Node.js install is needed for the spawned CLI
*   **Resource allocation**
    *   Recommended: 1GiB RAM, 5GiB of disk, and 1 CPU (vary this based on your task as needed)
*   **Network access**
    *   Outbound HTTPS to `api.anthropic.com`
    *   Optional: Access to MCP servers or external tools

[​](./hosting.md)

Understanding the SDK Architecture
-------------------------------------------------------------------------------------------------------------------------------

Unlike stateless API calls, the Claude Agent SDK operates as a **long-running process** that:

*   **Executes commands** in a persistent shell environment
*   **Manages file operations** within a working directory
*   **Handles tool execution** with context from previous interactions

[​](./hosting.md)

Sandbox Provider Options
-----------------------------------------------------------------------------------------------------------

Several providers specialize in secure container environments for AI code execution:

*   **[Modal Sandbox](https://modal.com/docs/guide/sandbox)
    ** - [demo implementation](https://modal.com/docs/examples/claude-slack-gif-creator)
    
*   **[Cloudflare Sandboxes](https://github.com/cloudflare/sandbox-sdk)
    **
*   **[Daytona](https://www.daytona.io/)
    **
*   **[E2B](https://e2b.dev/)
    **
*   **[Fly Machines](https://fly.io/docs/machines/)
    **
*   **[Vercel Sandbox](https://vercel.com/docs/functions/sandbox)
    **

For self-hosted options (Docker, gVisor, Firecracker) and detailed isolation configuration, see [Isolation Technologies](./secure-deployment.md)
.

[​](./hosting.md)

Production Deployment Patterns
-----------------------------------------------------------------------------------------------------------------------

### 

[​](./hosting.md)

Pattern 1: Ephemeral Sessions

Create a new container for each user task, then destroy it when complete. Best for one-off tasks, the user may still interact with the AI while the task is completing, but once completed the container is destroyed. **Examples:**

*   Bug Investigation & Fix: Debug and resolve a specific issue with relevant context
*   Invoice Processing: Extract and structure data from receipts/invoices for accounting systems
*   Translation Tasks: Translate documents or content batches between languages
*   Image/Video Processing: Apply transformations, optimizations, or extract metadata from media files

### 

[​](./hosting.md)

Pattern 2: Long-Running Sessions

Maintain persistent container instances for long running tasks. Often times running _multiple_ Claude Agent processes inside of the container based on demand. Best for proactive agents that take action without the users input, agents that serve content or agents that process high amounts of messages. **Examples:**

*   Email Agent: Monitors incoming emails and autonomously triages, responds, or takes actions based on content
*   Site Builder: Hosts custom websites per user with live editing capabilities served through container ports
*   High-Frequency Chat Bots: Handles continuous message streams from platforms like Slack where rapid response times are critical

### 

[​](./hosting.md)

Pattern 3: Hybrid Sessions

Ephemeral containers that are hydrated with history and state, possibly from a database or from the SDK’s session resumption features. Best for containers with intermittent interaction from the user that kicks off work and spins down when the work is completed but can be continued. **Examples:**

*   Personal Project Manager: Helps manage ongoing projects with intermittent check-ins, maintains context of tasks, decisions, and progress
*   Deep Research: Conducts multi-hour research tasks, saves findings and resumes investigation when user returns
*   Customer Support Agent: Handles support tickets that span multiple interactions, loads ticket history and customer context

### 

[​](./hosting.md)

Pattern 4: Single Containers

Run multiple Claude Agent SDK processes in one global container. Best for agents that must collaborate closely together. This is likely the least popular pattern because you will have to prevent agents from overwriting each other. **Examples:**

*   **Simulations**: Agents that interact with each other in simulations such as video games.

[​](./hosting.md)

FAQ
-----------------------------------------------------------------

### 

[​](./hosting.md)

How do I communicate with my sandboxes?

When hosting in containers, expose ports to communicate with your SDK instances. Your application can expose HTTP/WebSocket endpoints for external clients while the SDK runs internally within the container.

### 

[​](./hosting.md)

What is the cost of hosting a container?

The dominant cost of serving agents is the tokens; containers vary based on what you provision, but a minimum cost is roughly 5 cents per hour running.

### 

[​](./hosting.md)

When should I shut down idle containers vs. keeping them warm?

This is likely provider dependent, different sandbox providers will let you set different criteria for idle timeouts after which a sandbox might spin down. You will want to tune this timeout based on how frequent you think user response might be.

### 

[​](./hosting.md)

How often should I update the Claude Code CLI?

The Claude Code CLI is versioned with semver, so any breaking changes will be versioned.

### 

[​](./hosting.md)

How do I monitor container health and agent performance?

Since containers are just servers the same logging infrastructure you use for the backend will work for containers.

### 

[​](./hosting.md)

How long can an agent session run before timing out?

An agent session will not timeout, but consider setting a ‘maxTurns’ property to prevent Claude from getting stuck in a loop.

[​](./hosting.md)

Next Steps
-------------------------------------------------------------------------------

*   [Secure Deployment](./secure-deployment.md)
     - Network controls, credential management, and isolation hardening
*   [TypeScript SDK - Sandbox Settings](./typescript.md)
     - Configure sandbox programmatically
*   [Sessions Guide](./sessions.md)
     - Learn about session management
*   [Permissions](./permissions.md)
     - Configure tool permissions
*   [Cost Tracking](./cost-tracking.md)
     - Monitor API usage
*   [MCP Integration](./mcp.md)
     - Extend with custom tools

Was this page helpful?

YesNo

[Todo Lists](./todo-tracking.md)
[Securely deploying AI agents](./secure-deployment.md)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

<!-- LLM NAVIGATION: This page is part of a knowledge graph.
See frontmatter for links_to (outgoing) and links_from (incoming).
Use relative paths to traverse the graph. -->

<!-- LLM Navigation
Related pages (outgoing):
  - ../cli-reference.md
  - ./cost-tracking.md
  - ./mcp.md
  - ./overview.md
  - ./permissions.md
  - ./secure-deployment.md
  - ./sessions.md
  - ./todo-tracking.md
  - ./typescript.md
Pages linking here:
  - Observability with OpenTelemetry - Claude Code Docs: ./observability.md
  - Quickstart - Claude Code Docs: ./quickstart.md
  - Securely deploying AI agents - Claude Code Docs: ./secure-deployment.md
  - Todo Lists - Claude Code Docs: ./todo-tracking.md
-->
