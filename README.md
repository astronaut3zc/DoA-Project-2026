# DoA-Project-2026
3rd year Mechatronics PCB design project 
# Direction of Arrival (DoA) Microphone Pre-amp Array

A dual-channel, high-precision hardware and software system designed to calculate the acoustic Direction of Arrival (DoA) using an interleaved microphone array. The project features an analog conditioning pipeline, high-speed ADC sampling, and digital signal processing to compute phase/time-delay differences.

## 🚀 Overview

This repository hosts the hardware design files, firmware, and performance analysis for a spatial audio tracking system. The core architecture uses a dual-microphone array to capture incident sound waves, condition the signal via a custom-designed low-noise pre-amplifier, and process the data on an ARM Cortex-M4 microcontroller to extract the sound source angle.

### Key Performance Metrics
* **Mean Absolute Error (MAE):** $9.8^\circ$ across tested acoustic environments.
* **Architecture:** Dual-channel analog phase-matched pipeline.

---

## 🛠️ Hardware Architecture

### 1. Analog Front-End (AFE)
The analog subsystem conditions the weak electret/MEMS microphone signals for the microcontroller's ADC.
* **Operational Amplifiers:** **MCP6004** quad op-amp configuration (chosen for rail-to-rail performance and low cost).
* **Signal Chain:** 
  * Low-noise pre-amplification stage.
  * Active Butterworth bandpass filtering to isolate human speech frequencies and eliminate high-frequency aliasing.
* **Component Optimization:** Designed strictly around the **E12 resistor/capacitor series** to ensure compatibility with standard manufacturing and eliminate "Extended Part" sourcing fees.

### 2. Digital & Processing Stage
* **Microcontroller:** **STM32G431CBT6** (ARM Cortex-M4 running at high clock speed).
* **Sampling Strategy:** High-frequency, synchronized dual-channel ADC sampling to maintain phase coherence between channels.
* **Pin Configuration Note:** Dedicated hardware reset is bound strictly to the **NRST** pin (no shared GPIO mapping on this line) to guarantee system stability during power-up sequencing.

---

## 📊 Performance & Forensic Analysis

The system underwent rigorous tracking validation to benchmark the angular calculation against true physical sound sources. 

* **Calculated Precision:** The spatial tracking algorithm achieved a highly robust **Mean Absolute Error (MAE) of $9.8^\circ$**. 
* **Error Sources:** Forensic evaluation of the error bounds indicated slight phase mismatches in the analog tolerances of the dual MCP6004 paths and high-frequency acoustic reflections, which can be mitigated via digital calibration matrices in future iterations.

---

## 📁 Repository Structure

```text
├── hardware/           # KiCad schematics, PCB layout files, and Gerber outputs
├── firmware/           # STM32CubeIDE project files, ADC drivers, and DSP source code
├── analysis/           # Python/MATLAB scripts used for the MAE forensic evaluation
