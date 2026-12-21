# EEG, EMG & BCI neurotech

Open biopotential hardware and software for reading signals from the brain, muscles and eyes. Note: everything here is **non-invasive**. No open implant-grade Neuralink-style system is listed — these are the accessible, hackable steps toward that world.

> Specs below were read from each project's own README / docs on **2026-12-19**. "Last push" is the date of the latest push to the default branch as reported by the GitHub API. Difficulty is an **editorial estimate**. Back to the [main index](../README.md).

## 1. OpenBCI GUI — [OpenBCI/OpenBCI_GUI](https://github.com/OpenBCI/OpenBCI_GUI)

- **Hardware supported:** OpenBCI **Cyton** (8-channel), **Cyton + Daisy** (16-channel) and **Ganglion** boards.
- **What it does:** Cross-platform (macOS / Windows / Linux) application to stream, visualise, filter and record data from OpenBCI boards; saves data for offline processing.
- **Build notes:** Software side of the OpenBCI ecosystem — pair it with a Cyton / Ganglion board, or the [Cyton Arduino libraries](https://github.com/OpenBCI/OpenBCI_Cyton_Library) for custom firmware. The 3D-printable [Ultracortex headset](https://github.com/OpenBCI/Ultracortex) is the open EEG headset design (last push 2022).
- **License:** MIT · **Last push:** 2026-04-10 · **Difficulty:** Beginner (software) to Intermediate (with hardware).

## 2. PiEEG-16 — [pieeg-club/PiEEG-16](https://github.com/pieeg-club/PiEEG-16)

- **Hardware:** Open-source Raspberry Pi shield with **two TI ADS1299** (24-bit, 8 channels each) = 16 inputs plus reference and bias; 250 SPS by default; for EEG, EMG and ECG; host is a Raspberry Pi 4 or 5; dry or wet Ag/AgCl electrodes on 2.54 mm headers.
- **What it does:** A 16-channel biosignal board on a Raspberry Pi, with a Python SDK (scripts for raw data and register settings); docs at [docs.pieeg.com](https://docs.pieeg.com/hardware/devices/pieeg-16/).
- **Build notes:** The README states clearly: *not a medical device* and **battery only** — run the Pi, shield and everything cabled to them from a 5 V power bank while electrodes are on a person.
- **License:** none declared · **Last push:** 2026-12-16 · **Difficulty:** Intermediate.

## 3. BioAmp EXG Pill — [upsidedownlabs/BioAmp-EXG-Pill](https://github.com/upsidedownlabs/BioAmp-EXG-Pill)

- **Hardware:** A small (2.54 × 1.00 cm) analog front-end board for ECG / EMG / EEG / EOG. Works with any **5 V microcontroller with an ADC**, such as Arduino Uno / Nano, or with an ADS1115.
- **What it does:** Cheapest entry point to biopotentials. Example sketches include fixed sampling, EMG / ECG / EEG band-pass filters, EMG envelope, LED bar graph, **servo control with EMG** and an EOG photo-capture machine over ESP32 BLE.
- **Build notes:** Circuit diagrams for basic, EMG, ECG and EEG setups are in the README; software is Arduino sketches. Companion tools: [Chords-Python](https://github.com/upsidedownlabs/Chords-Python) (record data from BioAmp hardware) and [Chords-Arduino-Firmware](https://github.com/upsidedownlabs/Chords-Arduino-Firmware).
- **License:** GitHub shows "other" — check the repo · **Last push:** 2024-08-23 · **Difficulty:** Beginner.

## 4. Cerelog ESP-EEG — [Cerelog-ESP-EEG/ESP-EEG](https://github.com/Cerelog-ESP-EEG/ESP-EEG)

- **Hardware (spec table in README):** TI ADS1299 (24-bit), 8 differential channels + active bias, 250 SPS default, **ESP32-WROOM-DA** processor, USB-C; Wi-Fi support is in beta.
- **What it does:** 8-channel EEG / EMG / ECG / BCI research board that works with a forked OpenBCI GUI and **Lab Streaming Layer (LSL)**, and with a custom BrainFlow instance.
- **Build notes:** Open firmware, software and schematics are on the repo; a 3D-printable case and a troubleshooting guide have their own repos. **License catch:** firmware is MIT but hardware design files are **CC-BY-NC-SA 4.0** (non-commercial reproduction only).
- **Last push:** 2026-12-03 · **Difficulty:** Intermediate.

## 5. neurband (sEMG wristband) — [jlcjak/neurband](https://github.com/jlcjak/neurband)

- **Hardware (spec table in README):** 8 bipolar surface-EMG channels, TI ADS1298 (24-bit, 4 kSPS acquisition), **nRF52832** with BLE 5, 24 dry gold electrodes on polyimide flex, protected 302030 LiPo, printed two-piece case (31 × 36 mm module).
- **What it does:** An open, minimal sEMG wristband with a Python pipeline that decodes scrolling gestures and typing from wrist EMG; includes KiCad, FreeCAD and Zephyr sources and a hardware-free synthetic data mode.
- **Build notes:** The README references rev C boards and a rev C2 housing as of Nov 2026, with an illustrated assembly guide; record with `host/neurband_ble.py`, then train / analyse with the `analysis` module. Early-stage personal project — expect to read the docs closely.
- **License:** none declared · **Last push:** 2026-12-01 · **Difficulty:** Advanced (flex PCB electrodes, SMD).

## 6. Meower (16-Channel WiFi EEG/BCI) — [nikki-uwu/Meower](https://github.com/nikki-uwu/Meower)

- **Hardware:** **ESP32-C3** (RISC-V, 160 MHz, 2.4 GHz WiFi) paired with **2× TI ADS1299** (24-bit, 8 channels each) in daisy-chain mode with synchronized master clock/reference, yielding **16 differential channels** at 250–4000 Hz (hardware PGA gain 1–24×). Draws ~400 mW at 250 Hz / ~470 mW at 4 kHz (8–10+ hours on a 1100 mAh LiPo).
- **What it does:** A wireless 16-channel biosignal acquisition board (EEG, ECG, EMG) that streams real-time 24-bit data over WiFi UDP with on-board DSP filtering (DC removal, mains notch, EQ) and includes manufacturing-ready PCB files plus active-electrode designs and test notes in `hardware/`.
- **Build notes:** Firmware builds with PlatformIO (`firmware/`). Configure WiFi via AP mode or USB serial (115200 baud). **Safety:** battery power only (never use USB-connected on the body), and note the author's README warning to double-check PCB order files (and leave `RB7` unpopulated). Verified 2026-12-21.
- **License:** Apache-2.0 · **Last push:** 2026-09-11 · **Difficulty:** Advanced (fine-pitch dual ADS1299 PCB assembly and analog safety discipline).

## On the radar

- [brainflow-dev/brainflow](https://github.com/brainflow-dev/brainflow) — "a library intended to obtain, parse and analyze EEG, EMG, ECG and other kinds of data from biosensors", with a uniform API across boards and MIT-licensed (last push 2026-12-10). The software glue behind many open neurotech setups.
