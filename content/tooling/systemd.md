---
title: systemd services
description: Start order and privileged ports for Tailscale-only services.
weight: 30
draft: true
---

## Start after Tailscale

For services that bind to the Tailscale IP:

```ini
[Unit]
After=tailscaled.service
Wants=tailscaled.service

[Service]
Restart=on-failure
RestartSec=2
```

Don't use `net.ipv4.ip_nonlocal_bind=1`.

## Ports below 1024

Prefer a high port on `127.0.0.1` behind `tailscale serve`. Otherwise:

```ini
[Service]
AmbientCapabilities=CAP_NET_BIND_SERVICE
```
