# Agent instructions

UniFi Site Manager API MCP server for multi-site infrastructure.

Follow org defaults: https://github.com/DataKnifeAI/.github/blob/main/AGENTS.md
Shared skills: https://github.com/DataKnifeAI/agent-skills

Do not add vendor-only instruction files (`CLAUDE.md`, `.cursorrules`, Copilot
copies, Cursor `.mdc`).

## This repository

### UniFi Manager MCP

Go MCP server for UniFi Site Manager (multi-site).

## Conventions

- Prefer env / `.env.example` for Site Manager API credentials
- Keep tool handlers thin; share client code across site/host/device tools
- Do not commit live credentials
