---
title: VRChat
parent: Using Shocky
nav_order: 2
---

# VRChat (Shocky OSC)

Shocky OSC is a Windows app that links your shockers to your VRChat avatar. Touches and menu buttons on your avatar set them off, and your avatar menu sets how strong and how long.

## Set it up

1. **Turn on OSC in VRChat:** action menu > Options > OSC.
2. **Download** [shocky-osc.exe](https://github.com/ShockyApp/ShockyOSC/releases/latest/download/shocky-osc.exe) and run it. There's nothing to install. Run it on the same PC as VRChat.
3. **Connect:** the server is `shocky.app` unless you type your own. Click **Get a key**. On the website's **API** tab, make a key with both permissions (**See devices and shockers** and **Control shockers**). Paste it into the app and click **Connect**.

   ![Making an API key](images/api-key.png)

4. **Set your limits** in the app. Nothing it sends can go over them.
5. **Name your shockers** to match your avatar. For the avatar parameter `Shocky/Shock/leftleg`, type `leftleg`. Capitals matter.

While the app is open, it's on. Close it to turn it off.

## Default trigger: Touch

The app starts with one trigger. Touch the contact `Shocky/Shock/<name>` on your avatar for half a second, and the shocker with that name goes off.

Avatar menu radials can set the strength and length for every shocker:

| Parameter | Sets |
|---|---|
| `Shocky/MinPower` | Lowest intensity (full is 100%) |
| `Shocky/MaxPower` | Highest intensity (full is 100%) |
| `Shocky/Duration` | Length (full is 10 seconds) |

Without them, it's 10 to 25% for 1 second. They can never go past your limits.

## More

Custom triggers, feedback to your avatar, sharing trigger setups and fixes for connection problems are in the [Shocky OSC readme](https://github.com/ShockyApp/ShockyOSC#readme).
