# MySki · 滑雪报告与转弯数据

通过 MySki 远程 MCP 服务，授权 AI 客户端读取自己的滑雪报告和转弯数据。每位用户单独登录 MySki。实际可用功能以授权后返回的工具为准。

## ChatGPT 桌面端与 Codex

1. 在支持自定义市场的客户端中，进入「设置 → 插件 → 添加 → 添加插件市场」。
2. 在「来源」粘贴 `RevorWong/myski-marketplace`。Git 引用和稀疏路径均留空。
3. 点击「添加市场」，在新市场中选择 **MySki** 并安装。按提示重启客户端，在 `myski.ski` 登录并确认授权。
4. 尝试提问「请查看我最近一次滑雪报告，可用的转弯数据有哪些？」

如果已经直接添加过同一个 MCP 服务，可以继续使用原连接，无需重复安装。

### Codex CLI

```sh
codex plugin marketplace add RevorWong/myski-marketplace
codex plugin add myski@myski-marketplace
```

## 支持远程 MCP 的其他客户端

在客户端添加自定义服务器，选择 Streamable HTTP，使用以下地址。

```text
https://myski.ski/skiservice/mcp
```

在支持 OAuth 动态客户端注册的客户端中，按提示登录。只读权限为 `reports:read` 和 `turns:read`。请勿将账号、令牌、授权回调链接或滑雪记录提交到本仓库或发到公开 Issue。

[OpenAI 插件市场格式](https://developers.openai.com/plugins/build/plugins) · [Gemini 自定义连接](https://support.google.com/gemini/answer/17209137?hl=en)
