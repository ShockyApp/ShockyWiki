---
title: 1. Buy the hardware
parent: Get started
nav_order: 1
---

# 1. Buy the hardware

## Shopping list

| Part | What to buy | How many |
|---|---|---|
| ESP32 board | [ESP32 DevKit (CP2102)](https://www.aliexpress.com/item/1005013186436956.html) | 1 |
| 433 MHz transmitter | [433 MHz ASK transmitter module](https://www.aliexpress.com/item/1005008139958567.html) | 1 |
| Shockers | [CaiXianlin 433 MHz shocker](https://www.aliexpress.com/item/1005005133046985.html) | as many as you want |
| Jumper wires | 3 wires that fit the pins on your boards | 3 |
| USB cable | One that fits the ESP32 and **carries data** | 1 |
| USB power | Any USB phone charger, to keep the ESP32 running | 1 |

One ESP32 runs all your shockers. You don't need one per shocker.

### About the parts

- **The transmitter** has a coil antenna already on the board. There's nothing to add.
- **Soldering** is up to you. This is a DIY build. Some listings sell the boards with their pins already soldered on. If you don't want to solder, buy those, and connect them with jumper wires.
- **The USB cable** must carry data, not just power. Some cheap cables are charge-only, and the computer won't see the ESP32 through them.

## Other ESP32 boards

The links above are the tested parts. Other boards with these chips also work:

| Chip | Works? |
|---|---|
| ESP32 | Yes |
| ESP32-S2 (for example S2 Mini) | Yes |
| ESP32-S3 (for example S3 DevKitC) | Yes |
| ESP32-C3 (for example C3 SuperMini) | Yes |
| ESP32-C6 | No |
| ESP8266 | No |

The installer detects the chip and installs the right build by itself.

On S2, S3 and C3 boards with two USB ports, plug into the one wired straight to the chip. It's usually labelled **USB**, not **UART**.

## Other transmitters

Only the transmitter linked above is tested. If you try a different one, [report how it went](Report-a-board.md).

Next: [wire it up](Wiring.md).
