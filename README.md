# Pico USB Oscilloscope

A single-channel RP2040 USB oscilloscope design for slow 0–5 V signals from isolated, low-energy bench circuits. The analog front end buffers the signal before the Pico samples it and sends the readings to a laptop.

[![Low-voltage signal path from the analog input through the Pico to a laptop](visuals/overview.svg)](visuals/README.md)

## Status

The analog front end is modeled in LTspice. The first prototype targets 20 kSamples/s for DC and roughly 10–500 Hz signals. Calibration and trigger behavior are open hardware checks.

## Project files

- [Visual overview](visuals/README.md)
- [Wiring schematic](schematic/README.md)
- [LTspice analog front-end model](schematic/ltspice/README.md)
- [Build and test plan](tests/README.md)
- [Bill of materials](bom/README.md)

---

**Created by** kl · [krishnalaksheta@gmail.com](mailto:krishnalaksheta@gmail.com)  
**Generated with** AI: Codex (OpenAI), Gemini (Google)
