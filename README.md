# LiveFaceSwapAI MCP Server

Official remote **Model Context Protocol (MCP)** server for [LiveFaceSwapAI](https://livefaceswapai.app) — cloud real-time AI face swap, live restyle, virtual try-on, and Vidu S3 AI video calls for webcams, browser video calls, and desktop virtual cameras.

- **Website:** https://livefaceswapai.app
- **MCP Documentation:** https://livefaceswapai.app/mcp
- **Remote Streamable HTTP Endpoint:** `https://livefaceswapai.app/api/mcp`
- **Pricing & Free Trial:** https://livefaceswapai.app/pricing (60 free signup credits, no card required)
- **Browser Extension:** [Chrome Web Store](https://chromewebstore.google.com/detail/livefaceswapai/eaoeaafnijpkfcffppnkpokkdfgcdiop) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/livefaceswapai/ilkfnnjjdjeccmnpjpgjnknneopeegil)
- **Support:** support@livefaceswapai.app

## Quick Connect (Zero Install, No API Key)

### Claude Code

```bash
claude mcp add --transport http livefaceswapai https://livefaceswapai.app/api/mcp
```

### Cursor / Claude Desktop / Codex / Cline

Add this entry to your MCP configuration file:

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

## Available Tools

| Tool | Description |
| --- | --- |
| `list_presets` | List built-in Face Swap, Restyle, Virtual Try-On, and Vidu S3 AI Video Call character presets by category with preview URLs and studio launch links. |
| `get_models_and_pricing` | Retrieve current live AI models (`Standard X2.2`, `Fast X2.2-Flash`, `Vidu S3`, `Vidu S3 AI Video Call`), resolutions, credit rates per second, free signup credits, subscriptions, and credit packs. |
| `build_launch_url` | Generate localized launch URLs (`en` / `jp`) for the Web Studio, AI Video Call, Desktop Virtual Camera, Browser Extension, Pricing, or platform-specific guides. |
| `get_platform_setup_guide` | Return step-by-step virtual-camera setup instructions for Zoom, Google Meet, Discord, Microsoft Teams, StreamYard, Riverside, Whereby, OBS, Twitch, and YouTube. |

## Verification

You can verify the remote endpoint directly:

```bash
curl -s https://livefaceswapai.app/api/mcp
```

Or send a standard MCP `tools/list` request:

```bash
curl -s -X POST https://livefaceswapai.app/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Privacy & Responsible Use

Webcam streams never pass through MCP. Live webcam capture and face transformation always run interactively in the user's browser, extension, or desktop app. See [Privacy Policy](https://livefaceswapai.app/privacy) and [Acceptable Use Policy](https://livefaceswapai.app/acceptable-use).

## License

MIT
