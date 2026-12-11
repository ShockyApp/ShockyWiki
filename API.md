---
title: API
nav_order: 8
---

# API

Make a key under the **API** tab. The tab also shows ready-to-copy examples with your real shocker IDs, and links to the interactive reference at `/api/docs`, where you can paste a key and try every call.

Each key has a name and its own permissions:

| Permission | Allows |
|---|---|
| `read` | seeing devices, shockers and logs, and live events |
| `control` | sending commands, within the key's limits, and adding, setting up and removing devices and shockers |

Control limits work like a share link's: which shockers, which types, max intensity and max duration. `stop` is always allowed. Keys can't create, change or use share links, create other keys, change the account or use the admin pages, so a leaked key can't do more than it was given. Delete a key and it stops working right away. The key list shows when each one was last used.

The quickest call puts everything in the URL:

```sh
curl -X POST -H "Authorization: Bearer $KEY" "https://shocks.example.com/api/shockers/3/vibrate?intensity=40&duration_ms=1500"
curl -X POST -H "Authorization: Bearer $KEY" https://shocks.example.com/api/shockers/3/stop
```

Or send JSON to `/api/control`:

```sh
curl -X POST https://shocks.example.com/api/control   -H "Authorization: Bearer $KEY" -H "Content-Type: application/json"   -d '{"shocker_id": 3, "type": "vibrate", "intensity": 40, "duration_ms": 1500}'
```

- `type` is one of `shock`, `vibrate`, `beep` or `stop`.
- `intensity` is 0–100 (default 0). The shockers top out at 99, so 100 does the same as 99.
- `duration_ms` is 300–30000 (default 1000).
- Sending a new command to a shocker replaces the one it is currently running.
- Each account can send 100 commands per 10 seconds. Each share link can send 10 per 10 seconds and 100 per 10 minutes, all its visitors together. `stop` doesn't count and is never limited.

Errors: 401 bad key · 403 not allowed by the key's permissions or limits · 404 no such shocker · 422 a value out of range · 429 too many commands · 503 the ESP32 is offline. The body is `{"detail": "..."}` with the reason.

## Live API (WebSocket)

`wss://shocks.example.com/ws/api` keeps one connection open for sending commands and getting events as they happen.

Log in with an `Authorization: Bearer <key>` header, or send `{"auth": "<key>"}` as the first message if your client can't set headers. The server answers with `{"event": "hello", "username": ..., "scopes": [...], "listening": true}`. With the `control` permission it also has `shockers` (the ones this key may use, each with `id`, `name`, `device_id` and `online`) and `limits` (`types`, `max_intensity` and `max_duration_ms`).

Send the same JSON as `/api/control`, with an optional `id`. The reply echoes the `id` back:

```
→ {"id": 1, "shocker_id": 3, "type": "vibrate", "intensity": 40, "duration_ms": 1500}
← {"id": 1, "ok": true}
← {"id": 2, "error": "Shock not allowed", "status": 403}
```

With the `read` permission you also get events. A `command` event arrives for every command sent to your shockers, whether it came from the website, an API key or a share link, and includes the share link's nickname. A `device` event arrives when an ESP32 connects or drops:

```
← {"event": "command", "shocker_id": 3, "shocker": "Collar", "type": "shock", "intensity": 25, "duration_ms": 1000,
   "via": "share", "label": "Alex", "who": "Robin", "at": 1796551771.2}
← {"event": "device", "id": 1, "name": "Bedroom ESP32", "online": false}
```

Commands get the same permission, limit and logging checks as over HTTP. Deleting the key, disabling the account or logging out closes the connection. An account can have up to 20 connections receiving events. Quick test: `uvx websocat -H "Authorization: Bearer $KEY" wss://shocks.example.com/ws/api`.

## Local control

An app on the same network as an ESP32 can send it commands directly, over UDP port 47832. [ShockyHub OSC](https://github.com/ssamjh/ShockyHub-OSC) does this by itself.

Send `{"local": true}` on the live API with a key that has the `control` permission. The answer lists each device with its `latency_ms` (server to ESP32 and back), its local `ip`, and a ticket for each shocker the key may use:

```
← {"event": "local", "devices": [{"id": 1, "latency_ms": 45, "ip": "192.168.1.9",
   "tickets": [{"shocker_id": 3, "ticket": [14 bytes], "key": [32 bytes]}]}]}
```

- Every packet is signed with the ticket's `key`. The ticket holds the API key's limits, and the ESP32 enforces them.
- A command works once, within 2 seconds of being sent. That goes by the ESP32's own clock, which is in every reply, so the app's clock doesn't matter.
- Tickets stop working when the ESP32 loses the server, or when you delete an API key or a shocker. Ask again for new ones.
- The ESP32 reports local commands to the server, so they're in the log and the live events. It doesn't report a local `stop`, so send those to the server too.
- The limit of 100 commands per 10 seconds doesn't apply to local commands.

The packet format is in the firmware's [`src/main.cpp`](https://github.com/ShockyApp/ShockyFirmware/blob/main/src/main.cpp).

All endpoints:

| Method | Path | Permission | Purpose |
|---|---|---|---|
| GET | `/api/state` | read | Your devices (with `online`, `latency_ms` and `hotspot_pass`), shockers (with IDs) and share links. A link's `token` is always null for API keys |
| GET | `/api/logs?limit=200` | read | Commands sent to your shockers, newest first: source (`web`, `api`, `share`), key or link name, and who (`@username` for an account, or a share-link nickname). Add `&via=share&label=<name>` for one source |
| POST | `/api/control` | control | Send a command (JSON body) |
| POST | `/api/shockers/{id}/{type}` | control | Send a command (`?intensity=&duration_ms=`) |
| POST / DELETE | `/api/devices`, `/api/devices/{id}` | control | Add or remove a device |
| POST | `/api/devices/{id}/token` | control | Make a new device token (the old one stops working) |
| POST | `/api/devices/{id}/pair-code` | control | Make a pairing code for the setup hotspot (single use, 30 minutes) |
| POST | `/api/pair` | none | Used by the device: trades `{"code"}` for its token and hotspot password |
| POST | `/api/devices/{id}/pin` | control | Move the live device's TX pin (`{"pin": 5}`, one of the pins it reports; add `"unsafe": true` for its `unsafe` pins) |
| GET | `/api/devices/{id}/logs` | read | The device's recent log lines (last 200, kept in memory) |
| POST / DELETE | `/api/shockers`, `/api/shockers/{id}` | control | Add or remove a shocker |

Share links (no auth, limits enforced by the server):

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/s/{token}` | Get the link's shockers and limits |
| POST | `/api/s/{token}/control` | Send a command. Takes the same body as `/api/control` |
