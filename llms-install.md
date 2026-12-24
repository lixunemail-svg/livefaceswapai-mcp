# Installing LiveFaceSwapAI MCP Server

LiveFaceSwapAI provides a hosted remote MCP server over Streamable HTTP. No local installation or API key is required.

- Endpoint: `https://livefaceswapai.app/api/mcp`
- Docs: `https://livefaceswapai.app/mcp`

## Claude Code

```bash
claude mcp add --transport http livefaceswapai https://livefaceswapai.app/api/mcp
```

## Cursor / Claude Desktop / Cline / Windsurf

Add the following server under `mcpServers` in your client's MCP configuration file:

```json
{
  "mcpServers": {
    "livefaceswapai": {
      "type": "http",
      "url": "https://livefaceswapai.app/api/mcp"
    }
  }
}
```
