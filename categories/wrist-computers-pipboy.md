# Wrist computers & Pip-Boy builds

Wearable terminals you build yourself: Fallout-style Pip-Boys on Raspberry Pi, and open-source smartwatches on ESP32. Wrist-worn, hackable, and nothing like a flagship smartwatch.

> Specs below were read from each project's own README / docs on **2026-12-19**. "Last push" is the date of the latest push to the default branch as reported by the GitHub API. Difficulty is an **editorial estimate**. Back to the [main index](../README.md).

## 1. PiBoy — [SirLefti/piboy](https://github.com/SirLefti/piboy)

- **Hardware:** Raspberry Pi (full-size 40-pin board recommended), Waveshare 3.5" SPI display (or compatible), KY-040 rotary encoder, 6 micro push buttons, proto board. Optional modules: BME280 environment sensor, NEO-6M GPS, DS3231 RTC, ADS1115 ADC; audio via PAM8403 amp + 2 mini speakers; battery via MT3608 boost, TP4056 charger and an 18650 cell.
- **What it does:** Python Pip-Boy UI with File Manager, System, Environment (temperature / pressure / humidity), Radio (music player), Clock, Map and Debug apps.
- **Build notes:** The README lists three case prototypes with a component-support matrix, so you can skip modules (apps depending on them just won't work). Wiring is done on a 14×9-hole proto board.
- **License:** MIT · **Last push:** 2026-10-04 · **Difficulty:** Intermediate (soldering, wiring a small sensor bus, 3D-printed case).

## 2. PipBoy-Pi5 — [SurvivorGrim/PipBoy-Pi5](https://github.com/SurvivorGrim/PipBoy-Pi5)

- **Hardware:** Raspberry Pi 5 with heatsinks, 3.5" 480×320 TFT resistive touchscreen, printed Pip-Boy 3000 Mk IV housing (model on Thingiverse), rotary encoder, 10-position rotary switch (first 5 used), neodymium disc magnets, USB mini speaker, Anker 5,000 mAh power bank (see the README's *Power* section).
- **What it does:** A wearable Fallout 4-style Pip-Boy 3000 Mk IV with STAT / INV / DATA / MAP / RADIO tabs, a real OpenStreetMap-based map, radio stations, holotapes, and live Pi readouts (CPU temperature drives the "RAD" stat).
- **Build notes:** The README has a full parts list, a software setup walkthrough, an upgrade path from the author's 2024 build, optional screen-speed / cooling / battery tweaks, and an assembly section. Credits the original [ZapWizard pypboy](https://github.com/zapwizard/pypboy) and the Adafruit Pip-Boy 3000 guide it was adapted from. The Pi 5 can run hot in a closed case — the README discusses this.
- **License:** none declared in the repo · **Last push:** 2026-12-19 · **Difficulty:** Intermediate (mostly assembly and Linux setup; 3D-printed case required).

## 3. Pip-OS — [RobCo-Industries/Pip-OS](https://github.com/RobCo-Industries/Pip-OS)

- **Hardware:** Raspberry Pi Zero, Zero W, Pi 1, Pi 2 and Pi 3 (one 32-bit image for all). Intended controls: list knob, submenu wheel, tuner, volume wheel, mode selector, flashlight and power buttons.
- **What it does:** A **bare-metal kernel** for a wearable Pip-Boy: boot sequence, ROM check, and running a ROM or "holotape" in user mode behind the MMU. Ships a ROM SDK (`libpip.a`, link scripts, `pipos-app.mk`).
- **Build notes:** `git clone --recurse-submodules`, then `make CI=1` produces `build/pipos.img`; `make run BOARD=raspi2b` boots it in QEMU. **Status is experimental:** per the README, tests run in QEMU and real hardware has had one run on a Pi Zero W; the SPI panel, controls, sound and sensors are not yet working on real hardware.
- **License:** MIT · **Last push:** 2026-12-09 · **Difficulty:** Advanced (OS-level C, QEMU, cross-toolchain).

## 4. Watchy — [sqfmi/Watchy](https://github.com/sqfmi/Watchy)

- **Hardware** (from the [Watchy hardware page](https://watchy.sqfmi.com/docs/hardware)): ESP32-PICO-D4 on v1–v2 boards and ESP32-S3 on v3; 1.54" e-paper display (GDEH0154D67 / GDEY0154D67 on v3); BMA423 3-axis accelerometer; 200 mAh 3.7 V LiPo.
- **What it does:** A fully open-source e-paper smartwatch programmed from the Arduino IDE; the repo holds the library, examples and extras.
- **Build notes:** Follow the official [getting-started guide](https://watchy.sqfmi.com/docs/getting-started). You can buy the assembled board; the design stays open and hackable.
- **License:** MIT · **Last push:** 2025-08-19 · **Difficulty:** Beginner–Intermediate.

## 5. Open-Smartwatch OS — [Open-Smartwatch/open-smartwatch-os](https://github.com/Open-Smartwatch/open-smartwatch-os)

- **Hardware:** ESP32-based — the `platformio.ini` defines environments for an ESP32 `pico32` board and an `esp32-s3-devkitc-1` board. Hardware schematics live in the same repo (binary files via git-lfs).
- **What it does:** The Open-Smartwatch operating system: apps, a CLI over serial (`pio device monitor`), optional Lua scripting (LIGHT_EDITION_DEV_LUA) and example apps in `src/apps/examples`.
- **Build notes:** Install PlatformIO and **git-lfs**, clone with `--recurse-submodules`, copy `include/config.h.example` to `include/config.h`, then `pio run -t upload`. Docs: [open-smartwatch.github.io](https://open-smartwatch.github.io/). `master` is stable, `develop` is beta.
- **License:** GPL-3.0 · **Last push:** 2026-09-27 · **Difficulty:** Intermediate.

## 6. ZSWatch — [ZSWatch/ZSWatch](https://github.com/ZSWatch/ZSWatch)

- **Hardware:** **nRF5340** BLE SoC (u-blox NORA-B10, 128 MHz dual-core, 512 KB RAM, 1 MB Flash), 240 × 240 round IPS TFT LCD with capacitive touch, Bosch BMI270 IMU, Bosch BMP581 pressure sensor, ST LIS2MDLTR magnetometer, Macronix MX25U51245GZ4I00 64 MB external flash, Broadcom APDS-9306-065 light sensor, Micro Crystal RV-8263-C8 RTC, Knowles SPK0641HT4H-1 I2S microphone, and Nordic nPM1300 PMIC.
- **What it does:** An open-source smartwatch built from scratch (both hardware and software) on **Zephyr RTOS**, with custom KiCad PCBs ([Watch-HW](https://github.com/ZSWatch/Watch-HW), [Watch-DevKit-HW](https://github.com/ZSWatch/Watch-DevKit-HW)), 3D-printable/CNC enclosures, and an optional WatchDK development kit ($99) using the same nRF5340 and sensors.
- **Build notes:** Full toolchain, flashing, app development, and PCB documentation live at [zswatch.dev](https://zswatch.dev/). An HR & audio Extension PCB is under active development (WIP). Verified 2026-12-21.
- **License:** GPL-3.0 · **Last push:** 2026-11-26 · **Difficulty:** Advanced (custom SMD KiCad PCB and Zephyr RTOS toolchain; Intermediate if starting from WatchDK).

## On the radar

- [InfiniTimeOrg/InfiniTime](https://github.com/InfiniTimeOrg/InfiniTime) — "Firmware for Pinetime smartwatch written in C++ and based on FreeRTOS" (GPL-3.0, last push 2026-11-24). Not studied in detail yet.
