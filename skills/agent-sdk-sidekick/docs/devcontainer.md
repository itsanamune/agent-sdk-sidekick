---
title: Development containers - Claude Code Docs
canonical_url: https://code.claude.com/docs/en/devcontainer
description: Learn about the Claude Code development container for teams that need
  consistent, secure environments.
crawled_at: '2026-04-18T15:30:58.512460+00:00'
links_to:
- ./agent-sdk/overview.md
- ./cli-reference.md
---
[Skip to main content](./devcontainer.md)

[Claude Code Docs home page![light logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/light.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=78fd01ff4f4340295a4f66e2ea54903c)![dark logo](https://mintcdn.com/claude-code/c5r9_6tjPMzFdDDT/logo/dark.svg?fit=max&auto=format&n=c5r9_6tjPMzFdDDT&q=85&s=1298a0c3b3a1da603b190d0de0e31712)](https://code.claude.com/docs/en/overview)

![US](https://d3gk2c5xim1je2.cloudfront.net/flags/US.svg)

English

Search...

Ctrl KAsk AI

Search...

Navigation

Deployment

Development containers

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

*   [Key features](./devcontainer.md)
    
*   [Getting started in 4 steps](./devcontainer.md)
    
*   [Configuration breakdown](./devcontainer.md)
    
*   [Security features](./devcontainer.md)
    
*   [Customization options](./devcontainer.md)
    
*   [Example use cases](./devcontainer.md)
    
*   [Secure client work](./devcontainer.md)
    
*   [Team onboarding](./devcontainer.md)
    
*   [Consistent CI/CD environments](./devcontainer.md)
    
*   [Related resources](./devcontainer.md)
    

The reference [devcontainer setup](https://github.com/anthropics/claude-code/tree/main/.devcontainer)
 and associated [Dockerfile](https://github.com/anthropics/claude-code/blob/main/.devcontainer/Dockerfile)
 offer a preconfigured development container that you can use as is, or customize for your needs. This devcontainer works with the Visual Studio Code [Dev Containers extension](https://code.visualstudio.com/docs/devcontainers/containers)
 and similar tools. The container’s enhanced security measures (isolation and firewall rules) allow you to run `claude --dangerously-skip-permissions` to bypass permission prompts for unattended operation.

While the devcontainer provides substantial protections, no system is completely immune to all attacks. When executed with `--dangerously-skip-permissions`, devcontainers don’t prevent a malicious project from exfiltrating anything accessible in the devcontainer including Claude Code credentials. We recommend only using devcontainers when developing with trusted repositories. Always maintain good security practices and monitor Claude’s activities.

[​](./devcontainer.md)

Key features
------------------------------------------------------------------------------

*   **Production-ready Node.js**: Built on Node.js 20 with essential development dependencies
*   **Security by design**: Custom firewall restricting network access to only necessary services
*   **Developer-friendly tools**: Includes git, ZSH with productivity enhancements, fzf, and more
*   **Seamless VS Code integration**: Pre-configured extensions and optimized settings
*   **Session persistence**: Preserves command history and configurations between container restarts
*   **Works everywhere**: Compatible with macOS, Windows, and Linux development environments

[​](./devcontainer.md)

Getting started in 4 steps
----------------------------------------------------------------------------------------------------------

1.  Install VS Code and the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
    
2.  Clone the [Claude Code reference implementation](https://github.com/anthropics/claude-code/tree/main/.devcontainer)
     repository
3.  Open the repository in VS Code
4.  When prompted, click “Reopen in Container” (or use Command Palette: Cmd+Shift+P → “Dev Containers: Reopen in Container”)

Once the container finishes building, open a terminal in VS Code with `` Ctrl+` `` and run `claude` to authenticate and start your first session. The container has Claude Code preinstalled, so you can begin working immediately. Your project files are mounted into the container, and any code Claude writes appears in your local repository.

[​](./devcontainer.md)

Configuration breakdown
----------------------------------------------------------------------------------------------------

The devcontainer setup consists of three primary components:

*   [**devcontainer.json**](https://github.com/anthropics/claude-code/blob/main/.devcontainer/devcontainer.json)
    : Controls container settings, extensions, and volume mounts
*   [**Dockerfile**](https://github.com/anthropics/claude-code/blob/main/.devcontainer/Dockerfile)
    : Defines the container image and installed tools
*   [**init-firewall.sh**](https://github.com/anthropics/claude-code/blob/main/.devcontainer/init-firewall.sh)
    : Establishes network security rules

[​](./devcontainer.md)

Security features
----------------------------------------------------------------------------------------

The container implements a multi-layered security approach with its firewall configuration:

*   **Precise access control**: Restricts outbound connections to whitelisted domains only (npm registry, GitHub, Claude API, etc.)
*   **Allowed outbound connections**: The firewall permits outbound DNS and SSH connections
*   **Default-deny policy**: Blocks all other external network access
*   **Startup verification**: Validates firewall rules when the container initializes
*   **Isolation**: Creates a secure development environment separated from your main system

[​](./devcontainer.md)

Customization options
------------------------------------------------------------------------------------------------

The devcontainer configuration is designed to be adaptable to your needs:

*   Add or remove VS Code extensions based on your workflow
*   Modify resource allocations for different hardware environments
*   Adjust network access permissions
*   Customize shell configurations and developer tooling

[​](./devcontainer.md)

Example use cases
----------------------------------------------------------------------------------------

### 

[​](./devcontainer.md)

Secure client work

Use devcontainers to isolate different client projects, ensuring code and credentials never mix between environments.

### 

[​](./devcontainer.md)

Team onboarding

New team members can get a fully configured development environment in minutes, with all necessary tools and settings pre-installed.

### 

[​](./devcontainer.md)

Consistent CI/CD environments

Mirror your devcontainer configuration in CI/CD pipelines to ensure development and production environments match.

[​](./devcontainer.md)

Related resources
----------------------------------------------------------------------------------------

*   [VS Code devcontainers documentation](https://code.visualstudio.com/docs/devcontainers/containers)
    
*   [Claude Code security best practices](https://code.claude.com/docs/en/security)
    
*   [Enterprise network configuration](https://code.claude.com/docs/en/network-config)
    

Was this page helpful?

YesNo

[LLM gateway](https://code.claude.com/docs/en/llm-gateway)

Ctrl+I

Assistant

Responses are generated using AI and may contain mistakes.

<!-- LLM NAVIGATION: This page is part of a knowledge graph.
See frontmatter for links_to (outgoing) and links_from (incoming).
Use relative paths to traverse the graph. -->

<!-- LLM Navigation
Related pages (outgoing):
  - ./agent-sdk/overview.md
  - ./cli-reference.md
-->
