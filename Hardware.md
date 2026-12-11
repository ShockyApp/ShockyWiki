---
title: Hardware
nav_order: 4
---

# Hardware

Hardware we use:
- **ESP32:** [ESP32 DevKit (CP2102)](https://www.aliexpress.com/item/1005013186436956.html). Any ESP32, ESP32-S2, ESP32-S3 or ESP32-C3 board works, for example an S2 Mini, a C3 SuperMini or an S3 DevKitC. The flasher detects the chip and installs the matching build. On S2, S3 and C3 boards, use the port wired straight to the chip (on boards with two USB ports it is usually labelled USB, not UART). On an S2, pick the port again after flashing, because it shows up as a new device. Not supported: the ESP8266, which has no RMT peripheral, and the ESP32-C6, which needs a newer Arduino core.
- **433 MHz transmitter:** [this ASK module](https://www.aliexpress.com/item/1005008139958567.html). Other 433 MHz ASK transmitters should work too, such as the FS1000A or, better, an STX882 / H34A.
- **Shockers:** [CaiXianlin 433 MHz shockers](https://www.aliexpress.com/item/1005005133046985.html).

Wire the transmitter like this:
- VCC to 5V (or 3.3V)
- GND to GND
- DATA to a free GPIO (4 by default)

Solder a 17 cm wire to ANT as the antenna. It makes a big difference to range.

Next: [set up the device](Device-setup.md).
