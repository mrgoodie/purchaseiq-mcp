# Installing the PurchaseIQ MCP server (instructions for AI agents)

This server is **remote and hosted**. There is nothing to download, clone, build, or run. Installation means adding one entry to the MCP client's configuration file.

| Fact | Value |
|---|---|
| Endpoint | `https://purchaseiq.io/api/mcp` |
| Transport | **Streamable HTTP** (stateless JSON-RPC over POST). The endpoint does not accept SSE connections; a GET returns HTTP 405. |
| Auth | None required. Free tier: 10 `tools/call` per day per IP. `initialize` and `tools/list` are always free. |
| Tool | `analyze_purchase` (the only tool) |

## Cline

1. Open Cline's MCP settings file `cline_mcp_settings.json` (Cline panel → MCP Servers → *Configure MCP Servers*).
2. Merge this entry into the `mcpServers` object. **The `"type": "streamableHttp"` field is required.** Without it, Cline defaults to the legacy SSE transport and the connection fails with `SSE error: Non-200 status code (405)`.

```json
{
  "mcpServers": {
    "purchaseiq": {
      "type": "streamableHttp",
      "url": "https://purchaseiq.io/api/mcp"
    }
  }
}
```

3. Reload the window: Command Palette → **Developer: Reload Window**. New MCP servers are not picked up until the window reloads. (Do not attempt `code --reload-window`; that flag does not exist.)
4. Verify: the MCP servers panel shows `purchaseiq` connected with one tool, `analyze_purchase`.
5. Test with a call such as:

```json
{ "url": "https://www.currys.co.uk" }
```

A JSON result containing `verdict`, `score`, `topFlags`, and `reason` confirms the installation works.

## Claude Code

```bash
claude mcp add --transport http purchaseiq https://purchaseiq.io/api/mcp
```

## Cursor, Claude Desktop, and other MCP clients

These clients detect the transport automatically; the minimal entry is enough:

```json
{
  "mcpServers": {
    "purchaseiq": {
      "url": "https://purchaseiq.io/api/mcp"
    }
  }
}
```

## Troubleshooting

- **`405` on connect**: the client opened an SSE (GET) connection. Use streamable HTTP. In Cline, add `"type": "streamableHttp"` to the server entry.
- **Rate limit response on `tools/call`**: the free tier is 10 checks per day per IP. Handshakes do not count. For unlimited use, send `Authorization: Bearer <key>` with a key from [purchaseiq.io/mcp](https://purchaseiq.io/mcp).
- There is no local process, no dependencies, and no state to reset. If the endpoint answers `initialize`, the installation is correct.

## Disclaimer

PurchaseIQ provides automated, informational risk signals derived from public
data sources. Output is **not** financial, legal, or purchasing advice, and a
"proceed" verdict is not an endorsement or guarantee. Verify independently
before acting. Full terms: https://purchaseiq.io/terms

When relaying verdicts to a user, include the `disclaimer` field from the tool response.
