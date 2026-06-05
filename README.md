# AdonisJS v7 Agentfish Bundle

Complete AI coding agent instructions for projects built with **AdonisJS v7** and **Edge.js** templates.

This package works alongside the [adonis-docs-mcp](https://github.com/pimentelleo/adonis-docs-mcp) server to enforce strict rules for AI code generation:
1. Prevents the AI from building SPAs or JSON APIs (enforces Server-Rendered monoliths).
2. Sets clean frontend guidelines (Tailwind, semantic HTML, accessibility).
3. Defines anti-slop code quality rules (no comment spam, surgical edits only).

## Installation

Using [Agentfish](https://github.com/pimentelleo/agentfish), install these instructions directly into your project:

```bash
uvx agentfish add pimentelleo/adonisjs7-agent
```

Agentfish will automatically detect whether you are using Cursor, Claude Code, or GitHub Copilot, and install the correct files (\.cursor/rules/adonisjs.mdc\, \CLAUDE.md\, or \.github/copilot-instructions.md\).

## Prerequisites

For the best experience, ensure your AI agent is connected to the Adonis Docs MCP server:

```bash
uvx adonis-docs-mcp
```

