# Pico USB oscilloscope - analog front end in LTspice

[Back to wiring and pin connections](../README.md)

[Open or download the editable .asc](analog-front-end.asc)

[![Schematic open in LTspice](screenshot.jpg)](screenshot.jpg)

## Run the simulation

Open the schematic in LTspice and click **Run**. Click a labeled wire to plot its voltage or a component to plot its current. The built-in measurements appear in **View → SPICE Error Log**.

The input is a 500 Hz sine wave centered at 2.5 V with a 2 V amplitude. R1 and R2 halve the input. A behavioral unity-gain buffer stands in for the MCP6002 and drives the 1 kΩ / 100 nF ADC filter. The buffer limits its output to the simulated supply rails.

Probe V(BNC_IN), V(DIV) and V(ADC). The RC corner is approximately 1.59 kHz. The ADC is a high-impedance load in the model. Sampling, USB, noise and MCP6002 dynamics require separate checks.

## LTspice 26.2.1 reference run

The reference run measured about 4.00 Vpp at the BNC input and 1.91 Vpp at the ADC node at 500 Hz.
