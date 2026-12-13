---
title: Report a board
parent: Troubleshooting
nav_order: 2
---

# Report a board

ESP32 board or transmitter not working? Report it, so it can be fixed and other people know which parts to avoid.

Working boards that aren't on the [shopping list](Hardware.md) are worth reporting too.

## How to report

1. Check [Troubleshooting](Troubleshooting.md) first.
2. Get the device log (see below).
3. Open the **[board report form](https://github.com/ShockyApp/ShockyFirmware/issues/new?template=board-report.yml)** and fill it in.

## Getting the device log

### The device has been online

On the **Devices** tab, click the device's card to open it, then open **Log**. Copy the lines.

### The device never comes online

Read the log over USB with a serial monitor:

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/).
2. Plug in the ESP32 and run:

   ```sh
   uvx platformio device monitor -b 115200
   ```

3. Press the ESP32's reset button (often **RST**), and copy what it prints.

Close the serial monitor before using the website's USB setup again. Only one program can use the port at a time.

The log shows your Wi-Fi network's name. Remember to sanatise the log before you post (just remove the sensitive information).
