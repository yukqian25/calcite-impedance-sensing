# Rev A bench bring-up · 21 December 2026

A four-terminal resistor fixture gave **987 Ω** for a nominal 1 kΩ section. The oscilloscope measured both buffered sense nodes and the shunt directly. This test covers the excitation path, voltage followers and shunt. The ADC input filters, current buffer output and digital samples still need verification.

[Recorded measurements (CSV)](measurements.csv) · [Schematic](../../images/Calcite_RevA.pdf)

## Known-resistance test

Three nominal 1 kΩ resistors in series connected J1 pins 1 through 4 in order. J2 supplied a sine wave with settings of 1 kHz and 500 mVpp. The inner pins sensed the drop across the middle resistor. Return current flowed through R1 to ground.

| Scope trace | Node | Measured peak-to-peak |
|---|---|---:|
| CH1 | Excitation at J1 pin 1 | 499 mV |
| CH2 | TP5, buffered positive sense | 430 mV |
| CH3 | TP6, buffered negative sense | 370 mV |
| CH4 | TP2, voltage across R1 | 304 mV |
| CH2 − CH3 | Differential waveform | 63.84 mV |

The scope subtracted the two waveforms before measuring peak-to-peak amplitude. Subtracting the two displayed amplitudes would give a different result.

Using the nominal 4.7 kΩ shunt, the current was 304 mV / 4.7 kΩ = 64.68 µA peak-to-peak. For a resistive load, the magnitude ratio gives

**R = 4,700 Ω × 63.84 / 304 = 987 Ω.**

The result falls 13 Ω (1.30%) below nominal. The actual middle resistance and shunt tolerance contribute to uncertainty. A single reading cannot establish accuracy, repeatability or sensitivity to a 1% change.

## Power and ADC checks

| Measurement | Observation |
|---|---|
| Keysight E36441A, CH1 | 3.299 V, approximately 10 mA, constant voltage |
| TP3 and TP4 relative to TP1 | +3.3 V and −2.9 V |
| U1 internal regulator at C3 | 1.799 V |
| J3 pin 6, DRDY | Visually consistent with conversion activity. Period unmeasured. |

During the first rail check, moving the supply leads to the test pads caused a current-limit event. The +1.4 V reading from that setup was discarded. With power fixed at J3 and a DMM on the test pads, the rail readings above repeated.

## Experimental setup

The Rev A PCB was tested using a three-resistor network
to emulate a four-terminal resistive specimen.

A function generator supplied sinusoidal excitation,
while a four-channel oscilloscope simultaneously
monitored the excitation voltage, buffered sense
voltages and shunt voltage.

![Calcite Rev A experimental setup](../../images/experimental-setup.jpg)

## Assembly photos

| Component side · panel 0002 | Solder side · panel 0004 |
|---|---|
| ![Rev A component side](../../images/pcb-actual-front.jpg) | ![Rev A solder side](../../images/pcb-actual-back.jpg) |

![Rev A component detail](../../images/pcb-actual-detail.jpg)

## Follow-up

Read the ADC over SPI, compare both channels with the scope traces, and repeat with independently measured resistors before testing concrete.
