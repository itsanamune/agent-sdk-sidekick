---
title: Track cost and usage - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/agent-sdk/cost-tracking
description: Learn how to track token usage, deduplicate parallel tool calls, and
  estimate costs with the Claude Agent SDK.
crawled_at: '2026-04-18T15:29:48.972839+00:00'
links_to:
- ../cli-reference.md
- ./file-checkpointing.md
- ./observability.md
- ./overview.md
- ./permissions.md
- ./python.md
- ./typescript.md
links_from:
- title: How the agent loop works - Claude Code Docs
  path: ./agent-loop.md
- title: Rewind file changes with checkpointing - Claude Code Docs
  path: ./file-checkpointing.md
- title: Hosting the Agent SDK - Claude Code Docs
  path: ./hosting.md
- title: Observability with OpenTelemetry - Claude Code Docs
  path: ./observability.md
- title: Agent SDK reference - Python - Claude Code Docs
  path: ./python.md
- title: Agent SDK reference - TypeScript - Claude Code Docs
  path: ./typescript.md
---
[Skip to main content](./cost-tracking.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl KAsk AI

Search...

Navigation

Control and observability

Track cost and usage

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

*   [Understand token usage](./cost-tracking.md)
    
*   [Get the total cost of a query](./cost-tracking.md)
    
*   [Track per-step and per-model usage](./cost-tracking.md)
    
*   [Track per-step usage](./cost-tracking.md)
    
*   [Break down usage per model](./cost-tracking.md)
    
*   [Accumulate costs across multiple calls](./cost-tracking.md)
    
*   [Handle errors, caching, and token discrepancies](./cost-tracking.md)
    
*   [Resolve output token discrepancies](./cost-tracking.md)
    
*   [Track costs on failed conversations](./cost-tracking.md)
    
*   [Track cache tokens](./cost-tracking.md)
    
*   [Related documentation](./cost-tracking.md)
    

The Claude Agent SDK provides detailed token usage information for each interaction with Claude. This guide explains how to properly track usage and understand cost reporting, especially when dealing with parallel tool uses and multi-step conversations. For complete API documentation, see the [TypeScript SDK reference](./typescript.md)
 and [Python SDK reference](./python.md)
.

The `total_cost_usd` and `costUSD` fields are client-side estimates, not authoritative billing data. The SDK computes them locally from a price table bundled at build time, so they can drift from what you are actually billed when:

*   pricing changes
*   the installed SDK version does not recognize a model
*   billing rules apply that the client cannot model

Use these fields for development insight and approximate budgeting. For authoritative billing, use the [Usage and Cost API](https://platform.claude.com/docs/en/build-with-claude/usage-cost-api)
 or the Usage page in the [Claude Console](https://platform.claude.com/usage)
. Do not bill end users or trigger financial decisions from these fields.

[​](./cost-tracking.md)

Understand token usage
-------------------------------------------------------------------------------------------------------------

The TypeScript and Python SDKs expose the same usage data with different field names:

*   **TypeScript** provides per-step token breakdowns on each assistant message (`message.message.id`, `message.message.usage`), per-model cost via `modelUsage` on the result message, and a cumulative total on the result message.
*   **Python** provides per-step token breakdowns on each assistant message (`message.usage`, `message.message_id`), per-model cost via `model_usage` on the result message, and the accumulated total on the result message (`total_cost_usd` and `usage` dict).

Both SDKs use the same underlying cost model and expose the same granularity. The difference is in field naming and where per-step usage is nested. Cost tracking depends on understanding how the SDK scopes usage data:

*   **`query()` call:** one invocation of the SDK’s `query()` function. A single call can involve multiple steps (Claude responds, uses tools, gets results, responds again). Each call produces one [`result`](./typescript.md)
     message at the end.
*   **Step:** a single request/response cycle within a `query()` call. Each step produces assistant messages with token usage.
*   **Session:** a series of `query()` calls linked by a session ID (using the `resume` option). Each `query()` call within a session reports its own cost independently.

The following diagram shows the message stream from a single `query()` call, with token usage reported at each step and the cumulative estimate at the end: ![Diagram showing a query producing two steps of messages. Step 1 has four assistant messages sharing the same ID and usage (count once), Step 2 has one assistant message with a new ID, and the final result message shows the estimated total_cost_usd.](https://mintcdn.com/claude-code/Dujg43sxTkuhSELI/images/agent-sdk/message-usage-flow.svg?w=2500&fit=max&auto=format&n=Dujg43sxTkuhSELI&q=85&s=60d4c3eb65c1708894a19923f4879048)

1

[](./cost-tracking.md)

Each step produces assistant messages

When Claude responds, it sends one or more assistant messages. In TypeScript, each assistant message contains a nested `BetaMessage` (accessed via `message.message`) with an `id` and a [`usage`](https://platform.claude.com/docs/en/api/messages)
 object with token counts (`input_tokens`, `output_tokens`). In Python, the `AssistantMessage` dataclass exposes the same data directly via `message.usage` and `message.message_id`. When Claude uses multiple tools in one turn, all messages in that turn share the same ID, so deduplicate by ID to avoid double-counting.

2

[](./cost-tracking.md)

The result message provides the cumulative estimate

When the `query()` call completes, the SDK emits a result message with `total_cost_usd` and cumulative `usage`. This is available in both TypeScript ([`SDKResultMessage`](./typescript.md)
) and Python ([`ResultMessage`](./python.md)
). If you make multiple `query()` calls (for example, in a multi-turn session), each result only reflects the cost of that individual call. If you only need the estimated total, you can ignore the per-step usage and read this single value.

[​](./cost-tracking.md)

Get the total cost of a query
---------------------------------------------------------------------------------------------------------------------------

The result message ([TypeScript](./typescript.md)
, [Python](./python.md)
) marks the end of the agent loop for a `query()` call. It includes `total_cost_usd`, the cumulative estimated cost across all steps in that call. This works for both success and error results. If you use sessions to make multiple `query()` calls, each result only reflects the cost of that individual call. The following examples iterate over the message stream from a `query()` call and print the total cost when the `result` message arrives:

TypeScript

Python

    import { query } from "@anthropic-ai/claude-agent-sdk";
    
    for await (const message of query({ prompt: "Summarize this project" })) {
      if (message.type === "result") {
        console.log(`Total cost: $${message.total_cost_usd}`);
      }
    }
    

[​](./cost-tracking.md)

Track per-step and per-model usage
-------------------------------------------------------------------------------------------------------------------------------------

The examples in this section use TypeScript field names. In Python, the equivalent fields are [`AssistantMessage.usage`](./python.md)
 and `AssistantMessage.message_id` for per-step usage, and [`ResultMessage.model_usage`](./python.md)
 for per-model breakdowns.

### 

[​](./cost-tracking.md)

Track per-step usage

Each assistant message contains a nested `BetaMessage` (accessed via `message.message`) with an `id` and `usage` object with token counts. When Claude uses tools in parallel, multiple messages share the same `id` with identical usage data. Track which IDs you’ve already counted and skip duplicates to avoid inflated totals.

Parallel tool calls produce multiple assistant messages whose nested `BetaMessage` shares the same `id` and identical usage. Always deduplicate by ID to get accurate per-step token counts.

The following example accumulates input and output tokens across all steps, counting each unique message ID only once:

    import { query } from "@anthropic-ai/claude-agent-sdk";
    
    const seenIds = new Set<string>();
    let totalInputTokens = 0;
    let totalOutputTokens = 0;
    
    for await (const message of query({ prompt: "Summarize this project" })) {
      if (message.type === "assistant") {
        const msgId = message.message.id;
    
        // Parallel tool calls share the same ID, only count once
        if (!seenIds.has(msgId)) {
          seenIds.add(msgId);
          totalInputTokens += message.message.usage.input_tokens;
          totalOutputTokens += message.message.usage.output_tokens;
        }
      }
    }
    
    console.log(`Steps: ${seenIds.size}`);
    console.log(`Input tokens: ${totalInputTokens}`);
    console.log(`Output tokens: ${totalOutputTokens}`);
    

### 

[​](./cost-tracking.md)

Break down usage per model

The result message includes [`modelUsage`](./typescript.md)
, a map of model name to per-model token counts and cost. This is useful when you run multiple models (for example, Haiku for subagents and Opus for the main agent) and want to see where tokens are going. The following example runs a query and prints the cost and token breakdown for each model used:

    import { query } from "@anthropic-ai/claude-agent-sdk";
    
    for await (const message of query({ prompt: "Summarize this project" })) {
      if (message.type !== "result") continue;
    
      for (const [modelName, usage] of Object.entries(message.modelUsage)) {
        console.log(`${modelName}: $${usage.costUSD.toFixed(4)}`);
        console.log(`  Input tokens: ${usage.inputTokens}`);
        console.log(`  Output tokens: ${usage.outputTokens}`);
        console.log(`  Cache read: ${usage.cacheReadInputTokens}`);
        console.log(`  Cache creation: ${usage.cacheCreationInputTokens}`);
      }
    }
    

[​](./cost-tracking.md)

Accumulate costs across multiple calls
---------------------------------------------------------------------------------------------------------------------------------------------

Each `query()` call returns its own `total_cost_usd`. The SDK does not provide a session-level total, so if your application makes multiple `query()` calls (for example, in a multi-turn session or across different users), accumulate the totals yourself. The following examples run two `query()` calls sequentially, add each call’s `total_cost_usd` to a running total, and print both the per-call and combined cost:

TypeScript

Python

    import { query } from "@anthropic-ai/claude-agent-sdk";
    
    // Track cumulative cost across multiple query() calls
    let totalSpend = 0;
    
    const prompts = [\
      "Read the files in src/ and summarize the architecture",\
      "List all exported functions in src/auth.ts"\
    ];
    
    for (const prompt of prompts) {
      for await (const message of query({ prompt })) {
        if (message.type === "result") {
          totalSpend += message.total_cost_usd;
          console.log(`This call: $${message.total_cost_usd}`);
        }
      }
    }
    
    console.log(`Total spend: $${totalSpend.toFixed(4)}`);
    

[​](./cost-tracking.md)

Handle errors, caching, and token discrepancies
-------------------------------------------------------------------------------------------------------------------------------------------------------------

For accurate cost tracking, account for failed conversations, cache token pricing, and occasional reporting inconsistencies.

### 

[​](./cost-tracking.md)

Resolve output token discrepancies

In rare cases, you might observe different `output_tokens` values for messages with the same ID. When this occurs:

1.  **Use the highest value:** the final message in a group typically contains the accurate total.
2.  **Prefer the result message:** the `total_cost_usd` in the result message reflects the SDK’s accumulated estimate across all steps, so it is more reliable than summing per-step values yourself. It is still an estimate and may differ from your actual bill.
3.  **Report inconsistencies:** file issues at the [Claude Code GitHub repository](https://github.com/anthropics/claude-code/issues)
    .

### 

[​](./cost-tracking.md)

Track costs on failed conversations

Both success and error result messages include `usage` and `total_cost_usd`. If a conversation fails mid-way, you still consumed tokens up to the point of failure. Always read cost data from the result message regardless of its `subtype`.

### 

[​](./cost-tracking.md)

Track cache tokens

The Agent SDK automatically uses [prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
 to reduce costs on repeated content. You do not need to configure caching yourself. The usage object includes two additional fields for cache tracking:

*   `cache_creation_input_tokens`: tokens used to create new cache entries (charged at a higher rate than standard input tokens).
*   `cache_read_input_tokens`: tokens read from existing cache entries (charged at a reduced rate).

Track these separately from `input_tokens` to understand caching savings. In TypeScript, these fields are typed on the [`Usage`](./typescript.md)
 object. In Python, they appear as keys in the [`ResultMessage.usage`](./python.md)
 dict (for example, `message.usage.get("cache_read_input_tokens", 0)`).

[​](./cost-tracking.md)

Related documentation
-----------------------------------------------------------------------------------------------------------

*   [TypeScript SDK Reference](./typescript.md)
     - Complete API documentation
*   [SDK Overview](./overview.md)
     - Getting started with the SDK
*   [SDK Permissions](./permissions.md)
     - Managing tool permissions

Was this page helpful?

YesNo

[Rewind file changes with checkpointing](./file-checkpointing.md)
[Observability with OpenTelemetry](./observability.md)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

![Diagram showing a query producing two steps of messages. Step 1 has four assistant messages sharing the same ID and usage (count once), Step 2 has one assistant message with a new ID, and the final result message shows the estimated total_cost_usd.](https://mintcdn.com/claude-code/Dujg43sxTkuhSELI/images/agent-sdk/message-usage-flow.svg?w=2500&fit=max&auto=format&n=Dujg43sxTkuhSELI&q=85&s=60d4c3eb65c1708894a19923f4879048)

<!-- LLM NAVIGATION: This page is part of a knowledge graph.
See frontmatter for links_to (outgoing) and links_from (incoming).
Use relative paths to traverse the graph. -->

<!-- LLM Navigation
Related pages (outgoing):
  - ../cli-reference.md
  - ./file-checkpointing.md
  - ./observability.md
  - ./overview.md
  - ./permissions.md
  - ./python.md
  - ./typescript.md
Pages linking here:
  - How the agent loop works - Claude Code Docs: ./agent-loop.md
  - Rewind file changes with checkpointing - Claude Code Docs: ./file-checkpointing.md
  - Hosting the Agent SDK - Claude Code Docs: ./hosting.md
  - Observability with OpenTelemetry - Claude Code Docs: ./observability.md
  - Agent SDK reference - Python - Claude Code Docs: ./python.md
  - Agent SDK reference - TypeScript - Claude Code Docs: ./typescript.md
-->
