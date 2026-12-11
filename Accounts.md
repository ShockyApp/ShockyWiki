---
title: Accounts
nav_order: 3
---

# Accounts

1. Sign up with a username, an email and a password of at least 10 characters. The username is the only name other users see; your email stays private, except to the admin. You can change the username under **Account**, once every 90 days. Names that sound like the people running the site, such as `admin` or `shocky-support`, are reserved for the admin, who can switch to one there.
2. Confirm your email with the link we send, and enter your password on that page. The link works for 24 hours. A sign-up that isn't confirmed is deleted after about a week.
3. Use **Forgot password** if you need to reset. Reset links work for 1 hour and log you out everywhere. Your API keys and share links keep working, so delete any you don't trust.
4. Optional: turn on **two-factor login** under **Account**. Logging in and resetting your password then need a code from an authenticator app, or one of 8 single-use recovery codes. API keys don't need one.

If someone loses both their phone and their recovery codes, check it's really them, then turn it off on the server:

```sh
docker compose exec shocky python -c "import sqlite3; c = sqlite3.connect('/data/shock.db'); c.execute('UPDATE users SET totp_secret = NULL, totp_last = NULL, recovery_codes = NULL WHERE email = ?', ('them@example.com',)); c.commit()"
```

Everything you add belongs to your account only. Each account can have up to 10 devices, 30 shockers, 50 share links and 20 API keys.

You can delete your account under **Account**.
