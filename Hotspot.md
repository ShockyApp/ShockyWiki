---
title: Set up over the hotspot
parent: Troubleshooting
nav_order: 1
---

# Set up over the hotspot

An ESP32 with the Shocky firmware can be set up from a phone, over its own Wi-Fi hotspot. Use this when:

- USB setup doesn't work on your computer, but the firmware is already on the ESP32.
- You want to move a device to a different Wi-Fi network.

## When the hotspot is on

The hotspot is named **Shocky-** and four characters, for example `Shocky-3F2A`.

| The ESP32 is... | Hotspot |
|---|---|
| Flashed, but never set up | Always on, no password |
| Set up, but can't reach its Wi-Fi for 5 minutes | On, with a password. The password is inside the device's card, under **Set up over Wi-Fi hotspot** |

While the hotspot is on, the ESP32 keeps trying its saved Wi-Fi once a minute. It doesn't try while a phone is connected to the hotspot, so you don't get kicked off halfway through. Once the Wi-Fi is back, the hotspot turns off.

## Steps

1. On the **Devices** tab, click the device's card to open it. Open **Set up over Wi-Fi hotspot** and click **Make pairing code**. The code works once, for 30 minutes.

   ![A pairing code on the device's card](images/hotspot-pairing.png)

2. On your phone, join the **Shocky-** hotspot.
3. The setup page opens by itself. If it doesn't, go to `10.1.1.1` in the browser.
4. Fill in the page:
   - **Wi-Fi network** and **password** (2.4 GHz only)
   - **Server:** `shocky.app`, or your own server's address
   - **Pairing code:** the code from step 1. Only changing Wi-Fi on a device that's already set up? Leave it empty.
   - **TX pin:** the pin wired to the transmitter's DATA

   <img src="images/hotspot-page.png" alt="The ESP32's setup page" width="300">

5. Tap **Save and restart**.

The ESP32 restarts, joins your Wi-Fi and comes online on the website within a minute.

If something goes wrong (wrong Wi-Fi password, wrong server, expired code), the hotspot comes back. Join it again and the page says what went wrong.

## Server address

- A plain name like `shocky.app` means HTTPS.
- For a server on your own network without HTTPS, type it in full, for example `http://192.168.1.5:8000`.
