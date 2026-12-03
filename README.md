# mcp-remote-sg

OiiOii 新加坡（SG）远程 MCP 的 Codex 插件目录。安装后，用自己的 OiiOii 账号完成授权。

## 安装

```sh
codex plugin marketplace add https://github.com/Hogi2025/oiioii-marketplace.git --ref main
codex plugin add oiioii-remote@oiioii-sg-remote
```

安装完成后新建 Codex 任务，按提示登录并授权 OiiOii。首次连接可以用只读模型列表检查。

## 更新

```sh
codex plugin marketplace upgrade oiioii-sg-remote
codex plugin add oiioii-remote@oiioii-sg-remote
```

如果从 TOS 安装过这款插件并遇到同名来源冲突，先执行 `codex plugin marketplace remove oiioii-sg-remote`，再运行上面的安装命令。

## OAuth troubleshooting

If the browser shows “Invalid authorization request”, start a new Codex task with the marketplace plugin installed and start OiiOii sign-in from Codex's MCP settings. With the native plugin, Codex discovers the OAuth resource and sends it once.

For a client that uses an stdio bridge, name the connection `mcp-remote-sg` and run the official `mcp-remote` npm package. If the client omits the resource, pass this argument to the bridge.

```text
--resource https://api.oiioii.ai/mcp/oiioii/connector
```

The authorization and token requests must each include this exact resource once. A missing or repeated resource fails validation. The ChatGPT web integration uses its own registered OAuth client and callback.

网页版 ChatGPT 和 Codex 使用各自的 OAuth 注册方式。Codex 原生插件会自动发现 `resource`。通过 `mcp-remote` 接入时，请加上上面的 `--resource` 参数。
