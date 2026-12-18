# Connectors (Custom MCP)

English · [中文](README.md)

> [!IMPORTANT]
> **This plugin is no longer maintained.** Version **1.0.8** is the final release; it receives no further features or fixes.
>
> **Why it was retired**: starting with **0.3.0**, DeepSeek Harness ships an official **Connectors** page (`@deepseek-ai/dsh-client-ui-connectors`) that natively adds, edits, tests and removes custom MCP servers, imports servers from Codex and Claude Code, shows OAuth account status, and stores secrets as credential references. The host now covers everything this plugin provided, so it is retired.
>
> **Supported DSH versions**: `>=0.2.1-rc.2 <0.2.2 || >=0.3.0-rc.1` (DSH 0.2.1-rc.2, and 0.3.0-rc.1 and later 0.3.x releases). The plugin was last verified on DSH 0.3.0-rc.4; it has not been tested on later releases and compatibility there is not guaranteed.
>
> **How to migrate**: on DSH 0.3.0+, open **Plugins → Experimental plugins**, switch on **Connectors**, and manage MCP servers from the Connectors tab of the Plugins page. Servers saved by this plugin live in the current profile's `cordis.patch.yml` (entry `dsh-custom-json-mcp`) and their secrets live in the DSH credential store; re-add the servers you need in the built-in Connectors, then disable and uninstall this plugin. See [Migrating to the built-in Connectors](#migrating-to-the-built-in-connectors).

DSH 0.3.0+ also has a built-in Connectors page. The plugin keeps its existing settings under the renamed **Custom MCP** entry. Enable each server in just one place to avoid conflicting tool names.

DSH's official `@deepseek-ai/dsh-mcp-client` handles the MCP protocol, tool registration and process cleanup. This plugin mounts one official client instance per server and provides the management page. Tools are registered as `mcp__<server>__<tool>` and become available from the next model request after the server connects.

Open **Custom MCP** in the sidebar to paste standard MCP JSON, inspect tool counts, manage connections and authorize servers with OAuth. See the [localized details](docs/detail.en.md).

## Install

In DeepSeek Harness open **Plugins → Add plugin** and enter the repository address:

```text
https://github.com/ApakohZzz/dsh-custom-json-mcp
```

Append a tag such as `#v1.0.8` to pin a version. On the DSH web profile run:

```sh
dsh plugin --profile web add https://github.com/ApakohZzz/dsh-custom-json-mcp#v1.0.8
```

Enable the plugin after installation; **Custom MCP** appears in the sidebar. Restart DSH after an upgrade when the host prompts you to. The plugin is no longer updated, so plan your move to the built-in Connectors after installing it.

## Migrating to the built-in Connectors

1. Note each server's name, transport and URL or command in this plugin. Secrets already in the credential store are never displayed, so have the original values ready.
2. On DSH 0.3.0+, open **Plugins → Experimental plugins** and switch on **Connectors**; the Plugins page gains a **Connectors** tab.
3. Inside the tab, select **Add MCP server** to re-add servers one by one, or **Import MCP servers** to import from Codex and Claude Code. Secrets are stored as `${credential:MCP_<NAME>_<FIELD>}` references when you save.
4. Once the new servers connect, disable and uninstall this plugin. Uninstalling does not delete records in the DSH credential store; remove unused entries from the credentials settings yourself.

Differences from this plugin: the built-in Connectors does not accept pasted Claude Desktop / Cursor / VS Code `mcpServers` JSON; you fill in a form or import from Codex / Claude Code instead. SSE transport is unsupported in both.

## The page

![The Connectors page: custom and plugin-registered groups, shown empty](pictures/connectors-page.png)

- **Add MCP server** opens the editor: paste JSON and see parsed servers, errors and the secrets that will move into the credential store as you type. Several servers can be added at once.
- **Custom MCP servers** are the ones added here. Each row has edit (gear), reconnect, delete (confirm twice) and an enable switch. A connected server shows a green dot and the number of active tools; a failed connection shows a blinking red dot and a warning callout with the cause and a suggested fix.
- **MCP servers from plugins** lists connections mounted by other plugins read-only, counting tools in each connection's preset scope. HTTP servers show OAuth controls only when authentication is needed or an OAuth state already exists; connections with their own token headers do not show an OAuth button. Each group sits on its own panel, which shows a short notice when the group is empty.

The gear opens the editor prefilled with the server's JSON; saving reconnects it. Secrets already in the credential store appear only as `${NAME}` references:

![Editing a server: the JSON editor and its live result](pictures/edit-json.png)

The screenshots show the Chinese interface; the page follows the DSH display language.

## Supported JSON

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:/Users/me/Documents"]
    },
    "remote": {
      "type": "http",
      "url": "https://example.com/mcp",
      "headers": { "Authorization": "Bearer ${MY_MCP_TOKEN}" }
    }
  }
}
```

- The root may be `mcpServers` (Claude Desktop, Cursor, Windsurf, Claude Code `.mcp.json`), `servers` (VS Code `mcp.json`), `mcp.servers` (VS Code settings) or a bare name → server map. JSONC comments and trailing commas are accepted.
- Local commands use `command`, `args`, `env` and `cwd`; remote servers use `type: "http"`, `"streamable-http"` or `"streamableHttp"`, `url` (`httpUrl` and `serverUrl` are accepted too) and `headers`.
- Optional fields: `disabled` / `enabled`, `toolCallTimeoutMs` (1000–3600000), and for HTTP servers `oauth.clientId`, `oauth.clientSecret`, `oauth.scope` (or `scopes`) and `oauth.callbackPort`.
- Server names may contain letters, digits, `-` and `_`, up to 32 characters, and must not collide with MCP servers of other plugins.
- Not supported: the SSE transport (use a Streamable HTTP endpoint, or connect through `mcp-remote` as a local command), `envFile`, VS Code `inputs` and `${input:…}`, and editor variables such as `${workspaceFolder}`. Unsupported fields are reported individually or marked as ignored; nothing is dropped silently.

## Credentials

- `${NAME}`, `${env:NAME}` and `${NAME:-default}` resolve through DSH credentials (stored values first, then the environment that launched DSH); `${userHome}` and `${pathSeparator}` are available too. Missing credentials can be entered directly in the editor.
- Pasted literal secrets move into the DSH credential store on save, leaving `${MCP_<SERVER>_<FIELD>}` references in the configuration: `env` and `headers` values whose names contain KEY / TOKEN / SECRET / PASSWORD / AUTH and similar, arguments like `--api-key xxx` or `--token=xxx`, `mcp-remote` style `--header "Authorization: Bearer xxx"`, and URL query parameters such as `?api_key=`. Deleting a server also removes these generated credentials.
- DSH removes inherited environment variables whose names contain KEY / TOKEN / SECRET / PASSWORD when it starts stdio servers, so secrets a server needs must be listed in `env` (references are fine).
- The editor never displays stored secrets.

## OAuth authorization

For HTTP servers without credential headers, OAuth controls appear after a 401 response, when custom JSON explicitly configures `oauth`, or when an authorization grant, pending flow or failed flow exists. Credential headers such as `Authorization`, `X-DD-MCP-TOKEN`, API keys and cookies remain managed by their original configuration; OAuth is not added alongside them. Update those tokens in the owning plugin or server configuration. Connected servers without OAuth configuration or state do not show an authorization button.

Clicking **Authorize with OAuth** starts authorization-server discovery under the MCP authorization specification (RFC 9728 / RFC 8414). The plugin registers a client dynamically when needed (RFC 7591) and completes authorization in your system browser with PKCE and the `resource` parameter, using a loopback redirect `http://127.0.0.1:<port>/callback`. Tokens are stored as DSH credential records and refreshed before they expire; the server reconnects automatically after authorization. A 401 alone does not establish OAuth support; discovery determines whether it is available.

The full flow with Tencent Cloud Lighthouse's MCP service as an example:

1. When the server requires authentication, its row reports a failed connection (401) and offers **Authorize with OAuth**.

   ![A server row failing with 401 and the Authorize with OAuth button](pictures/oauth-required.png)

2. The authorization page opens in your system browser. The row also offers **Open authorization page** and **Copy link** in case the browser does not open by itself.

   ![Left: the authorization page in the browser; right: the Connectors page waiting for it](pictures/oauth-browser.png)

3. Once authorized, the server reconnects and shows Authorized plus its active tool count; you can authorize again or revoke at any time.

   ![Authorized, with 60 tools](pictures/oauth-authorized.png)

- If the authorization server does not support dynamic registration, set a pre-registered `oauth.clientId` (plus `oauth.clientSecret` and `oauth.callbackPort` if required) in the JSON.
- For servers registered by other plugins, this plugin only adds an `Authorization` header to that MCP connection and never changes the plugin's own configuration; revoking restores the original behaviour.
- Authorization servers must use HTTPS (loopback addresses excepted).

## Security

- Adding a stdio server means allowing its command to run on this computer with your user permissions. Only add servers you trust.
- Management actions are available only to the authenticated local DSH page (the host's Host/Origin checks and browser authentication). The model gets no tool to add or remove servers.
- Server definitions are written to the current profile's `cordis.patch.yml` through DSH Settings; secrets go to the DSH credential store.

## Known limitations

- Status relies on the official client's public behaviour: reconnect states come from its log lines and tool counts from the registry view for the connection's scope. Counting preset tools does not register them globally.
- Only MCP tools are bridged; resources are served by DSH's built-in MCP resource tools and prompt templates are not supported, as with the official client.
- A model request already in progress does not gain new tools midway; tool changes apply from the next request after a server connects or disconnects.

## Development

The plugin itself needs no build step. The regression tests use pinned versions of the real Cordis, the DSH settings service and the official MCP client, together with local stdio / HTTP test servers and a local OAuth authorization server; dependencies install only under `dev/` and never enter the plugin package.

```sh
npm ci --prefix dev --ignore-scripts
node tools/generate-icon.mjs --check
node tools/validate.mjs --check-source
node --test 'test/*.test.mjs'
```

`--check-source` downloads the pinned Boxicons files and compares them byte for byte; omit it when offline. For local debugging, do not add the repository directory directly. Copy the files `npm pack` includes to a separate directory, run `npm install --omit=dev --ignore-scripts` inside it to install the runtime dependencies, and add that directory's absolute path in the plugin manager. The repository is no longer maintained and accepts no features or fixes.

## Source and license

This plugin's own code is [MIT](LICENSE). The icon uses the original `bx-mcp` glyph from [Boxicons](https://github.com/box-icons/boxicons-core); the original SVG bytes, pinned commit and SHA256 are recorded in [upstream.json](upstream.json), and the upstream [MIT license](upstream/LICENSE) is included. `icon.png` is derived deterministically by [`tools/generate-icon.mjs`](tools/generate-icon.mjs). MCP names and marks belong to their owners. The screenshots show this plugin in use; third-party pages and marks that appear in them, such as DeepSeek Harness and Tencent Cloud, belong to their respective owners. This is a community plugin with no affiliation to or endorsement from DeepSeek.
