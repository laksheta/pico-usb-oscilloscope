# Build and test plan

[Project overview](../README.md) · [Wiring schematic](../schematic/README.md) · [Bill of materials](../bom/README.md)

## First build

Start at 20 kSamples/s with DC and roughly 10–500 Hz. Input range and sample rate are design targets to verify during bring-up.

1. Build the divider, clamps and MCP6002 buffer. Confirm a 1.0 V, 2.5 V and 4.0 V input from a current-limited source measures close to half at the buffer output. Calibrate the reconstruction against a multimeter.
2. Use the ADC FIFO with paced sampling and transmit blocks through USB. In the host plot, convert readings back to input volts using the measured zero offset and gain.
3. Apply a known unipolar 100 Hz sine wave. Check frequency, peak-to-peak voltage and rising-edge trigger. Repeat at 500 Hz, then test a square wave to see how the analog filter rounds edges.
4. Use the `dds-signal-generator` checkout as a source once its output range and polarity have been checked. Connect grounds only after verifying the source reference.

Use this USB-ground-referenced input only on isolated, low-energy circuits within 0–5 V. Keep the ground clip at the circuit reference. Mains, floating high-side nodes and negative inputs require appropriately rated measurement equipment. [Tektronix measurement grounding guidance](https://www.tek.com/en/documents/technical-brief/floating-oscilloscope-measurements-and-operator-protection)
