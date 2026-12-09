# Board Overview

A 2-layer, 2 oz copper power distribution and telemetry board designed in KiCad for 3S–6S LiPo multirotor systems, featuring high-current ESC distribution, current and voltage sensing, and regulated 5.1V and 3.3V rails[cite: 1, 2].

## Board Views

| Board View 1 | Board View 2 |
| :---: | :---: |
| ![Board View 1](1.png) | ![Board View 2](2.png) |

* **Power Input & Protection:** Accepts battery input with a TVS surge suppressor and low-ESR bulk capacitor to absorb voltage spikes.
* **Current Sensing:** Uses parallel low-ohm shunt resistors and a high-voltage current-sense amplifier with Kelvin routing to output an analog current signal.
* **Power Regulation & Telemetry:** Steps down battery voltage to a 5.1V rail for the flight controller, generates a dedicated 3.3V supply for the current sensor, provides an 11:1 RC-filtered battery voltage divider, and exposes flight-controller signals via a connector and direct-solder pads alongside power status LEDs[cite: 1, 2].

## Schematic

![Schematic](3.png)
