# Tablogs Admin Plugins for Claude

Installable Claude plugins for Tablogs internal tooling — knowledge base, admin workflows, etc.

The plugins are designed to be installed directly from the Claude Desktop or Claude Code plugin manager — no Node.js, no config file editing.

## Available plugins

### tablogs-kb

Bridge to the Tablogs Knowledge Base. Lets Claude search, read, create, and update KB articles directly from a conversation.

See [`tablogs-kb/README.md`](./tablogs-kb/README.md) for setup details (token + environment variables).

## Install

In Claude Desktop or Claude Code, add this marketplace:

```
/plugin marketplace add TabLogs/tablogs-admin-mcp
```

Or via the Claude Desktop UI: **Customize → Plugins → +** → **Add marketplace** → paste `TabLogs/tablogs-admin-mcp`.

Then install individual plugins:

```
/plugin install tablogs-kb@tablogs
```

## Notes

- This repo is **public** — it contains plugin manifests only.
- The MCP server implementation lives in the private repo `TabLogs/tablogs-mcp-server`.
- Each user supplies their own token + URL via environment variables (see the per-plugin README). No shared secrets are committed here.
