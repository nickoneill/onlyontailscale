---
title: Dev servers and language runtimes
description: Default bind addresses for common tools, and the safe way to run each.
weight: 10
draft: true
---

## Defaults

| Tool | Usage | Listens on |
|---|---|---|
| `python3 -m http.server 8000` | default | **all interfaces** |
| Go `http.ListenAndServe(":8080", h)` | empty host | **all interfaces** |
| Node `server.listen(3000)` / Express `app.listen(3000)` | no host | **all interfaces** |
| Vite `--host`, Next.js `-H 0.0.0.0`, Flask `--host=0.0.0.0` | flag | **all interfaces** |
| Vite, Flask, Hugo, Rails dev servers | default | `127.0.0.1` |

For any tool not listed, check with `ss -ltnp` after starting.

## Safe forms

Use `127.0.0.1` with `tailscale serve`, or the address from `tailscale ip -4` (shown as `100.x.y.z`). Write `127.0.0.1`, not `localhost`.

```sh
# Python
python3 -m http.server 8000 --bind 127.0.0.1

# Vite
vite                          # don't add --host
vite --host 100.x.y.z

# Next.js
next dev -H 127.0.0.1

# Flask
flask run
flask run --host=100.x.y.z

# Hugo
hugo server
hugo server --bind 100.x.y.z --baseURL http://100.x.y.z:1313/
```

```go
http.ListenAndServe("127.0.0.1:8080", handler)
```

```js
server.listen(3000, "127.0.0.1");
```

When binding a live-reload dev server to the Tailscale IP, set its base URL to the same address.
