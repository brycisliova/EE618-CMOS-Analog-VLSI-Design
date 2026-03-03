# EE 618: CMOS Analog VLSI Design — Course Project 2

## Layout Design & Post-Layout (PEX) Verification of a Two-Stage OTA

This repository hosts the complete documentation for **Course Project 2** of the graduate-level course **EE 618 – CMOS Analog VLSI Design** at IIT Bombay.

---

## 📄 Repository Contents

| File | Description |
|------|-------------|
| `EE618_22B3922_CP2_REPORT (1).pdf` | Comprehensive PDF report covering the full physical layout, parasitic extraction (PEX), and post-layout verification of a two-stage NMOS-input differential OTA with RC frequency compensation |
| `CP2.pdf` | Supplementary project document |

---

## 🔬 Project Summary

Building upon the schematic-level design completed in Course Project 1, this project tackles the **physical implementation** side of a fully differential-input, single-ended-output Operational Transconductance Amplifier (OTA). The amplifier employs a **Miller RC compensation** strategy across two gain stages and is realized in a standard CMOS process at **1.2 V supply**.

### Key activities carried out:

- Full-custom layout of the OTA in Cadence Virtuoso
- Application of **common-centroid** and **interdigitated** matching techniques for critical device pairs
- Design Rule Check (**DRC**) — clean pass
- Layout vs. Schematic (**LVS**) — verified match
- Parasitic extraction (**PEX**) using Quantus QRC
- Exhaustive post-layout simulations comparing PEX netlist against the original schematic

---

## 🎯 Target Specifications

| Parameter | Requirement |
|-----------|-------------|
| DC Gain | ≥ 50 dB |
| Unity-Gain Bandwidth (UGB) | ≥ 100 MHz |
| Output Swing | ≈ 0.6 V_pp (±10 mV tolerance) |
| Slew Rate | ≥ 100 V/µs |
| Phase Margin | 60° – 75° |
| Total Power | ≤ 0.3 mW |
| Supply Voltage (V_DD) | 1.2 V |
| Load Capacitance (C_L) | 1 pF |

---

## 🖼️ Simulation & Verification Highlights

The report includes detailed figures and waveforms covering:

- ✅ DRC & LVS clean verification screenshots
- 📐 Final OTA layout with annotated dimensions
- 📊 PEX extraction summary and parasitic statistics
- 🔁 **DC Operating Point** — side-by-side schematic vs. PEX comparison
- 📈 **Stability Analysis** — open-loop Bode magnitude & phase plots, phase margin extraction
- 📉 **AC Response** — differential-mode gain, common-mode gain, and CMRR curves
- ⏱️ **Transient Analysis** — sinusoidal tracking, large-signal step response, and slew-rate measurement
- 🔊 **Noise Performance** — input-referred noise power spectral density

All results are benchmarked against the pre-layout schematic to quantify the impact of parasitics.

---

## 🔗 Related Work

The schematic-level design, hand calculations, and multi-corner (TT / FF / SS) simulation results from **Course Project 1** serve as the foundation for this layout work.

---

## 📝 Course Information

| Detail | Info |
|--------|------|
| **Course** | EE 618 — CMOS Analog VLSI Design |
| **Institute** | IIT Bombay |
| **Instructor** | Prof. Rajesh Zele |
| **Roll Number** | 22B3922 |

---

> *This repository is part of academic coursework and is intended for educational reference.*