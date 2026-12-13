---
title: Troubleshooting
nav_order: 5
has_children: true
---

# Troubleshooting

Start with the device's **Log**: on the **Devices** tab, click the device's card to open it, then open **Log**. It shows what the ESP32 has been doing, including lines from before it came online.

## Flashing doesn't work

### "Setting up over USB needs Chrome or Edge on a computer"

Use Chrome, Edge or Firefox on Windows, macOS or Linux. Safari and phones can't flash.

### The ESP32 isn't in the list of ports

- Try another USB cable. Charge-only cables don't carry data.
- Try another USB port on the computer.
- Your computer may need a driver for the board's USB chip. The tested board uses a CP2102. Other boards often use a CH340.

### "Firmware installed, but the ESP32 didn't answer"

Press the ESP32's reset button (often labelled **EN** or **RST**), then click **Connect to ESP32** and pick its port.

### An S2 board disappears after flashing

That's normal. It comes back as a new port. Click **Connect to ESP32** and pick it again.

## The ESP32 doesn't come online

### "It hasn't come online yet" after saving

- Check the Wi-Fi password.
- Check the network is 2.4 GHz. The ESP32 can't use 5 GHz.
- Then connect and save again.

### It was online, and now it isn't

- Check it still has power.
- If your Wi-Fi changed, wait 5 minutes. The ESP32 then opens its hotspot, so you can [set it up over the hotspot](Hotspot.md).

## A shocker doesn't react

1. Check the shocker's card says **Online**. If not, the ESP32 is offline: see above.
2. Pair it again: hold the shocker's power button until it beeps, then press **Beep** on its card.
3. Open the device's **Log** (on the **Devices** tab, inside its card), and press **Beep** again. A line like `rf 12345 type 3 intensity 0 for 1000ms` means the ESP32 sent the signal.
   - Line there, but no beep: check the wiring, and that **TX pin** inside the device's card matches the pin wired to DATA.
   - No line: the command didn't reach the ESP32. The shocker's card shows the reason.

## The ESP32 won't start after changing the TX pin

This can happen with the pins under **I know what I'm doing**.

1. Unplug the transmitter's DATA wire, and pick another pin.
2. Still stuck? [Set it up over USB](Device-setup.md) again, with **Erase device** ticked.

## Still stuck

[Report it](Report-a-board.md).
