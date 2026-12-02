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

如果从 TOS 安装过这款插件并遇到同名来源冲突，先执行 `codex plugin marketplace remove oiioii-sg-remote`，再运行上面的安装命令。
