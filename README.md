# Threshold-Voltage-Compensation-Circuit-and-Folded-Integrator-for-AMOLED-Displays

## Overview

This project focuses on the design and simulation of an AMOLED pixel circuit with threshold-voltage compensation and a folded current integrator for pixel-current readout.

The work includes the implementation of a **2T1C pixel circuit**, device-level modeling of **nTFT, pTFT, and OLED**, and analysis of a **folded integrator** designed to improve transimpedance gain while preventing saturation.

## Methodology

- **2T1C Pixel Circuit:** Designed an AMOLED pixel circuit consisting of two TFTs and one storage capacitor for controlling OLED current.

- **Threshold-Voltage Compensation:** Analyzed the effect of threshold-voltage variation on display brightness and implemented a compensation approach to improve pixel uniformity.

- **Device Modeling:** Developed and simulated nTFT and pTFT models using **Verilog-A** and analyzed their transfer and output characteristics.

- **OLED Modeling:** Created an equivalent OLED circuit and analyzed its I-V characteristics.

- **Pixel Operation:** Simulated the four phases of pixel operation: **Reset, Program, Data Write, and Emission**.

- **Current Integration:** Simulated a conventional current integrator and studied the trade-off between sensitivity and maximum input current.

- **Folded Integrator:** Implemented a folded integrator approach to enhance transimpedance gain and prevent saturation.

## Tools Used

- Cadence Virtuoso
- Verilog-A
- MATLAB
- Analog Circuit Simulation

## Results

The 2T1C pixel circuit was analyzed for threshold-voltage compensation across different operating phases. The folded integrator demonstrated improved transimpedance gain and reduced saturation limitations compared with a conventional current integrator.
