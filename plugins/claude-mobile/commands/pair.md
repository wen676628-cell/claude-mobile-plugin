---
description: Pair the Codex Mobile app with Claude Code on this computer (starts Claude Code Bridge and shows the pairing QR code / link)
---

Call the `pair_device` tool from the `claude-mobile` MCP server with `network: "auto"`.

Then show the user:

1. The pairing dashboard URL (loopback only) and the `codexremote://pair...` pairing link returned by the tool.
2. The list of available routes (same Wi-Fi, OpenTunnel, Cloudflare, Serveo, Tailscale, Relay).
3. How to connect from the phone: open **Codex Mobile** → tap **扫码** and scan the default **全部路线** QR code on the dashboard; or copy the pairing link and tap **粘贴链接**.

Do not pass `workspace` unless the user explicitly asks to restrict the phone to one project. Leave the bridge running; do not call `stop_pairing` unless the user asks to disconnect.
