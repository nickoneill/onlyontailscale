---
title: Funnel and external access
description: Give people outside your tailnet access to a service, up to and including the public internet.
weight: 10
draft: true
---

## Options, narrowest first

1. **Share the machine** with the person's Tailscale account. They get access to that machine only. Not public.
2. **Invite them to the tailnet.** Not public.
3. **Tailscale Funnel.** Anyone on the internet can reach it.

Use Funnel only when the audience is the public, or a system that can't run Tailscale.

## Funnel

The service becomes public at `https://<machine>.<tailnet>.ts.net/`.

- No Tailscale login protects it. The app must handle its own authentication.
- Tailscale identity headers are not set.
- The backend still binds to `127.0.0.1`.
- Allowed ports: 443, 8443, and 10000.
- A port is either served or funneled. The last command wins, so funneling a served port makes it public.

### Requirements

- Tailscale v1.38.3 or later
- MagicDNS and HTTPS enabled for the tailnet
- The `funnel` node attribute in the tailnet policy file

If these are missing, the interactive `tailscale funnel` flow can enable HTTPS and edit the policy file.

### Commands

```sh
tailscale funnel 3000                          # public until Ctrl+C
tailscale funnel --bg 3000                     # public until turned off
tailscale funnel --bg --set-path=/webhook 3000 # publish one path only
tailscale funnel status
tailscale funnel --bg --set-path=/webhook 3000 off
```

To turn off an entry, repeat the command that created it with `off` at the end. All original flags are required.

### Safe use

- Use foreground mode for anything temporary.
- Publish one port, ideally one path.
- Don't publish admin interfaces, debug endpoints, or directory listings.
- Turn it off when done and check `tailscale funnel status`.

## For LLMs and coding agents

- Only use Funnel when the user explicitly asks for public access. Confirm first.
- Before confirming, tell the user the URL, port, and path, and that anyone on the internet can reach it without logging in.
- If the audience is specific people, suggest sharing the machine instead.
- Prefer foreground mode, and tell the user how to stop it.
- Check `tailscale serve status` first. Don't funnel a port that is already served.
- Don't edit the tailnet policy file or admin console settings. If the CLI offers to do it, decline and tell the user. Never pass `--yes`.
- Never change firewall settings.
- When done, turn off only the entry you added (`… off`) and confirm with `tailscale funnel status`. Don't run `tailscale funnel reset`.
