# OpenBelt for Google Antigravity

Build and run small web apps for your workspace over MCP. [OpenBelt](https://openbelt.com) hosts apps with data, realtime updates, server functions, preview environments, and shared workspace connections, with no build step and instant deploys.

## Install

From GitHub:

```bash
agy plugin install https://github.com/janedogco/openbelt-plugin-antigravity
```

Once OpenBelt is listed in the Antigravity Marketplace, you can also open **Customizations -> Marketplace**, search for **OpenBelt**, and choose **Add**.

## Sign in

The plugin connects to `https://openbelt.com/mcp` over Streamable HTTP with OAuth:

- **App:** open **Customizations -> Installed**, find **OpenBelt**, and choose **Authenticate**.
- **CLI:** run `/mcp`, select `openbelt_cloud`, and choose **Authenticate**.

OpenBelt opens in your browser. Sign in, pick or create a workspace, and approve access.

## Use

Try asking:

- "Show me the apps and connections in my OpenBelt workspace."
- "Build a small tracker app in OpenBelt and prove it works."
- "Check my OpenBelt connection."

## What this plugin includes

- `mcp_config.json`: hosted OpenBelt MCP server (`https://openbelt.com/mcp`, Streamable HTTP + OAuth).
- `skills/using-openbelt`: how to discover operations with `search`, run them with `call`, and read live docs from the server.
- `skills/openbelt-setup`: quick connection check and sign-in guide.

Running a self-hosted OpenBelt instance? Add `https://<workspace>.<your-domain>/mcp` to `~/.gemini/config/mcp_config.json` instead:

```json
{
  "mcpServers": {
    "openbelt": { "serverUrl": "https://<workspace>.<your-domain>/mcp" }
  }
}
```

## Development

```bash
agy plugin validate --strict .
agy plugin install .
```

## Support

[openbelt.com](https://openbelt.com) · [OpenBelt source](https://github.com/janedogco/openbelt) · [Issues](https://github.com/janedogco/openbelt-plugin-antigravity/issues) · [hello@openbelt.com](mailto:hello@openbelt.com)

## License

MIT
