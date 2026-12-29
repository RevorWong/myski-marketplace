# MySki · 把滑雪报告接入 AI 助手

登录 MySki 后，你可以让 AI 查看自己的滑雪报告、对比两次滑行，或根据转弯数据复盘。每位用户单独授权，能分析哪些指标取决于报告实际返回的字段。

**选一种方式即可。** ChatGPT 桌面端和 Codex 可以安装本仓库的插件。其他支持远程 MCP 的客户端通常只需下面的服务地址。

| 我在用 | 安装方式 |
| --- | --- |
| [ChatGPT 桌面端 / Codex](#codex) | 从 GitHub 添加市场，或直接连接 MCP |
| [ChatGPT 网页版](#chatgpt-web) · [Claude](#claude) · [Gemini](#gemini) | 在插件或连接器设置中添加服务地址 |
| [豆包](#doubao) | 用「创建插件与工作台」生成个人插件 |
| [Grok](#grok) · [Perplexity](#perplexity) · [Mistral Vibe Work](#mistral) | 添加自定义连接器 |
| [Cursor](#cursor) · [Claude Code](#claude-code) · [VS Code / GitHub Copilot](#vscode) | 配置文件、命令行或编辑器设置 |
| [Microsoft Copilot Studio](#copilot-studio) | 为智能体添加 MCP 工具 |

## 连接参数

**MCP 服务地址**（填入 Server URL，保留末尾的 `/mcp`）

```text
https://myski.ski/skiservice/mcp
```

| 配置项 | 填写内容 |
| --- | --- |
| 名称 | `MySki` |
| 描述（如需要） | 读取本人授权的滑雪报告和转弯数据 |
| 传输方式 | Streamable HTTP（部分客户端显示为 HTTP） |
| 身份验证 | OAuth，支持动态客户端注册（DCR）。优先选择自动发现、自动注册 |
| 只读权限 | `reports:read`（滑雪报告）、`turns:read`（转弯数据） |

连接时在 `myski.ski` 登录，检查权限后再授权。通常无需填写 Bearer 令牌、自定义请求头或客户端密钥。授权后，所选 AI 服务可以处理你允许读取的数据。不要在聊天或公开 Issue 里粘贴密码、令牌、授权回调链接或私人滑行记录。

**验证范围**：已在隔离环境验证 Codex 从 GitHub 添加市场并安装插件，也已单独验证 Codex 直接连接 MySki 的 OAuth 登录。尚未逐个平台实测报告读取。下列入口依据各平台官方文档整理，是否可用取决于地区、版本、套餐及组织权限。

<a id="codex"></a>
## ChatGPT 桌面端与 Codex

### 从 GitHub 添加插件市场

1. 打开「设置 → 插件 → 添加 → 添加插件市场」。
2. 将下方仓库名粘贴到「来源」。使用默认分支时，Git 引用和稀疏路径都留空。
3. 点击「添加市场」，在新市场中选择 **MySki → 安装**。按提示重启客户端，并完成 MySki 授权。

```text
RevorWong/myski-marketplace
```

使用 Codex CLI 也可以执行：

```sh
codex plugin marketplace add RevorWong/myski-marketplace
codex plugin add myski@myski-marketplace
```

### 直接连接 MCP（与市场安装二选一）

在「设置 → 插件 → MCP」或「MCP 服务器」中添加 Streamable HTTP 服务器，填入上方服务地址，保存后按提示重启并认证。也可以在终端执行：

```sh
codex mcp add myski --url https://myski.ski/skiservice/mcp
```

若未自动出现登录页，运行 `codex mcp login myski`。在新会话中输入 `/mcp` 查看连接状态。

[OpenAI 插件市场文档](https://developers.openai.com/plugins/build/plugins) · [MCP 配置文档](https://learn.chatgpt.com/docs/extend/mcp)

<a id="chatgpt-web"></a>
## ChatGPT 网页版

1. 打开 [ChatGPT 插件页](https://chatgpt.com/plugins)，如有权限，选择 **+ → Add custom MCP server**。
2. 填写名称、描述和 MCP 服务地址，选择 OAuth。检查授权说明，选择 **Create as a plugin**。
3. 登录后检查发现的工具。在受管工作区，可能需要管理员开通创建和使用权限。

[OpenAI 网页版连接说明](https://developers.openai.com/plugins/deploy/connect-chatgpt)

<a id="claude"></a>
## Claude

1. 在 **Customize → Connectors** 中选择 **Add → Custom → Web**。部分界面显示 **Add custom connector**。
2. 填写名称和 MCP 服务地址，点击 **Continue**。若提示选择认证方式，可选 **Sign in now** 和 **Register automatically**。
3. 登录 MySki，在对话中启用连接器。团队账号可能需要组织所有者先添加。

[Claude 自定义连接器说明](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)

<a id="gemini"></a>
## Gemini

Google 当前将自定义应用限定为美国境内、年满 18 岁、已开启 History 的个人 Google 账号，仅支持英文。工作或学校账号暂不可用。

1. 在 [Gemini 网页版](https://gemini.google.com/) 打开 **Settings → Connected Apps → Custom apps**。
2. 粘贴 MCP 服务地址，选择 **Next**，按提示完成授权。MySki 支持 DCR，可先保留高级设置默认值。
3. 在输入框键入 `@` 选择 MySki。首次连接需在网页完成，之后可在支持的移动端使用。

[Google 自定义应用说明及最新地区限制](https://support.google.com/gemini/answer/17209137?hl=en)

<a id="doubao"></a>
## 豆包

在豆包工作中打开插件市场，安装并选择「创建插件与工作台」。将以下需求发给它：

> 请创建一个只安装到我个人账号的标准协议插件，名称为 MySki。连接已有的远程 MCP 服务 https://myski.ski/skiservice/mcp ，使用 Streamable HTTP 和 OAuth 动态客户端注册。仅申请 reports:read 和 turns:read，以读取我的滑雪报告和转弯数据。请同步安装到我的账号，无需提交商店审核。

按提示完成豆包开发者账号授权和个人安装。随后在对话的「插件」中选择 MySki，或输入 `@MySki`，按提示登录 MySki。个人安装仅对自己生效。

[豆包快速开始](https://open.doubao.com/document/plugin-docs-center/getting-started/quick-start-doubao-work) · [个人使用说明](https://open.doubao.com/document/review-and-publish/personal-use)

<a id="grok"></a>
## Grok

打开 [Grok Connectors](https://grok.com/connectors)，选择 **New Connector → Custom**，输入 MCP 服务地址并授权。若使用受管账号，先确认管理员允许添加连接器。

[Grok 连接器说明](https://docs.grok.com/grok/connectors)

<a id="perplexity"></a>
## Perplexity

1. 在网页版侧栏选择 **Plugins → Add custom → Add MCP connector → Remote**。
2. 输入名称和 MCP 服务地址。在 **Advanced** 中选择 **OAuth**、**Streamable HTTP** 和 **Public**。Public 指服务可从公网访问，读取报告仍需授权。
3. 阅读提示后选择 **Add as plugin** 或 **Add**，在连接器页面完成登录。

[Perplexity 远程连接器说明](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors)

<a id="mistral"></a>
## Mistral Vibe Work

打开 **Connectors → + Add Connector → Custom MCP Connector**，填入名称和 MCP 服务地址，点击 **Connect**。等待自动识别认证方式，登录并检查工具权限。

[Mistral MCP 连接器说明](https://docs.mistral.ai/vibe/work/web/connectors/mcp-connectors)

<a id="cursor"></a>
## Cursor

编辑用户级文件 `~/.cursor/mcp.json`，或仅在当前项目使用 `.cursor/mcp.json`。文件已有其他连接时，只将 `myski` 条目合并到原有的 `mcpServers` 中。

```json
{
  "mcpServers": {
    "myski": {
      "url": "https://myski.ski/skiservice/mcp"
    }
  }
}
```

保存后在 Cursor 的 MCP 设置中找到 `myski`，按提示连接和授权。

[Cursor MCP 配置指南](https://cursor.com/guides/coding-agent-mcp)

<a id="claude-code"></a>
## Claude Code

在终端执行以下命令，添加到当前用户的所有项目。如果只想在当前项目使用，省略 `--scope user`。

```sh
claude mcp add --transport http --scope user myski https://myski.ski/skiservice/mcp
```

打开 Claude Code，输入 `/mcp`，选择 `myski` 并完成登录。

[Claude Code MCP 文档](https://code.claude.com/docs/en/mcp)

<a id="vscode"></a>
## VS Code / GitHub Copilot

1. 在命令面板运行 **Chat: Open Customizations**，选择 **MCP Servers → User → Add Server**。
2. 选择 **HTTP**，输入 MCP 服务地址和名称 `myski`。确认信任该服务后启动并授权。
3. 在 Copilot Chat 的工具列表中确认 MySki 已启用。

[VS Code MCP 安装指南](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

<a id="copilot-studio"></a>
## Microsoft Copilot Studio

适用于有智能体编辑权限的创建者。在目标智能体的 **Tools → Add a tool → New tool → Model Context Protocol** 中填写名称、描述和 MCP 服务地址。选择 **OAuth 2.0 → Dynamic discovery**，创建连接，登录并添加工具。在测试对话中验证。

[Microsoft Copilot Studio 接入向导](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent)

## 验证连接与排查问题

连接后新建对话，选择 MySki，先试一句：

> 请调用 MySki，列出最近一次滑雪报告的日期和可用指标。若没有权限或没有记录，请直接告诉我，不要推测。

确认能读到报告后，可以继续问「对比最近两次滑雪报告中都有的指标」或「根据可用的转弯数据，总结左右转弯的差异，并标出数据不足的部分」。

| 遇到的问题 | 先检查什么 |
| --- | --- |
| 添加时提示地址无效 | “添加市场”填仓库名，Server URL 填服务地址。直接用浏览器打开服务地址看到 401，并不能判断连接失败。 |
| 找不到自定义连接器入口 | 核对上方对应平台的账号、地区及组织限制，或更新客户端。 |
| 一直要求登录 | 确认 OAuth 已完成，回到客户端重新连接。若要求客户端密钥，检查是否支持自动注册（DCR）。 |
| 能登录，找不到工具 | 在新对话中启用 MySki，检查授权范围和工具开关，确认没有重复配置。 |
| 工具可用但没有报告 | 先检查登录的 MySki 账号中是否已有同步完成的滑雪记录。 |
