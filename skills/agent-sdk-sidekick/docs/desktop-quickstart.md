---
title: Get started with the desktop app - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/desktop-quickstart
description: Install Claude Code on desktop and start your first coding session
crawled_at: '2026-04-18T15:30:56.293598+00:00'
links_to:
- ./agent-sdk/overview.md
- ./best-practices.md
- ./claude-code-on-the-web.md
- ./cli-reference.md
- ./commands.md
- ./common-workflows.md
- ./desktop-scheduled-tasks.md
- ./desktop.md
links_from:
- title: Use Claude Code Desktop - Claude Code Docs
  path: ./desktop.md
---
[Skip to main content](./desktop-quickstart.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl KAsk AI

Search...

Navigation

Claude Code on desktop

Get started with the desktop app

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

*   [Install](./desktop-quickstart.md)
    
*   [Start your first session](./desktop-quickstart.md)
    
*   [Now what?](./desktop-quickstart.md)
    
*   [Coming from the CLI?](./desktop-quickstart.md)
    
*   [What’s next](./desktop-quickstart.md)
    

The desktop app gives you Claude Code with a graphical interface built for running multiple sessions side by side: a sidebar for managing parallel work, a drag-and-drop layout with an integrated terminal and file editor, visual diff review, live app preview, GitHub PR monitoring with auto-merge, and scheduled tasks. No terminal required.

[Download for macOS\
------------------\
\
Universal build for Intel and Apple Silicon](https://claude.ai/api/desktop/darwin/universal/dmg/latest/redirect?utm_source=claude_code&utm_medium=docs)

[Download for Windows\
--------------------\
\
For x64 processors](https://claude.ai/api/desktop/win32/x64/setup/latest/redirect?utm_source=claude_code&utm_medium=docs)

For Windows ARM64, download the [ARM64 installer](https://claude.ai/api/desktop/win32/arm64/setup/latest/redirect?utm_source=claude_code&utm_medium=docs)
. Linux is not supported.

Claude Code requires a [Pro, Max, Team, or Enterprise subscription](https://claude.com/pricing?utm_source=claude_code&utm_medium=docs&utm_content=desktop_quickstart_pricing)
.

This page walks through installing the app and starting your first session. If you’re already set up, see [Use Claude Code Desktop](./desktop.md)
 for the full reference. The desktop app has three tabs:

*   **Chat**: General conversation with no file access, similar to claude.ai.
*   **Cowork**: An autonomous background agent that works on tasks in a cloud VM with its own environment. It can run independently while you do other work.
*   **Code**: An interactive coding assistant with direct access to your local files. You review and approve each change in real time.

Chat and Cowork are covered in the [Claude Desktop support articles](https://support.claude.com/en/collections/16163169-claude-desktop)
. This page focuses on the **Code** tab.

[​](./desktop-quickstart.md)

Install
--------------------------------------------------------------------------

1

[](./desktop-quickstart.md)

Install and sign in

Download the installer for your platform from the links above and run it. Launch Claude from your Applications folder on macOS or the Start menu on Windows, then sign in with your Anthropic account.

2

[](./desktop-quickstart.md)

Open the Code tab

Click the **Code** tab at the top center. If clicking Code prompts you to upgrade, you need to [subscribe to a paid plan](https://claude.com/pricing?utm_source=claude_code&utm_medium=docs&utm_content=desktop_quickstart_upgrade)
 first. If it prompts you to sign in online, complete the sign-in and restart the app. If you see a 403 error, see [authentication troubleshooting](./desktop.md)
.

The desktop app includes Claude Code. You don’t need to install Node.js or the CLI separately. To use `claude` from the terminal, install the CLI separately. See [Get started with the CLI](https://code.claude.com/docs/en/quickstart)
.

[​](./desktop-quickstart.md)

Start your first session
------------------------------------------------------------------------------------------------------------

With the Code tab open, choose a project and give Claude something to do.

1

[](./desktop-quickstart.md)

Choose an environment and folder

Select **Local** to run Claude on your machine using your files directly. Click **Select folder** and choose your project directory.

Start with a small project you know well. It’s the fastest way to see what Claude Code can do. On Windows, [Git](https://git-scm.com/downloads/win)
 must be installed for local sessions to work. Most Macs include Git by default.

You can also select:

*   **Remote**: Run sessions on Anthropic’s cloud infrastructure that continue even if you close the app. Remote sessions use the same infrastructure as [Claude Code on the web](./claude-code-on-the-web.md)
    .
*   **SSH**: Connect to a remote machine over SSH (your own servers, cloud VMs, or dev containers). Claude Code must be installed on the remote machine.

2

[](./desktop-quickstart.md)

Choose a model

Select a model from the dropdown next to the send button. See [models](https://code.claude.com/docs/en/model-config#available-models)
 for a comparison of Opus, Sonnet, and Haiku. You can change the model later from the same dropdown.

3

[](./desktop-quickstart.md)

Tell Claude what to do

Type what you want Claude to do:

*   `Find a TODO comment and fix it`
*   `Add tests for the main function`
*   `Create a CLAUDE.md with instructions for this codebase`

A [session](./desktop.md)
 is a conversation with Claude about your code. Each session tracks its own context and changes, so you can work on multiple tasks without them interfering with each other.

4

[](./desktop-quickstart.md)

Review and accept changes

By default, the Code tab starts in [Ask permissions mode](./desktop.md)
, where Claude proposes changes and waits for your approval before applying them. You’ll see:

1.  A [diff view](./desktop.md)
     showing exactly what will change in each file
2.  Accept/Reject buttons to approve or decline each change
3.  Real-time updates as Claude works through your request

If you reject a change, Claude will ask how you’d like to proceed differently. Your files aren’t modified until you accept.

[​](./desktop-quickstart.md)

Now what?
-----------------------------------------------------------------------------

You’ve made your first edit. For the full reference on everything Desktop can do, see [Use Claude Code Desktop](./desktop.md)
. Here are some things to try next. **Interrupt and steer.** You can interrupt Claude at any point. If it’s going down the wrong path, click the stop button or type your correction and press **Enter**. Claude stops what it’s doing and adjusts based on your input. You don’t have to wait for it to finish or start over. **Give Claude more context.** Type `@filename` in the prompt box to pull a specific file into the conversation, attach images and PDFs using the attachment button, or drag and drop files directly into the prompt. The more context Claude has, the better the results. See [Add files and context](./desktop.md)
. **Use skills for repeatable tasks.** Type `/` or click **+** → **Slash commands** to browse [built-in commands](./commands.md)
, [custom skills](https://code.claude.com/docs/en/skills)
, and plugin skills. Skills are reusable prompts you can invoke whenever you need them, like code review checklists or deployment steps. **Review changes before committing.** After Claude edits files, a `+12 -1` indicator appears. Click it to open the [diff view](./desktop.md)
, review modifications file by file, and comment on specific lines. Claude reads your comments and revises. Click **Review code** to have Claude evaluate the diffs itself and leave inline suggestions. **Adjust how much control you have.** Your [permission mode](./desktop.md)
 controls the balance. Ask permissions (default) requires approval before every edit. Auto accept edits auto-accepts file edits for faster iteration. Plan mode lets Claude map out an approach without touching any files, which is useful before a large refactor. **Add plugins for more capabilities.** Click the **+** button next to the prompt box and select **Plugins** to browse and install [plugins](./desktop.md)
 that add skills, agents, MCP servers, and more. **Arrange your workspace.** Drag the chat, diff, terminal, file, and preview panes into whatever layout you want. Open the terminal with **Ctrl+\`** to run commands alongside your session, or click a file path to open it in the file pane. See [Arrange your workspace](./desktop.md)
. **Preview your app.** Click the **Preview** dropdown to run your dev server directly in the desktop. Claude can view the running app, test endpoints, inspect logs, and iterate on what it sees. See [Preview your app](./desktop.md)
. **Track your pull request.** After opening a PR, Claude Code monitors CI check results and can automatically fix failures or merge the PR once all checks pass. See [Monitor pull request status](./desktop.md)
. **Put Claude on a schedule.** Set up [scheduled tasks](./desktop-scheduled-tasks.md)
 to run Claude automatically on a recurring basis: a daily code review every morning, a weekly dependency audit, or a briefing that pulls from your connected tools. **Scale up when you’re ready.** Open [parallel sessions](./desktop.md)
 from the sidebar to work on multiple tasks at once, each in its own Git worktree, and open the [tasks pane](./desktop.md)
 to watch the subagents and background commands a session has running. Open a [side chat](./desktop.md)
 to ask a question without derailing the main thread. Send [long-running work to the cloud](./desktop.md)
 so it continues even if you close the app, or [continue a session on the web or in your IDE](./desktop.md)
 if a task takes longer than expected. [Connect external tools](./desktop.md)
 like GitHub, Slack, and Linear to bring your workflow together.

[​](./desktop-quickstart.md)

Coming from the CLI?
---------------------------------------------------------------------------------------------------

Desktop runs the same engine as the CLI with a graphical interface. You can run both simultaneously on the same project, and they share configuration (CLAUDE.md files, MCP servers, hooks, skills, and settings). For a full comparison of features, flag equivalents, and what’s not available in Desktop, see [CLI comparison](./desktop.md)
.

[​](./desktop-quickstart.md)

What’s next
------------------------------------------------------------------------------------------

*   [Use Claude Code Desktop](./desktop.md)
    : permission modes, parallel sessions, diff view, connectors, and enterprise configuration
*   [Troubleshooting](./desktop.md)
    : solutions to common errors and setup issues
*   [Best practices](./best-practices.md)
    : tips for writing effective prompts and getting the most out of Claude Code
*   [Common workflows](./common-workflows.md)
    : tutorials for debugging, refactoring, testing, and more

Was this page helpful?

YesNo

[Ultrareview](https://code.claude.com/docs/en/ultrareview)
[Reference](./desktop.md)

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
  - ./claude-code-on-the-web.md
  - ./cli-reference.md
  - ./commands.md
  - ./common-workflows.md
  - ./desktop-scheduled-tasks.md
  - ./desktop.md
Pages linking here:
  - Use Claude Code Desktop - Claude Code Docs: ./desktop.md
-->
