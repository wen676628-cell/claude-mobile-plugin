---
name: claude-mobile-pair
description: "Start, inspect, or stop the Claude Code Bridge pairing session so an Android or iOS phone running Codex Mobile can control Claude Code on this computer. Use when the user asks to pair their phone with Claude Code, connect Codex Mobile to Claude Code, start remote control, show the pairing QR code/link, or stop the phone connection."
---

# Claude Mobile pairing

Use the `claude-mobile` MCP server for pairing. It starts Claude Code Bridge (`--backend claude`) in the background, serves the pairing dashboard on `http://127.0.0.1:8788`, and returns the `codexremote://pair` link plus every available route. The phone talks to the same protocol as Codex Mobile; sessions are the real Claude Code sessions in `~/.claude/projects`.

## Pair a phone

1. Call `pair_device` with `network: "auto"` by default: it keeps every LAN address and also tries a public tunnel (OpenTunnel fixed hostname first, then Cloudflare Quick Tunnel, then Serveo SSH fallback), Relay if configured, and Tailscale if present. Use `network: "lan"` only when the user explicitly wants same-Wi-Fi only.
   Do not pass `workspace` unless the user explicitly asks to restrict the phone to one project; omitting it exposes every Claude Code session across all workspaces.
2. Show the returned dashboard URL and pairing link in the reply.
3. Tell the user to open **Codex Mobile** on the phone, tap **扫码**, and scan the default **全部路线** QR code on the computer dashboard — one scan carries public, Tailscale and LAN addresses, so no additional setup is needed. If the camera is unavailable, copy the all-route pairing link and tap **粘贴链接** (Paste Link).
4. Leave the bridge running. Do not stop it unless the user asks.

## Inspect or stop

- Call `pairing_status` to check whether the bridge is still running and to show the current link.
- Call `stop_pairing` when the user asks to disconnect the phone or stop the bridge.

## Notes

- The bridge drives Claude Code through the official Agent SDK; it uses the same Claude Code login as this machine.
- The bridge keeps running after the tool returns; it is tied to this Claude Code session.
- The pairing link contains a Bridge token. Do not paste it into unrelated chats or public issues.
- Same-Wi-Fi pairing requires the phone and computer to be on the same network.
- Different-network options include OpenTunnel (stable https://<route>.<id>.opentunnel.xyz), Cloudflare Quick Tunnel, Serveo SSH fallback, Relay, Tailscale, named Cloudflare/ngrok/frp HTTPS and manual link paste. The pairing dashboard renders every route it can find and shows commands for the ones that need configuring.
