# Claude Mobile plugin

Claude Code 插件，用于把 **Claude Code** 接入 Codex Mobile 手机端：在后台启动 **Claude Code Bridge**（`--backend claude`），打开只监听 `127.0.0.1` 的配对页面，并把二维码、`codexremote://pair` 链接和可用网络方案交给 Claude。

协议与 Codex Bridge 相同，手机端不需要额外配置；会话就是本机 `~/.claude/projects` 里的真实 Claude Code 会话，电脑端 Claude Code 里开的会话手机上也能看到并继续聊。

## 安装

在 Claude Code 里：

```text
/plugin marketplace add wen676628-cell/claude-mobile-plugin
/plugin install claude-mobile@claude-mobile
```

或命令行：

```bash
claude plugin marketplace add wen676628-cell/claude-mobile-plugin
claude plugin install claude-mobile@claude-mobile
```

## 使用

在 Claude Code 输入：

```text
/claude-mobile-pair
```

或者直接说：

```text
启动 Claude Mobile 配对
```

插件调用 `pair_device` 工具：

1. 启动 Claude Code Bridge（默认绑定 `0.0.0.0:8787`，同一 Wi-Fi 可访问）；
2. 打开 `http://127.0.0.1:8788` 配对页面；
3. 返回二维码、配对链接和当前可用的网络方案；
4. 手机端打开 Codex Mobile，扫码或粘贴 `codexremote://pair...` 链接。

没有安装插件时，也可以用公开 CLI：

```bash
npx -y github:wen676628-cell/claude-mobile-plugin pair --backend claude --remote --tunnel
```

## 工具

| 工具 | 作用 |
| --- | --- |
| `pair_device` | 启动 Claude Code Bridge、打开本机配对页面并返回链接 |
| `pairing_status` | 查看当前配对状态和链接 |
| `stop_pairing` | 停止 Bridge，断开手机连接 |

## 运行环境

- Node.js 22+
- 已登录的 Claude Code（CLI 或桌面端）
- 手机端 Codex Mobile 1.6.4+（1.6.5 起界面会显示 Claude Code 品牌与模型）

## 工作原理

- Bridge 通过官方 `@anthropic-ai/claude-agent-sdk` 驱动 Claude Code：每个回合以 `resume` 方式续接会话，`canUseTool` 把 Bash / 文件修改 / 其他工具调用变成手机上的审批卡片；「总是允许」映射为 `acceptForSession`。
- 会话列表与历史来自 `~/.claude/projects/<项目>/<session-id>.jsonl`，不需要额外数据库。
- 启动时自动剔除 `CLAUDECODE` 环境变量，因此从 Claude Code 会话内启动 Bridge 不会被判定为嵌套会话。
- 通过 `npx` 首次运行会安装官方 Agent SDK（含 Claude Code 运行时，约 300 MB，仅一次）；之后走缓存。已在本机安装过 Claude Code 的用户无需额外登录，Bridge 复用同一份登录凭据。

## 许可

MIT
