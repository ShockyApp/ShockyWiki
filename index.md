---
title: Home
nav_order: 1
---

# Shocky wiki

Shocky is a small self-hosted shocker server. It is one Docker container ([ShockyHub](https://github.com/ShockyApp/ShockyHub)) plus generic ESP32 firmware ([ShockyFirmware](https://github.com/ShockyApp/ShockyFirmware)), and it drives CaiXianlin 433 MHz shockers. Anyone can sign up, add their own ESP32s and shockers, and hand out limited share links.

```
browser / API ──HTTPS──> Cloudflare ──> nginx ──> Shocky (Docker, :8000) <──wss── ESP32 ──433 MHz──> shockers
                                                 ShockyHub OSC on the same network ──UDP──┘
```

## Getting started

1. [Host a server](Hosting.md), or get an account on someone else's.
2. [Accounts](Accounts.md): sign up, confirm your email, and turn on two-factor login.
3. [Hardware](Hardware.md): what to buy and how to wire it.
4. [Set up a device](Device-setup.md): flash and configure the ESP32 from your browser, or over its Wi-Fi hotspot.
5. [Shockers](Shockers.md): add and pair them.
6. [Share links](Share-links.md): let other people control your shockers, within limits.

For apps and scripts, see the [API](API.md).

## Screenshots

![Shocker controls](images/shockers.png)

<details>
<summary>More: a share link on a phone, share links, the log and devices</summary>

<img src="images/share.png" alt="A share link opened on a phone, with its limits hatched on the sliders" width="360">

![Share links](images/shares.png)
![Log of every command](images/logs.png)
![Devices](images/devices.png)

</details>

## Safety

- The firmware stops every shocker when it loses the server connection.
- Every command ends with 300 ms of "vibrate 0" so the collar stops.
- Duration is capped at 30 s on both the server and the firmware.
