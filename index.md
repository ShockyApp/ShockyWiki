---
title: Home
nav_order: 1
---

# Shocky

Shocky lets you control CaiXianlin 433 MHz shockers from a website, from your phone, from VRChat or from your own scripts. You can also hand out share links so other people can control them, within limits you set.

![Two shockers on the Shockers tab](images/shockers.png)

## How it works

```
shocky.app  <──Wi-Fi──>  ESP32  ──433 MHz radio──>  shockers
```

- **The ESP32** is a small Wi-Fi board. It sits at home, plugged into USB power, and turns commands from the website into radio signals.
- **The transmitter** is a tiny radio board wired to the ESP32.
- **The shockers** pick up the radio signals.
- **The website** ([shocky.app](https://shocky.app), or your own server) is where you control everything.

## Pick a server

- **[shocky.app](https://shocky.app) (recommended):** nothing to run or maintain. [Sign up](https://shocky.app/register) and you're ready.
- **Your own server:** you run it, on your own machine and domain. See [Host your own server](Hosting.md).

The rest of the guides use shocky.app. On your own server, use its address instead.

## Start here

Read [Safety](Safety.md) first, then follow these in order.

1. [Buy the hardware](Hardware.md)
2. [Wire it up](Wiring.md)
3. [Set up the ESP32](Device-setup.md)
4. [Add and pair your shockers](Shockers.md)

Then:

- [Share with other people](Share-links.md)
- [Use it in VRChat](VRChat.md)

Stuck? See [Troubleshooting](Troubleshooting.md). If your ESP32 board doesn't work, [report it](Report-a-board.md).

## Safety

{: .warning }
Shockers give real electric shocks. Never put one on the neck, head or chest. **Read [Safety](Safety.md) before you start.**

Shocky has no emergency stop button. Keep the ESP32 somewhere you can quickly unplug it: cutting its power stops the shockers. Best of all, have someone with you who can unplug it in an emergency. See [Stopping](Safety.md#stopping).
