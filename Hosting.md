---
title: Hosting a server
nav_order: 2
---

# Hosting a server

You need Docker with Compose, and a domain with HTTPS in front (the diagram on the [home page](index.md) uses Cloudflare and nginx).

```sh
git clone https://github.com/ShockyApp/ShockyHub && cd ShockyHub
cp .env.example .env   # then fill it in, see the comments
docker compose pull && docker compose up -d
```

That runs the newest release (`ghcr.io/shockyapp/shockyhub:latest`, built by GitHub for each `v*` tag). Run the same line again to update. To pin a release, change the tag in `compose.yaml` (for example `:0.1.1`). To run your own changes, use `docker compose up -d --build` instead.

The SQLite database is stored in `./data`.

Settings, all in `.env`:
- `BASE_URL`: the public address. Emailed links use it.
- `REGISTRATION_OPEN`: set it to `false` to stop new sign-ups. The admin can still make invite links in the **Users** list. Each one opens the sign-up page and works for one account, for 7 days.
- `ADMIN_EMAIL`: the account with this email gets the **Users** list, where it can invite people and disable or delete accounts.
- `CONTACT`: your name and email for the public terms and privacy page at `/terms`. Read that page and edit [`server/static/terms.html`](https://github.com/ShockyApp/ShockyHub/blob/main/server/static/terms.html) to fit your server.
- `TURNSTILE_SITE_KEY` and `TURNSTILE_SECRET`: Cloudflare Turnstile keys for the sign-up, login and forgot-password forms. `.env.example` has Cloudflare's always-pass test keys.
- `SMTP_*`: outgoing mail for confirmation and reset emails. Without `SMTP_HOST`, emails are printed to the container log instead, which is handy for development.

Put a reverse proxy in front with HTTPS. There's an nginx example in [nginx.example.conf](https://github.com/ShockyApp/ShockyHub/blob/main/nginx.example.conf). It must pass `X-Real-IP`, because the login rate limits are per client IP. The server only believes that header from a private or loopback address (your proxy), so keep the proxy on the LAN or the same host.
The server sends its own security headers, including a Content-Security-Policy that only runs known scripts. Leave Cloudflare's Rocket Loader off, because it rewrites scripts. Restart the server after editing a script inside an HTML page.
