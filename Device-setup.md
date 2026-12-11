---
title: Setting up a device
nav_order: 5
---

# Setting up a device

Wire it up first: see [Hardware](Hardware.md).

Everyone uses the same firmware, and it's set up from the browser (Chrome or Edge on a computer):
1. Under **Devices**, choose **Add device**. The setup steps open.
2. **Flash firmware:** plug the ESP32 in by USB. Leave **Version** on the newest unless you need an older one, click **Flash firmware**, pick its port and click Install. Leave **Erase device** unticked to keep the settings of a board that's already set up.
3. **Connect:** when flashing finishes, the page connects by itself, reads the board's info and scans for Wi-Fi. If it doesn't, or you skipped flashing, click **Connect to ESP32**.
4. Pick your network (2.4 GHz only), enter its password and choose the TX pin.
5. **Save to ESP32:** this writes Wi-Fi, the pin, the server address and a fresh device token, then waits until the device comes online.

You can run setup again at any time, for example to change networks. Each run makes a new device token, so the old one stops working.

## Setup hotspot (no USB needed)

A flashed device that isn't set up yet opens an open Wi-Fi hotspot called `Shocky-XXXX`. To set it up from a phone:
1. On the device's card, open **Set up over Wi-Fi hotspot** and click **Make pairing code**. You get a short code like `K7QM-2X9P`. It works once, for 30 minutes.
2. Join the hotspot. The setup page opens by itself, or go to `10.1.1.1`.
3. Pick your Wi-Fi and enter its password. Enter the server address shown on the card (any Shocky server works), the pairing code and the TX pin, then save.

The device restarts, joins your Wi-Fi and sends the pairing code to the server (`POST /api/pair`). In return it gets its device token and hotspot password. If something goes wrong, such as a wrong Wi-Fi password, an unreachable server or an expired code, the hotspot comes back and its page says what went wrong.

For the **Server** field, a plain name like `shocks.example.com` means HTTPS on port 443. Use `http://192.168.1.5:8000` for a server on your LAN without TLS.

If a device that's already set up can't reach its Wi-Fi for 5 minutes, it opens the same hotspot. This time it's protected with the hotspot password shown on the device's card. Use it to switch to another network. You can leave the pairing code empty to keep the current pairing. While the hotspot is up, the device tries its saved Wi-Fi every minute. It skips a try while a phone is connected to the hotspot, so you aren't kicked off mid-setup. Once the Wi-Fi is back, the hotspot turns off.

The Devices page refreshes each device's status every 5 seconds. It also shows latency: the round-trip time of a ping the server sends every 10 seconds.

Each device card also has:
- **TX pin:** a dropdown with the safe pins for that chip. A change takes effect right away, without a restart. **I know what I'm doing** adds every other output pin except the flash chip's. Those can stop the ESP32 starting or cut off USB. The same switch is in USB setup and on the hotspot page.
- **Log:** the device's log, the same lines it prints over USB, refreshed every 5 seconds. Lines from while it was offline (booting, joining Wi-Fi, pairing) arrive once it reconnects, up to the last 20. The server keeps the last 200 lines per device in memory, so a server restart clears them.

Apps on the same network can send commands straight to the ESP32. See [Local control](API.md#local-control).

The fallback hotspot always needs that password, so nobody nearby can repoint your device while its Wi-Fi is down.

The ESP32 connects out to `wss://<your host>/ws/device` and checks the server's certificate against the roots in the firmware's [`src/roots.h`](https://github.com/ShockyApp/ShockyFirmware/blob/main/src/roots.h). Those are the roots Cloudflare's certificates chain to. **Server address** in setup lets you point it at a LAN address over plain `ws://` instead.

The firmware lives in [ShockyFirmware](https://github.com/ShockyApp/ShockyFirmware). The flasher downloads it from [firmware.shocky.app](https://firmware.shocky.app/) and lets you pick any released version (the newest by default). To flash without the browser, see that repo's README.

Next: [add your shockers](Shockers.md).
