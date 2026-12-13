---
title: 1. Buy the hardware
parent: Get started
nav_order: 1
---

# 1. Buy the hardware

## Shopping list

| Part | What to buy | How many |
|---|---|---|
| ESP32 board | Any kind of ESP32 dev kit from AliExpress. USB Type C preferred. | 1 |
| 433 MHz transmitter | [433 MHz transmitter module](https://www.aliexpress.com/item/1005008139958567.html) | 1 |
| Shockers | [CaiXianlin 433 MHz shocker](https://www.aliexpress.com/item/1005005133046985.html) | as many as you want |
| Jumper wires | [Dupont 10cm kit](https://www.aliexpress.com/item/1005003641187997.html) | a kit |
| USB cable | One that works with the ESP32. | 1 |
| USB power | Any USB power brick. | 1 |

One ESP32 runs all your shockers. You don't need one per shocker.

### About the parts

- **The transmitter** has a coil antenna already on the board. There's nothing to add.
- **Soldering** is up to you. This is a DIY build. Some listings sell the boards with their pins already soldered on. If you don't want to solder, buy those, and connect them with jumper wires.
- **Jumper Wires** technically come in 3 different formats. Male-male, male-female and female-female. Getting the pack that has all 3 types only costs a few more dollars and means you have some spare for future projects. _If you buy a pre-soldered board that has pins, you only need the female-female connector._
- **The shockers** come on a collar strap that's really uncomfortable. There are community artists that create custom aftermarket ones. Got a 3D printer? There's a [printable spacer](https://github.com/OpenShock/3DPrints/tree/master/LolasCollarSpacer) for these shockers, made by OpenShock. It has holes so you can still charge it and reach the power button. There's also a slimmer version in the same folder.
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
