# Calcite | Structural Health Monitoring

## Overview

A mixed-signal embedded instrumentation system designed 
to measure load-dependent electrical impedance changes 
in carbon-fiber-reinforced concrete for structural 
health monitoring applications.

## Technical Objectives

- Four-probe AC impedance measurement
- Low-noise analog front-end design
- Custom mixed-signal PCB
- STM32-based data acquisition
- Digital signal processing and impedance extraction

## Project Status

- [x] Initial experimental validation
- [ ] Analog front-end simulation
- [x] Schematic design
- [x] PCB layout
- [x] ERC and DRC verification
- [x] PCB fabrication order
- [x] Preliminary Rev A power and analog bring-up
- [ ] ADC readout over SPI and calibration
- [ ] Integrated embedded firmware
- [ ] System-level validation

## Repository Structure

| Directory | Description |
|---|---|
| hardware | Schematics, PCB layouts, manufacturing files |
| simulation | LTspice circuit simulations |
| firmware | STM32 embedded C/C++ |
| signal-processing | Python signal analysis |
| data | Experimental measurements |
| validation | Testing procedures and results |
| docs | Engineering documentation |
| images | Hardware photographs and figures |

## Tools and Technologies

- KiCad
- LTspice
- STM32CubeIDE
- C/C++
- Python
- Analog Discovery 3
- Oscilloscope
- Instron 4206

## Hardware Architecture

The Rev A mixed-signal PCB is designed for four-probe
AC impedance measurement, incorporating analog signal
conditioning, voltage and current sensing, and digital
data acquisition.

### Rev A Schematic

![Calcite Rev A Schematic](images/Calcite_RevA.svg)

[View full-resolution schematic (PDF)](images/Calcite_RevA.pdf)

[Download editable KiCad schematic](hardware/kicad/Calcite_RevA.kicad_sch)

### PCB Layout

Two-layer mixed-signal PCB integrating the analog
front end, signal conditioning, and data acquisition
circuitry.

![PCB Layout](images/pcb-layout.png)

### 3D Board Visualization

| Front View | Back View |
|:---:|:---:|
| ![Front](images/pcb-3d-front.png) | ![Back](images/pcb-3d-back.png) |

### Manufacturing

Rev A fabrication and assembly files are available
in the [manufacturing directory](hardware/manufacturing/).

- Gerber files
- Plated and non-plated drill files
- Bill of materials (BOM)
- Component placement list (CPL)

## Experimental Results

### Rev A Hardware

![Assembled PCB](images/pcb-actual-detail.jpg)

### Experimental Setup

![Experimental Setup](images/experimental-setup.jpg)

A three-resistor network emulated a four-terminal
resistive specimen. A function generator supplied
1 kHz sinusoidal excitation while a four-channel
oscilloscope monitored the analog measurement chain.

### Preliminary Validation

| Parameter | Measured |
|---|---:|
| Supply voltage | 3.299 V |
| Current consumption | ~10 mA |
| Negative supply rail | −2.9 V |
| ADC internal regulator | 1.799 V |
| Nominal test resistance | 1,000 Ω |
| Reconstructed resistance | 987 Ω |
| Deviation from nominal | 1.30% |

ADC readout, calibration and concrete testing with
Rev A remain in progress.

[Detailed validation report](validation/2026-12-21/README.md)
