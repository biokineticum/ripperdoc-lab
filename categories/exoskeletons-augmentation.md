# Exoskeletons & augmentation

Open-source powered exoskeletons, prosthetic hands and robotic legs: actuators, controllers and gait code you can read, build and extend.

> Specs below were read from each project's own README / docs on **2026-12-19**. "Last push" is the date of the latest push to the default branch as reported by the GitHub API. Difficulty is an **editorial estimate**. Back to the [main index](../README.md).

## 1. OpenExo — [naubiomech/OpenExo](https://github.com/naubiomech/OpenExo)

- **Hardware:** Two microcontrollers — a **Teensy 4.1** and an **Arduino Nano 33 BLE** (per the build guide).
- **What it does:** Open-source code base to control wearable robots (exoskeletons), with documentation on a [read-the-docs site](https://theopenexo.readthedocs.io/en/latest/index.html), a hardware [wiki](https://wiki.theopenexo.org) and video walkthroughs.
- **Build notes:** Arduino IDE 1.8.19 + Teensyduino, install the Nano 33 BLE core and required libraries, set the board version in `Config.h`, upload to the Teensy first and then the Nano (the Nano build takes much longer).
- **License:** GitHub shows "other" — check the repo · **Last push:** 2026-12-15 · **Difficulty:** Advanced (actuators, firmware and a mechanical build).

## 2. Open-Source Leg — [neurobionics/opensourceleg](https://github.com/neurobionics/opensourceleg)

- **Hardware / software:** Python SDK (version 3.3.0 and up requires Python 3.11+) with interfaces for actuators and sensors. The README lists the SRI load cell as a supported sensor, and Dephy ActPack (hardware-tested) and TMotor (partial) actuators, plus Moteus support via optional extras. The [Open-Source Leg](https://opensourceleg.org/) project is the origin of the library.
- **What it does:** An SDK for developing and testing control algorithms on robotic hardware used in lower-limb prostheses.
- **Build notes:** `pip install opensourceleg`, with hardware-specific extras (e.g. `opensourceleg[dephy]`). This repo is the **software** layer; the mechanical and electrical design are documented on the project site.
- **License:** LGPL-2.1 · **Last push:** 2026-09-16 · **Difficulty:** Advanced.

## 3. Lower-limb exoskeleton — [Malaphor/exo-legs](https://github.com/Malaphor/exo-legs)

- **Hardware:** Teensy 4 MCU; three ODrive v3.6 24 V controllers on a CAN bus (SN65HVD230 transceiver, 1 Mbps); 6 active joints (hip, knee, ankle per leg), each with a GARTT ML5210 brushless motor and a size-17 120:1 strain-wave gear (up to 35 Nm nominal torque); AS5047P encoder, NTC 3950 thermistor and a 3-turn potentiometer per joint for homing; generic PSU.
- **What it does:** A low-cost lower-limb exoskeleton from 3D-printed and off-the-shelf parts. The Teensy plays back a 50-point gait table (from Winter 1987) through the ODrives and streams data to a GUI.
- **Build notes:** Documentation, CAD and print-ready STL folders are included; needs the ODriveTeensyCAN and FlexCAN_T4 libraries. The README has a TODO list — treat it as a platform to start from, not a finished product. The strain-wave gear is the most expensive part.
- **License:** none declared · **Last push:** 2022-12-11 · **Difficulty:** Advanced (high-power actuators, CAN, mechanical build).

## 4. ExoHand — [hvlife-dev/ExoHand](https://github.com/hvlife-dev/ExoHand)

- **Hardware (parts list in the README):** Blue Pill board, 12 V 775 DC motor, MG996R servo, BTS7960-based H-bridge, 10 kΩ potentiometer, 4×4 flexible membrane keypad, 2S 3 Ah LiPo, aluminium angle, elbow rack gears, a cotton glove, printed parts (PLA).
- **What it does:** Prototype elbow-and-hand exoskeleton aimed at rehabilitation after injuries; controlled by a palm button or pre-programmed movement sequences, with speed set by a potentiometer.
- **Build notes:** A video and an electronic schematic are in the README. It is a one-person prototype — useful as a small, cheap entry point.
- **License:** GPL-3.0 · **Last push:** 2021-05-09 · **Difficulty:** Intermediate.

## 5. HACKberry hand (Moddable) — [Moddable-OpenSource/hackberry-hand](https://github.com/Moddable-OpenSource/hackberry-hand)

- **Hardware:** Application for the open HACKberry bionic hand; the documented device target is the Moddable Two (`mcconfig -d -m -p esp32/moddable_two`), an ESP32-based board. Assembly instructions are in the `assembly` folder. See also the original [HACKberry project](https://www.exiii-hackberry.com/).
- **What it does:** JavaScript application (Moddable SDK) for the hand; it can also run in the Moddable simulator, so you can test without hardware.
- **Build notes:** Install the Moddable SDK with the ESP32 setup, clone the repo, connect the device with a micro-USB cable and install with `mcconfig`.
- **License:** none declared · **Last push:** 2023-01-31 · **Difficulty:** Intermediate–Advanced.

## 6. TAKTO ONE — [molanocortes/takto-one](https://github.com/molanocortes/takto-one)

- **Hardware:** **Teensy 4.1** controller, 12 × **AS5600** magnetic joint encoders (3 per long finger: MCP abduction/flexion, PIP flexion), 2 × **BNO085** IMUs (hand and forearm), **MyoWare 2.0** EMG input, two custom KiCad PCBs, 71 3D-printed parts (PETG/PLA), and **Dynamixel XC330** servos over Dynamixel Protocol 2.0 via a 74HC241 half-duplex interface (ten forearm spool bays).
- **What it does:** A tendon-driven open-source hand exoskeleton that reads twelve finger joints and drives fingers through elastic tendons without needing a PC, paired with a browser 3D live twin and operator console ([takto.one](https://takto.one)) plus phone/AR prototypes.
- **Build notes:** Buildable in two configurations from the same repo: sensing-only **TAKTO Lite** (EUR 164.48 priced parts) or actuated **TAKTO ONE** (EUR 1,222.25 for 8 servos, plus USD 170.73 for both PCBs via JLCPCB). Prototype status as documented: all 12 encoders and 4 long-finger tendon drives are built; two servos are fitted and tested; force rendering and thumb assembly are not yet completed. Verified 2026-12-21.
- **License:** Apache-2.0 (software) / CERN-OHL-S-2.0 (hardware) / CC-BY-4.0 (docs) · **Last push:** 2026-10-21 · **Difficulty:** Advanced (multi-part mechanical assembly, custom PCBs, tendon routing).

## On the radar

- [Open Bionics on GitHub](https://github.com/Open-Bionics) — repositories for the Ada and Brunel robotic hands, such as [Brunel](https://github.com/Open-Bionics/Brunel) ("Design files relating to the Brunel Robotic Hand"), [Almond_PCB](https://github.com/Open-Bionics/Almond_PCB) and [MyoLink](https://github.com/Open-Bionics/MyoLink) ("An open source API for communicating with Open Bionics MyoPods, Hero RGD & Hero PRO"). Most hardware repos date from 2016–2018, so treat them as legacy reference designs.
