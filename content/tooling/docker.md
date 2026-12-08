---
title: Docker and containers
description: Publish container ports without exposing them beyond Tailscale.
weight: 20
draft: true
---

`-p 8080:80` and `ports: ["8080:80"]` bind all interfaces and bypass host firewalls. Never publish a port without a host IP.

## Options

**Localhost + `tailscale serve` (preferred)**

```yaml
services:
  app:
    image: my-app
    ports:
      - "127.0.0.1:8080:80"
```

```sh
tailscale serve --bg 8080
```

**Tailscale sidecar**

Run `tailscale/tailscale` as a sidecar, set `network_mode: service:tailscale` on the app, and publish no ports. This adds a new node to the tailnet and needs an auth key, so ask the tailnet owner first.

**Tailscale IP**

```yaml
    ports:
      - "100.x.y.z:8080:80"
```

The container must start after Tailscale is up.

## Don't

- Don't change Docker's firewall behavior (`"iptables": false`, `DOCKER-USER` rules).
