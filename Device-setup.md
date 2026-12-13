---
title: 3. Set up the ESP32
parent: Get started
nav_order: 3
---

# 3. Set up the ESP32

This installs the Shocky firmware on the ESP32 and connects it to your Wi-Fi. It all happens in the browser.

You need Chrome, Edge or Firefox on a computer, and the ESP32 plugged into it by USB.

{: .note }
**Using Firefox?** You need Firefox 151 or newer. The first time you click **Flash firmware**, Firefox asks you to allow the site to use serial devices before it shows the port list. Allow it, then carry on with step 4 below. If in doubt, use Chrome or Edge instead.

## Add the device

1. Log in to [shocky.app](https://shocky.app) (or your own server) and open the **Devices** tab. No account yet? [Sign up](https://shocky.app/register).
2. Click **+ Add device**, give it a name, and click **Add device**.

   ![The Add device form](images/add-device.png)

The setup steps open on the new device's card.

![The USB setup steps: flash, connect, Wi-Fi](images/usb-setup.png)

## Step 1: Flash the firmware

1. Plug the ESP32 into the computer by USB.
2. Leave **Version** on the newest one.
3. Click **Flash firmware**.
4. The browser asks which port to use. Pick the ESP32 and click **Connect**.
5. Click **Install**, and wait for it to finish. This takes a minute or two.

Already flashed this board before? Leave **Erase device** unticked to keep its settings.

## Step 2: Connect

This happens by itself after flashing. The page reads the board's info and scans for Wi-Fi networks.

If nothing happens, click **Connect to ESP32** and pick its port again.

## Step 3: Wi-Fi and transmitter

1. **Network:** pick your Wi-Fi. Only 2.4 GHz networks show up.
2. **Password:** your Wi-Fi password.
3. **TX pin:** the pin wired to the transmitter's DATA. Leave it on **GPIO 4** if you followed the [wiring guide](Wiring.md).
4. Leave **Server address** as it is, unless you opted for your own server.
5. Click **Save to ESP32**.

The ESP32 restarts and joins your Wi-Fi. The page waits for it to come online.

## Done

The card says **Online**, and shows the chip, the firmware version and the round-trip time to the ESP32. Click the card to open it.

![An online device's card, opened, with its TX pin and log](images/device-online.png)

Unplug it from the computer and plug it into a USB charger wherever you want it. It reconnects by itself.

Not coming online? See [Troubleshooting](Troubleshooting.md#the-esp32-doesnt-come-online).

## Good to know

- You can run setup again at any time, under **Set up again over USB**, for example to change Wi-Fi. Each run gives the ESP32 a new key, and the old one stops working.
- **TX pin**, inside the card, changes the pin straight away, without a restart.
- **Log**, inside the card, shows what the ESP32 is doing. Useful when something doesn't work.
- No USB? A flashed ESP32 can also be set up from a phone, over its own Wi-Fi hotspot. See [Set up over the hotspot](Hotspot.md).
- The ESP32 will not update firmware by itself. Firmware updates may be released which add more functionality in the future. If you want to upgrade, simply flash again and ensure to leave "Erase device" **unticked**.

Next: [add and pair your shockers](Shockers.md).
