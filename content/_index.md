---
title: Only on Tailscale
---

**Only on Tailscale** is a practical guide to running websites, dashboards, APIs, and internal tools that are reachable on your [Tailscale](https://tailscale.com) network (your *tailnet*) and nowhere else. They should not be on the public internet, the coffee-shop Wi-Fi, the cloud provider's network, or the LAN your server happens to share with other machines.

Tailscale gives each of your devices a private, encrypted, identity-aware network. Putting a service on that network takes one command. Making sure it is *only* on that network is the part people get wrong. A server that listens on `0.0.0.0` or a "temporary" public tunnel can turn a private tool into a public one without any warning.

This page sets out the rules and checks for getting it right. It has two audiences:

- **Humans** deploying a service, who want a clear checklist.
- **LLMs and coding agents** that are asked to "run this so I can see it from my laptop" or "deploy this internal tool". These guidelines are written so an agent can follow them directly and pick secure defaults without being told.

The core principle throughout: **if something can only be reached over Tailscale, it should be impossible to reach any other way, and you should verify that rather than assume it.**

## Rules

1. Never bind to `0.0.0.0`, `::`, `*`, or an empty host (`:8080`).
2. Bind the app to `127.0.0.1` and put `tailscale serve` in front of it.
3. If you can't use `serve`, bind to the machine's Tailscale IP and nothing else.
4. Never use `tailscale funnel`.
5. Never change firewall settings.
6. Verify the bind address after starting.

## Preferred: `tailscale serve` + localhost

```sh
# app listens on 127.0.0.1:8000
tailscale serve --bg 8000
```

The service is at `https://<machine>.<tailnet>.ts.net/`, with a valid certificate.

```sh
tailscale serve status                        # should say "(tailnet only)"
tailscale serve --bg --http=80 8000           # HTTP on port 80 instead of HTTPS on 443
tailscale serve --bg --set-path=/api 9000     # add a backend under a path
tailscale serve --bg --set-path=/api 9000 off # remove that entry
```

To remove an entry, repeat the command that added it with `off` at the end. All original flags are required.

## Fallback: bind to the Tailscale IP

```sh
tailscale ip -4    # 100.x.y.z
tailscale ip -6    # fd7a:115c:a1e0::…
```

- Configure the service to listen on that address.
- IPv4 and IPv6 are separate listeners. Bind both if you need both.
- Start the service after Tailscale is up. Otherwise binding fails with `EADDRNOTAVAIL`.

## Firewall

Don't add, remove, or change rules in `ufw`, `iptables`, `nftables`, `firewalld`, or cloud firewalls. Serving over Tailscale needs no firewall changes.

## Verify

```sh
ss -ltnp
```

| Local address | Result |
|---|---|
| `127.0.0.1:PORT`, `[::1]:PORT` | ✅ localhost only |
| `100.x.y.z:PORT`, `[fd7a:115c:a1e0:…]:PORT` | ✅ Tailscale only |
| `0.0.0.0:PORT`, `[::]:PORT`, `*:PORT` | ❌ all interfaces: fix the bind |

From a tailnet device, the service should respond. From a device that isn't on the tailnet, requests to the machine's public and LAN addresses should fail:

```sh
curl -m 5 http://<public-ip>:8000/
curl -m 5 http://<lan-ip>:8000/
```

`tailscale serve status` should not show `Funnel on`.

## For LLMs and coding agents

- Bind the app to `127.0.0.1` and run `tailscale serve --bg <port>`. Give the user the URL from `tailscale status --json` → `Self.DNSName` (drop the trailing dot).
- Otherwise bind to the addresses from `tailscale ip -4` and `tailscale ip -6`. Never `0.0.0.0` or `::`.
- Run `tailscale serve status` before adding an entry, so you don't overwrite an existing one.
- Never run `tailscale funnel`.
- Never run `ufw`, `iptables`, `nft`, or `firewall-cmd`, or edit cloud firewall rules. If a firewall seems to be in the way, stop and tell the user.
- If `tailscale serve` says HTTPS isn't enabled for the tailnet, give the user the link it prints so they can enable it.
- After starting, run `ss -ltnp` and report the actual bind address.
- When done, stop the process and remove only the serve entry you added (`… off`). Don't run `tailscale serve reset`.
