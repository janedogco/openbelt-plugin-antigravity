---
name: openbelt-setup
description: Check the OpenBelt MCP connection and explain the next setup step. Use when asked to set up or check OpenBelt, or when OpenBelt's tools are missing.
---

# Set up OpenBelt

Check whether OpenBelt's `search` and `call` MCP tools are available.

If they are:

1. Run `call({ tool: "whoami" })` to confirm the signed-in workspace, role, and groups.
2. Run `search({ query: "" })` to confirm operations and existing apps or connections load cleanly.
3. Summarize the workspace name and what apps or connections are available, and confirm OpenBelt is ready. Do not show tokens or private data.

If the server asks for sign-in, ask the person to finish OpenBelt OAuth sign-in in their browser (pick, join, or create a workspace and approve access), then check again.

If the tools are missing, ask the person to open **Customizations -> Installed**, find **OpenBelt**, and choose **Authenticate** (or restart its MCP server). In the CLI, `/mcp` shows the server's status and logs. Never ask for a token in chat.
