# 连接器（自定义 MCP）

中文 · [English](README.en.md)

> [!IMPORTANT]
> **本插件已停止维护。** 最后版本为 **1.0.8**，不再接受功能更新或缺陷修复。
>
> **停止维护的原因**：DeepSeek Harness 自 **0.3.0** 起内置了官方「连接器」页面（`@deepseek-ai/dsh-client-ui-connectors`），原生支持在界面中添加、编辑、测试、删除自定义 MCP 服务器，从 Codex 与 Claude Code 导入配置，显示 OAuth 账号状态，并把密钥以凭据引用保存。本插件提供的功能已由宿主覆盖，因此不再继续维护。
>
> **支持的 DSH 版本范围**：`>=0.2.1-rc.2 <0.2.2 || >=0.3.0-rc.1`（即 DSH 0.2.1-rc.2，以及 0.3.0-rc.1 及更高的 0.3.x 版本）。本插件在 DSH 0.3.0-rc.4 上完成最后验证；未在更高版本上测试，不保证兼容。
>
> **如何迁移**：在 DSH 0.3.0+ 中打开 **插件 → 实验性插件**，开启 **连接器**，即可在插件页的「连接器」标签中管理 MCP 服务器。本插件保存的服务器定义位于当前 profile 的 `cordis.patch.yml`（`dsh-custom-json-mcp` 条目），密钥位于 DSH 凭据库；迁移时请在内置连接器中重新添加所需的服务器，再停用并卸载本插件。详见[迁移到内置连接器](#迁移到内置连接器)。

在左侧栏打开 **自定义 MCP**，粘贴标准 MCP JSON 即可添加服务器、查看工具数、管理连接或完成 OAuth 授权。见[双语详情](docs/detail.zh.md)。

DSH 0.3.0+ 另有内置「连接器」。本插件保留原有配置，侧栏入口由「连接器」改为「自定义 MCP」。同一服务器只在一处启用，以免工具名冲突。

实际的 MCP 协议、工具注册与子进程回收由 DSH 内置的官方 `@deepseek-ai/dsh-mcp-client` 负责；本插件为每个服务器挂载一个官方客户端实例，并提供管理界面。工具以 `mcp__<服务器名>__<工具名>` 注册，连接成功后从下一次模型请求起可用。

## 安装

在 DeepSeek Harness 打开 **插件 → 添加插件**，填入仓库地址：

```text
https://github.com/ApakohZzz/dsh-custom-json-mcp
```

需要固定版本时在地址后加标签，例如 `#v1.0.8`。DSH Web 版可运行：

```sh
dsh plugin --profile web add https://github.com/ApakohZzz/dsh-custom-json-mcp#v1.0.8
```

安装后启用插件，左侧栏出现 **自定义 MCP**；升级后请按宿主提示重启 DSH。本插件不再更新，安装后请规划迁移到内置连接器。

## 迁移到内置连接器

1. 记下本插件中各服务器的名称、传输类型与地址或命令（已存入凭据库的密钥不会回显，请准备原始值）。
2. 在 DSH 0.3.0+ 中打开 **插件 → 实验性插件**，开启 **连接器**；插件页会出现「连接器」标签。
3. 在标签内点击 **添加 MCP 服务器** 逐个重新添加，或用 **导入 MCP 服务器** 从 Codex 与 Claude Code 导入；密钥会在保存时以 `${credential:MCP_<名称>_<字段>}` 引用存入凭据库。
4. 确认新服务器连接正常后，停用并卸载本插件。卸载不会删除 DSH 凭据库中的记录；不再使用的条目可在凭据设置中手动移除。

内置连接器与本插件的差异：内置连接器不支持直接粘贴 Claude Desktop / Cursor / VS Code 的 `mcpServers` JSON，而是通过表单逐项填写或从 Codex / Claude Code 导入；SSE 传输在两者中均不受支持。

## 页面

![连接器页面：自定义与插件注册两个分组，暂无服务器时显示空状态](pictures/connectors-page.png)

- **添加 MCP 服务器**：打开配置页，粘贴 JSON，实时显示解析结果、错误与将要存入凭据库的密钥。可一次添加多个服务器。
- **自定义 MCP 服务器**：在本页添加的服务器。每行提供编辑（齿轮）、重新连接、删除（两次确认）与启停开关。已连接时显示绿点和激活的工具数；连接失败时显示闪烁红点，并用警告框给出原因和处理建议。
- **插件注册的 MCP 服务器**：其他插件挂载的 MCP 连接，只读展示，工具数按连接所属的预设作用域统计。HTTP 服务器仅在需要身份验证或已有 OAuth 授权状态时显示授权控件；使用自带令牌请求头的连接不显示 OAuth 按钮。两个分组各自显示在一块底板上，没有服务器时底板内显示“当前暂无”提示。

点击齿轮打开预填的配置页，修改后保存即重新连接；已存入凭据库的密钥只以 `${名称}` 引用显示：

![编辑服务器：JSON 编辑框与实时解析结果](pictures/edit-json.png)

## 支持的 JSON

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

- 顶层可以是 Claude Desktop / Cursor / Windsurf / Claude Code `.mcp.json` 的 `mcpServers`、VS Code `mcp.json` 的 `servers`、VS Code 设置中的 `mcp.servers`，或直接的“名称 → 配置”映射；支持 JSONC 注释与尾逗号。
- 本地命令：`command`、`args`、`env`、`cwd`；远程服务：`type: "http"`、`"streamable-http"` 或 `"streamableHttp"`，`url`（也接受 `httpUrl`、`serverUrl`）与 `headers`。
- 可选字段：`disabled` / `enabled`、`toolCallTimeoutMs`（1000–3600000），以及 HTTP 服务器的 `oauth.clientId`、`oauth.clientSecret`、`oauth.scope`（或 `scopes`）、`oauth.callbackPort`。
- 服务器名称只能包含字母、数字、`-`、`_`，最多 32 个字符，且不能与其他插件的 MCP 服务器重名。
- 不支持：SSE 传输（可改用 Streamable HTTP 地址，或通过 `mcp-remote` 以本地命令连接）、`envFile`、VS Code 的 `inputs` 与 `${input:…}`、`${workspaceFolder}` 等编辑器变量。不支持的字段会被逐条报错或标为忽略，不会被悄悄丢弃。

## 凭据

- `${NAME}`、`${env:NAME}` 与 `${NAME:-默认值}` 从 DSH 凭据服务解析（存储值优先，其次是启动 DSH 的环境变量）；`${userHome}` 与 `${pathSeparator}` 也可使用。缺少的凭据可在配置页直接填写。
- 粘贴的明文密钥会在保存时自动移入 DSH 凭据库，配置中只保留 `${MCP_<服务器>_<字段>}` 引用：名称含 KEY / TOKEN / SECRET / PASSWORD / AUTH 等的 `env` 与 `headers` 值、`--api-key xxx` 或 `--token=xxx` 形式的参数、`mcp-remote` 的 `--header "Authorization: Bearer xxx"`，以及 URL 中的 `?api_key=` 等查询参数。删除服务器时一并移除这些自动生成的凭据。
- DSH 启动 stdio 子进程时会去掉继承环境中名称含 KEY / TOKEN / SECRET / PASSWORD 的变量，因此服务器需要的密钥必须写在 `env` 中（可使用 `${NAME}` 引用）。
- 编辑页面不会回显任何已保存的密钥。

## OAuth 授权

对未配置身份凭据请求头的 HTTP 服务器，在返回 401、自定义 JSON 显式配置 `oauth`，或已有授权、待完成及失败的 OAuth 流程时，页面显示 OAuth 控件。`Authorization`、`X-DD-MCP-TOKEN`、API Key、Cookie 等凭据请求头由原配置管理，不叠加 OAuth；需要更新令牌时请前往所属插件或服务器配置。正常连接且没有 OAuth 配置或授权状态的服务器不显示授权按钮。

点击 **OAuth 授权** 后，插件按 MCP 授权规范发现授权服务器（RFC 9728 / RFC 8414），在需要时动态注册客户端（RFC 7591），使用 PKCE 与 `resource` 参数在系统浏览器中完成授权，回调地址为本机 `http://127.0.0.1:<端口>/callback`。令牌作为 DSH 凭据记录保存，到期前自动刷新，授权完成后服务器自动重新连接。401 本身不能证明服务器支持 OAuth，是否支持以授权发现结果为准。

以腾讯云 Lighthouse 的 MCP 服务为例，完整流程如下：

1. 服务器要求身份验证时，该行显示连接失败（401），并给出 **OAuth 授权** 按钮。

   ![连接失败（401）的服务器行与 OAuth 授权按钮](pictures/oauth-required.png)

2. 点击后在系统浏览器打开授权页；页面行内同时提供“打开授权页面”和“复制链接”，浏览器没有自动打开时可手动访问。

   ![左：浏览器中的授权页；右：连接器页面等待授权完成](pictures/oauth-browser.png)

3. 授权完成后服务器自动重连，显示已授权与激活的工具数；可随时重新授权或撤销授权。

   ![授权完成：已授权，60 个工具](pictures/oauth-authorized.png)

- 授权服务器不支持动态注册时，请在 JSON 中填写预先注册的 `oauth.clientId`（以及需要的 `oauth.clientSecret`、`oauth.callbackPort`）。
- 插件注册的服务器授权后，本插件只为该 MCP 连接补充 `Authorization` 请求头，不修改原插件配置；撤销授权即恢复原状。
- 要求授权服务器使用 HTTPS（本机地址除外）。

## 安全

- 添加 stdio 服务器等同于允许以你的用户权限在本机运行该命令，请只添加可信来源的服务器。
- 管理操作只开放给 DSH 已登录的本机页面（宿主的 Host/Origin 校验与浏览器认证），不向模型提供增删服务器的工具。
- 服务器定义写入当前 profile 的 `cordis.patch.yml`（经 DSH 设置服务），密钥写入 DSH 凭据库。

## 已知限制

- 状态读取依赖官方客户端的公开行为：断线重连状态来自其日志，工具数来自连接所属作用域的工具注册表；统计不会把预设专属工具注册到全局。
- 仅支持 MCP 工具；资源由 DSH 内置的 MCP 资源工具提供，提示词模板不受支持（与官方客户端一致）。
- 正在执行的模型请求不会中途获得新工具；连接或断开后，工具变化从下一次请求起生效。

## 开发

插件本体不需要构建。回归测试使用锁定版本的真实 Cordis、DSH 设置服务与官方 MCP 客户端，配合本地 stdio / HTTP 测试服务和本地 OAuth 授权服务器；依赖只安装在 `dev/`，不进入插件包。

```sh
npm ci --prefix dev --ignore-scripts
node tools/generate-icon.mjs --check
node tools/validate.mjs --check-source
node --test 'test/*.test.mjs'
```

`--check-source` 会联网下载固定提交的 Boxicons 原始文件逐字节比对；离线时省略该参数。本地调试不要直接添加仓库目录，而是先复制 `npm pack` 包含的文件到独立目录，并在其中执行 `npm install --omit=dev --ignore-scripts` 安装运行依赖，再在插件管理中添加该目录的绝对路径。仓库已停止维护，不再合并功能或修复。

## 来源与许可

自有代码采用 [MIT](LICENSE)。图标使用 [Boxicons](https://github.com/box-icons/boxicons-core) 的原始 `bx-mcp` 图形，原始 SVG 字节、固定提交与 SHA256 见 [upstream.json](upstream.json)，随包保留上游 [MIT 许可证](upstream/LICENSE)；`icon.png` 由 [`tools/generate-icon.mjs`](tools/generate-icon.mjs) 确定性派生。MCP 名称与标识归其权利人所有；截图为本插件运行界面，其中出现的 DeepSeek Harness、腾讯云等第三方页面与标识归各自权利人所有。本项目为社区插件，与 DeepSeek 无隶属或背书关系。
