# @presencis/regulatory-mcp *(Archived Open Research)*

> **Archived Open-Research Release:** This repository is archived in read-only mode following [Presencis Ltd](https://presencis.com/)'s transition to an independent multi-house software foundry. The bundled snapshot and stdio server remain usable offline under **Apache-2.0**, and are no longer actively maintained.

[![Presencis-com/regulatory-mcp MCP server](https://glama.ai/mcp/servers/Presencis-com/regulatory-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Presencis-com/regulatory-mcp)

Read-only [Model Context Protocol](https://modelcontextprotocol.io) server over a frozen regulatory metadata snapshot. It answers from bundled JSON, opens zero network connections, and writes no files.

Tools:

- `list_frameworks` — optional exact `jurisdiction` or `sector`
- `get_framework` — exact `id`
- `find_crosswalk` — `source_id`, optional `target_id`
- `search_compliance_qa` — `query`, optional `regulation` and `limit`
- `map_sector_obligations` — exact `sector`
- `list_health_data_gateways` / `get_health_data_gateway` — 11 global health-data secondary-use gateways

## Run from a checkout

Node.js 22 or newer.

```bash
npm install
npm run build
node dist/index.js
```

`npm test` builds and runs the stdio JSON-RPC checks.

## Clients

```json
{
  "mcpServers": {
    "presencis-regulatory": {
      "command": "npx",
      "args": ["-y", "@presencis/regulatory-mcp"]
    }
  }
}
```

## Active Presencis Open Standards

- [AI-BOM / CBOM / VSBOM Schemas (`@presencis/bom-schemas`)](https://github.com/Presencis-com/bom-schemas)
- [Offline Post-Quantum Signature & Receipt Verifier (`@presencis/halo-verify`)](https://github.com/Presencis-com/halo-verify)
- [Global Health Data Access Atlas](https://github.com/Presencis-com/health-data-access-atlas)
- [Presencis Ltd — Foundry](https://presencis.com/) · [Good Actor Charter](https://presencis.com/charter/)

Apache-2.0.
