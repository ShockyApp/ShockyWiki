---
title: 2. Wire it up
parent: Get started
nav_order: 2
---

# 2. Wire it up

Unplug the ESP32 from USB first. Then connect three wires:

![ESP32 5V to transmitter VCC, GND to GND, GPIO 4 to DATA](images/wiring.svg)

| ESP32 pin | Transmitter pin |
|---|---|
| **5V** (some boards label it **VIN**) | **VCC** |
| **GND** | **GND** |
| **GPIO 4** | **DATA** |

## Finding the pins

- **GPIO 4** may be printed as **4**, **D4**, **G4** or **IO4**, depending on the board.
- The ESP32 has several **GND** pins. Any of them works.
- If you'd rather use a pin other than GPIO 4, that's fine. Pick it during [setup](Device-setup.md). The setup page only lists pins that are safe on your chip.

## Antenna

The transmitter's antenna is the coil already on the board. There's nothing to add.

Next: [set up the ESP32](Device-setup.md).
