# Sensory, haptics & biohacking

Adding new senses without surgery: belts that buzz north, wearables that turn distance into vibration, and open platforms for building haptic devices. Several of these are older hobby designs, marked as such — their value is that they are simple, complete and still buildable.

> Specs below were read from each project's own README / docs on **2026-12-19**. "Last push" is the date of the latest push to the default branch as reported by the GitHub API. Difficulty is an **editorial estimate**. Back to the [main index](../README.md).

## 1. SenseShift — [senseshift/senseshift-firmware](https://github.com/senseshift/senseshift-firmware)

- **Hardware:** ESP32-WROOM-32 and ESP32-WROVER supported; ESP32-C3 / S3 in progress (status table in README). Supports PWM drivers and battery controllers listed in the repo.
- **What it does:** Firmware for DIY haptic devices — vests, gloves and more. Works with bHaptics (Bluetooth LE) and OpenGloves (serial / Bluetooth serial) protocols.
- **Build notes:** Follow the [build guides](https://senseshift.github.io/guides/getting-started); hardware schematics are in [senseshift-hardware](https://github.com/senseshift/senseshift-hardware).
- **License:** GPL-3.0 · **Last push:** 2025-10-27 · **Difficulty:** Intermediate.

## 2. VibraForge — [huangbj16/VibraForge](https://github.com/huangbj16/VibraForge)

- **Hardware:** Daisy-chained vibration units (LRA / VCA actuators) driven wirelessly over BLE through an **ESP32** control unit. Pipeline: authoring tool (GUI / Unity / Python) → Python BLE server → ESP32 control unit → vibration units.
- **What it does:** Open-source toolkit for spatialised vibrotactile feedback arrays.
- **Build notes:** The repo has PCB files (EasyEDA / Altium / Gerber), 3D-printable enclosures and a [manufacturing guide](https://github.com/huangbj16/VibraForge/blob/main/manufacturing.md) with a full BOM and JLCPCB ordering steps. The control unit uses Arduino firmware; the vibration units use MPLAB X.
- **License:** MIT · **Last push:** 2026-12-10 · **Difficulty:** Advanced (custom PCBs and two firmware toolchains).

## 3. Compass Belt — [kylecorry31/compass-belt](https://github.com/kylecorry31/compass-belt)

- **Hardware:** Arduino Nano, MPU-9250 (used as magnetometer), 8 coin vibration motors, button + 10 kΩ resistor, belt, battery pack.
- **What it does:** A belt that vibrates toward North — a magnetic sense for the waist.
- **Build notes:** Short materials list: Nano, sensor, motors, soldering and hot glue. **The repository is archived** (read-only, last push 2021-09-19) — fork it if you want to extend it.
- **License:** MIT · **Difficulty:** Beginner–Intermediate.

## 4. northbelt — [dps/northbelt](https://github.com/dps/northbelt)

- **Hardware (prototype):** Pololu A-Star 32U4 Mini ULV, LSM303D compass / accelerometer breakout, LiPoly charger and 3.7 V 500 mAh LiPo, **16** vibrating mini-motor discs with motor boards.
- **What it does:** Arduino code for a belt where the motor closest to magnetic north buzzes as you move.
- **Build notes:** Legacy 2014 build, but the README lists the exact prototype parts and the motor-driver approach. Use it as a design reference.
- **License:** none declared · **Last push:** 2014-09-18 · **Difficulty:** Intermediate.

## 5. Dolphinator — [muchaste/Dolphinator](https://github.com/muchaste/Dolphinator)

- **Hardware:** Arduino Uno Rev. 3, HC-SR04 ultrasonic sensor, Grove vibration motor, red LEDs, power bank, mounted on a bike helmet.
- **What it does:** A distance sense — ultrasonic range converted to vibration, built to teach echolocation. The README quotes the complete cost at around 35 bucks a piece, excluding some parts (see README).
- **Build notes:** A short parts list and a simple assembly; a good first sensory-augmentation project. Educational prototype, last push 2019-12-10.
- **License:** none declared · **Difficulty:** Beginner.

## On the radar

- [LucidVR/lucidgloves](https://github.com/LucidVR/lucidgloves) — Arduino / ESP32 based DIY VR haptic gloves (firmware and STLs for prototypes 3–4; the default firmware targets an Arduino Nano over serial, with Bluetooth serial on ESP32 boards; MIT; last push 2025-10-29).
- [AxelFougues/Lodestone-biomagnet-tools](https://github.com/AxelFougues/Lodestone-biomagnet-tools) — open-source (Apache-2.0) tools for people with **biomagnet implants**, with a DIY wiki. Implants are a medical procedure; this repo is listed for documentation only, not as encouragement.
