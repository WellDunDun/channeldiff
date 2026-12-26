# ChannelDiff — Agent Skill & Remote MCP Server

Compare agency social media scheduler pricing across **Postiz**, **Buffer**, **Ordinal**, **OmniSocials**, **Zernio** (API-only), **Hootsuite**, and **Sprout Social** — modeling repeated networks, per-client approver seats, client workspace isolation, and channel tier cliffs.

- **Website & zero-upload browser CSV auditor:** https://channeldiff.com/audit
- **Single-fetch agent reference:** https://channeldiff.com/llms-full.txt
- **Remote Streamable HTTP MCP endpoint:** `https://channeldiff.com/mcp` (no API key, stateless, zero affiliate links)
- **Install the Agent Skill:** `npx skills add WellDunDun/channeldiff`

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
