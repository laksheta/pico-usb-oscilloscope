# Wiring schematic

[Back to Pico USB Oscilloscope](../README.md) · [Bill of materials](../bom/README.md)

The 22 kΩ divider maps a 0–5 V input to 0–2.5 V. A Schottky pair clamps the divider node near the rails and a unity-gain buffer drives the ADC filter.

[![Open full-size wiring schematic](wiring.svg)](wiring.svg)

[Run the LTspice model or view its screenshot](ltspice/README.md)

## Connections

| From | To | Notes |
| --- | --- | --- |
| J1 BNC center | R1 22 kΩ → DIV | R2 22 kΩ from DIV to analog ground |
| DIV | U2A +IN and BAT54S midpoint | Lower diode anode at ground; upper diode cathode at 3.3 V |
| U2A OUT | U2A −IN and R3 1 kΩ → GP26 | C2 100 nF from GP26 to analog ground |
| Pico 3V3 OUT / AGND | U2 VDD / VSS | C1 100 nF close to U2 supply pins |
| J1 shield | Pico AGND | Same reference as analog front end and USB ground |
| U2B | OUT tied to −IN; +IN to AGND | Park the unused half as a follower |

## Wiring checks

- A 1 kΩ / 100 nF post-buffer filter gives a nominal 1.6 kHz corner. It attenuates higher frequencies but provides limited anti-aliasing. Keep signals inside the documented range and disconnect the input when the scope is unpowered.
- Check op-amp pin numbering and the series-diode orientation on the actual adapters. [Microchip MCP6002](https://www.microchip.com/en-us/product/MCP6002) · [RP2040 Pico hardware API](https://www.raspberrypi.com/documentation/pico-sdk/hardware.html)
