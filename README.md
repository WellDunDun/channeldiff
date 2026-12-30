# ChannelDiff — Agent Skill & Remote MCP Server

[ChannelDiff](https://channeldiff.com) compares 11 social scheduling providers for agencies, including the API-only Zernio. Use the [calculator](https://channeldiff.com/calculator) to price channels, editors and approvers for one client. Use the [roster audit](https://channeldiff.com/audit) to model repeated networks and separate workspaces across clients.

- **Single-fetch agent reference:** https://channeldiff.com/llms-full.txt
- **Remote Streamable HTTP MCP endpoint:** `https://channeldiff.com/mcp` (no API key, stateless, zero affiliate links)
- **Install the Agent Skill:** `npx skills add WellDunDun/channeldiff`

## Scope & FAQ

**How does ChannelDiff handle a scheduler whose client isolation rules are unverified?**

For rosters with more than one client, ChannelDiff requires verified isolation on each eligible plan. It flags an unverified plan as `Client isolation unknown / verify with vendor`, leaves its price unset and excludes it from the cheapest-plan comparison. If the plan explicitly lacks scoped access, the reason is `No scoped access`. A scheduler can still qualify through another plan that meets all requirements. The isolation check does not apply to a single client.

## Connect Remote MCP

**Claude Code**
```sh
claude mcp add --transport http channeldiff https://channeldiff.com/mcp
```

**Cursor / Streamable HTTP JSON**
```json
{
  "mcpServers": {
    "channeldiff": {
      "url": "https://channeldiff.com/mcp"
    }
  }
}
```

> **Privacy note:** Pass only synthetic or sanitized counts/CSVs to remote `/mcp`. For real client rosters, use the browser-local auditor at `https://channeldiff.com/audit` (zero network requests while auditing). This repository and MCP server contain zero affiliate links.

MIT · Daniel Petro
