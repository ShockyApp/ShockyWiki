---
title: Host your own server
nav_order: 6
---

# Host your own server

{: .note }
Most people should use **[shocky.app](https://shocky.app/register)**. There's nothing to run, update or keep online. Host your own only if you want to run everything yourself.

This guide sets up the same server that runs shocky.app, on your own machine and domain.

## What you need

- A Linux machine that's always on, such as a small home server or a VPS
- A domain name, pointed at that machine
- Basic comfort with the command line

```
browser / API ──HTTPS──> nginx ──> Shocky (Docker, port 8000) <──wss── ESP32 ──433 MHz──> shockers
```

## 1. Install Docker

Install Docker Engine with the Compose plugin: follow [Docker's install guide](https://docs.docker.com/engine/install/) for your Linux distribution.

## 2. Download Shocky

```sh
git clone https://github.com/ShockyApp/ShockyHub
cd ShockyHub
cp .env.example .env
```

## 3. Fill in the settings

Open `.env` in a text editor and fill it in. The file explains each setting.

| Setting | What to put |
|---|---|
| `BASE_URL` | Your public address, like `https://shocks.example.com`. Used in emailed links |
| `ADMIN_EMAIL` | Your email. The account with this email is the admin |
| `CONTACT` | Your name and email, shown on the public terms and privacy page at `/terms` |
| `REGISTRATION_OPEN` | `true` lets anyone sign up. `false` means only people you invite |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | Your email provider's SMTP details, for sign-up and password reset emails. Port 465 uses TLS, other ports use STARTTLS |
| `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET` | Optional bot check on the sign-up and login forms, from Cloudflare's dashboard (Turnstile → Add widget). Leave both empty to turn it off |
| `PORT` | The port on the machine. Leave it on `8000` unless something else uses it |

`.env.example` comes with Cloudflare's always-pass test keys for Turnstile. Replace them with real keys, or empty both.

Also read the terms page template, [`server/static/terms.html`](https://github.com/ShockyApp/ShockyHub/blob/main/server/static/terms.html), and edit it to fit your server.

## 4. Start it

```sh
docker compose pull
docker compose up -d
```

The server now runs on port 8000. Its database is in the `data` folder.

## 5. Put HTTPS in front

The server needs HTTPS: browsers only allow USB setup on HTTPS pages.

1. Get a certificate for your domain, for example from Let's Encrypt with [Certbot](https://certbot.eff.org/).
2. Copy [nginx.example.conf](https://github.com/ShockyApp/ShockyHub/blob/main/nginx.example.conf) into `/etc/nginx/conf.d/`.
3. Change `server_name` and the certificate paths to your domain.
4. Reload nginx.

If you use a different proxy, it must:

- Pass the client's address in an `X-Real-IP` header. Login rate limits use it. The server only trusts it from a private or loopback address, so run the proxy on the same machine or network.
- Pass WebSocket upgrades. The ESP32s and the live API use WebSockets.

If you use Cloudflare, leave Rocket Loader off. It rewrites the page scripts, and the server blocks scripts it doesn't know.

## 6. Make your account

Go to `https://<your domain>/register` and sign up with the email you set as `ADMIN_EMAIL`.

No email provider yet? Leave `SMTP_HOST` empty in `.env` (run `docker compose up -d` again after changing it). The confirmation link is then printed in the server log instead of emailed:

```sh
docker compose logs shocky
```

## 7. Set up your hardware

Follow [Get started](get-started.md) as normal, on your own server instead of shocky.app.

USB setup fills in your server's address by itself. For [hotspot setup](Hotspot.md), type your domain in the **Server** field.

## Updating

```sh
docker compose pull
docker compose up -d
```

To stay on one version, change the image tag in `compose.yaml`, for example to `:0.1.2`.

## The ESP32 and certificates

The ESP32 only trusts certificates from these authorities: Google Trust Services, GlobalSign, Let's Encrypt, SSL.com and Sectigo (USERTrust). The list is in the firmware's [`src/roots.h`](https://github.com/ShockyApp/ShockyFirmware/blob/main/src/roots.h). Let's Encrypt and Cloudflare certificates both work.

A server on your own network without HTTPS also works for the ESP32. Give it the full address, like `http://192.168.1.5:8000`. In USB setup, that's under **Server address**.

## Admin

The admin account gets a **Users** tab (under **More** on a phone). From there you can:

- **+ Invite someone:** makes a sign-up link that works even when sign-ups are closed. Each one works for one account, for 7 days.
- **Disable** or **delete** accounts.

Usernames can't be changed. A deleted account's username stays taken, so nobody can pose as that person later.

Usernames that sound like the people running the site, such as `admin` or `shocky-support`, are reserved. Only the admin can take one.

### Someone lost their two-factor login

If someone loses both their phone and their recovery codes, check it's really them. Then turn off their two-factor login, with their email:

```sh
docker compose exec shocky python -c "import sqlite3; c = sqlite3.connect('/data/shock.db'); c.execute('UPDATE users SET totp_secret = NULL, totp_last = NULL, recovery_codes = NULL WHERE email = ?', ('them@example.com',)); c.commit()"
```

## Running your own changes

Edit the code, then build and start it:

```sh
docker compose up -d --build
```
