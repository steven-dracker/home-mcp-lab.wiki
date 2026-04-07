# Home MCP Compliance Lab

Home MCP Compliance Lab is a home-built platform for designing, testing, and governing MCP-based projects with stronger visibility, workflow discipline, and reusable project standards.

The lab is not just a collection of experiments. It acts as a lightweight control plane for how new MCP-governed repositories are structured, how work is handed off between ChatGPT and Claude Code, and how projects recover state cleanly across sessions.

## What This Project Does

The platform is designed to support three goals:

1. **Operational visibility**  
   Improve understanding of how MCP-enabled systems and agent-assisted workflows behave in practice.

2. **Governed project execution**  
   Standardize how new repos are bootstrapped, how state is carried, and how work moves through prompts, branches, PRs, and handoffs.

3. **Reusable project scaffolding**  
   Provide a project bootstrap kit so new governed repos can start with a consistent operating model instead of inventing workflow from scratch.

## Core Operating Model

The lab uses a structured workflow model:

- **ChatGPT** acts as architect and scope enforcer
- **Claude Code** acts as executor and repo modifier
- **The operator** controls approvals, merges, pacing, and session boundaries

Dynamic state is carried in **handoffs**.  
Durable behavioral rules live in **primers**.  
GitHub is the canonical source of truth for merged repository state.

## Current Platform Capabilities

The platform now includes a reusable bootstrap kit for new MCP-governed repositories, including:

- project primer template
- Claude boot block template
- handoff system
- workflow rules
- repo setup guidance
- operator guide template
- backlog / issue-management starter layer
- MCP node starter structure
- bootstrap validation guidance

This kit was used to bootstrap the first real consumer repo:

- `linkedin-thought-leadership`

## Wiki Index

### Bootstrap Kit
- [Operator Guide Template](https://github.com/steven-dracker/home-mcp-lab/wiki/Operator-Guide)
- [Repo Setup Checklist](https://github.com/steven-dracker/home-mcp-lab/wiki/Repo-Setup-Checklist)
- [Example Repo Structure](https://github.com/steven-dracker/home-mcp-lab/wiki/Example-Repo-Structure)
- [Bootstrap Usage](https://github.com/steven-dracker/home-mcp-lab/wiki/Bootstrap-Usage)
- [Bootstrap Validation Checklist](https://github.com/steven-dracker/home-mcp-lab/wiki/Bootstrap-Validation-Checklist)
- [Claude Boot Block Template](https://github.com/steven-dracker/home-mcp-lab/wiki/Claude-Boot-Block-Template)
- [ChatGPT Primer Template](https://github.com/steven-dracker/home-mcp-lab/wiki/ChatGPT-Session-Primer-Template)
- [First Session Checklist](https://github.com/steven-dracker/home-mcp-lab/wiki/First-Session-Checklist)

## How To Use This Wiki

Use this wiki as the human-readable entry point into the platform.

- Start here to understand the platform model
- Use the linked pages when bootstrapping a new governed repo
- Refer back to the templates and checklists during repo setup and state recovery

For the most current repo state, use the repository handoffs and merged PR history rather than relying on wiki pages alone.

## Status

This wiki is still evolving, but the platform is now beyond initial setup and has an operational bootstrap kit in active use.