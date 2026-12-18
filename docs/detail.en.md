## Connection types

| Source | How to connect |
| --- | --- |
| Local stdio | Provide `command` and `args`, with optional `env` and `cwd`. The command runs as the current user on the DSH host. |
| Remote Streamable HTTP | Provide the server `url` and required headers. Use the page to authorize servers that support MCP OAuth. |
| Plugin-registered server | View connection status and tool counts. Authorize eligible HTTP connections here and manage other settings in the owning plugin. |

## Get started

1. Enable the plugin, open **Custom MCP** in the sidebar, and select **Add MCP server**.
2. Paste a configuration containing `mcpServers` or `servers`. The editor accepts JSONC and previews the parsed servers and missing credentials before saving.
3. Select **Save and connect**, then check the connection status and tool count. Tool changes apply from the next model request.

> Add local commands from sources you trust. On save, recognized plaintext secrets move to the DSH credential store and the configuration keeps references. For an SSE-only server, use its Streamable HTTP endpoint if available or connect through a local bridge.
