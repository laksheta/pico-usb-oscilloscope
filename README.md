# Pico USB Oscilloscope

A single-channel USB scope for plotting slow 0–5 V signals from low-energy bench circuits. An RP2040 samples a buffered half-scale input and sends blocks to a laptop.

![Project overview](visuals/overview.svg)

**Parts budget** Rp140.500–285.500 for the base build, before shipping and tools. See the BOM for price sources.

## Project files

- [LTspice simulation](schematic/ltspice/README.md) with an editable schematic, screenshot, and reference measurements
- [Bill of materials](bom/README.md) with quantities, prices and purchase links
- [Wiring schematic](schematic/README.md) with pin connections and checks
- [Visual overview](visuals/README.md) with its full-size drawing

## First build

Start at 20 kSamples/s with DC and roughly 10–500 Hz. Input range and sample rate are design targets to verify during bring-up.

1. Build the divider, clamps and MCP6002 buffer. Confirm a 1.0 V, 2.5 V and 4.0 V input from a current-limited source measures close to half at the buffer output. Calibrate the reconstruction against a multimeter.
2. Use the ADC FIFO with paced sampling and transmit blocks through USB. In the host plot, convert readings back to input volts using the measured zero offset and gain.
3. Apply a known unipolar 100 Hz sine wave. Check frequency, peak-to-peak voltage and rising-edge trigger. Repeat at 500 Hz, then test a square wave to see how the analog filter rounds edges.
4. Use the `dds-signal-generator` checkout as a source once its output range and polarity have been checked. Connect grounds only after verifying the source reference.

Use this USB-ground-referenced input only on isolated, low-energy circuits within 0–5 V. Keep the ground clip at the circuit reference. Mains, floating high-side nodes and negative inputs require appropriately rated measurement equipment. [Tektronix measurement grounding guidance](https://www.tek.com/en/documents/technical-brief/floating-oscilloscope-measurements-and-operator-protection)
