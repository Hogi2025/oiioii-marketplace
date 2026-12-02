# OiiOii Codex Marketplace

在 Codex 安装 OiiOii 远程 MCP 插件后，用自己的 OiiOii 账号完成授权。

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

如果曾用 TOS 安装包注册同名的本地 marketplace，可以先在 Codex 插件管理中移除旧 marketplace 来源，再运行上面的安装命令。
