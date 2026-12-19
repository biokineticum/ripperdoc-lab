# DIY health & biometrics

Open hardware and firmware for measuring the body: ECG, PPG / SpO₂, HRV, temperature, motion. Skin-contact, hackable, and no black boxes.

> Specs below were read from each project's own README / docs on **2026-12-19**. "Last push" is the date of the latest push to the default branch as reported by the GitHub API. Difficulty is an **editorial estimate**. Back to the [main index](../README.md).

## 1. imu_dareczin — [biokineticum/imu_dareczin](https://github.com/biokineticum/imu_dareczin) *(maintainer's own build)*

- **Hardware:** Seeed Studio XIAO ESP32-C3, DFRobot Fermion H3LIS200DL accelerometer (SEN0405) over SPI, optional 3.7 V LiPo (e.g. 150 mAh) with a dedicated low-current charger (e.g. DFRobot DFR0668).
- **What it does:** DIY high-g wireless IMU blueprint (±200 g) for strike / impact detection, small enough for a fist-worn sensor. Firmware starts a Wi-Fi AP and UDP-broadcasts samples at 1000 Hz; a Python **PySide6** dashboard plots and logs them to CSV (an Android companion APK is included).
- **Build notes:** Solder, do not jumper — the README warns that loose jumpers are unreliable for 1000 Hz SPI. Wiring: SCL→D8, SDO→D9, SDA→D10, CS→D7, plus 3V3 and GND. Flash from the Arduino IDE (XIAO_ESP32C3 board, DFRobot_LIS library), then `pip install PySide6 matplotlib` and `python main.py`. **LiPo safety:** don't charge a small cell from the XIAO's built-in ~380 mA charger.
- **License:** none declared · **Last push:** 2026-11-06 · **Difficulty:** Intermediate.

## 2. HealthyPi 5 — [Protocentral/protocentral_healthypi_5](https://github.com/Protocentral/protocentral_healthypi_5)

- **Hardware:** RP2040 main MCU (16 MB flash) plus an ESP32-C3 co-processor for BLE / Wi-Fi; 40-pin Raspberry Pi HAT connector; microSD logging; Li-Ion with USB charging; 75.5 × 56 × 17 mm. Front ends: MAX30001 (ECG and respiration), TI AFE4400 (PPG / SpO₂), MAX30205 (body temperature).
- **What it does:** An open-source vital-signs board: ECG, respiration, PPG, SpO₂ and temperature streamed over USB, BLE or Wi-Fi to the OpenView app, or logged to microSD.
- **Build notes:** Hardware is CERN-OHL-P v2 and software MIT (README says OSHWA-certified, IN000046). The matching [Arduino firmware](https://github.com/Protocentral/protocentral_healthypi_5_firmware) targets the RP2040 and is packaged as an Arduino library (MIT); the ESP32-C3 firmware must match its version.
- **Last push:** 2026-07-25 · **Difficulty:** Beginner–Intermediate (the board can be bought assembled; firmware flashing is the work).

## 3. HealthyPi Move — [Protocentral/healthypi-move-fw](https://github.com/Protocentral/healthypi-move-fw)

- **Hardware** (per README / build target): nRF5340 (`healthypi_move_nrf5340_cpuapp`); drivers for MAX30001, MAX32664C/D and BMI323 sensors; touch display with an LVGL UI.
- **What it does:** Firmware for a wrist-worn open-hardware vital-signs device: ECG, PPG, SpO₂, heart rate, HRV, respiration rate, body temperature and GSR (stress / EDA), BLE GATT streaming, signed OTA firmware updates (MCUboot) and phone sync over MCUmgr.
- **Build notes:** Zephyr RTOS on the **nRF Connect SDK** (VS Code extension). DFU images must be signed with the published keys. License field on GitHub is "other" — read the repo's license files before reuse.
- **Last push:** 2026-11-24 · **Difficulty:** Advanced (Zephyr / nRF Connect SDK).

## 4. Bangle.js — [espruino/BangleApps](https://github.com/espruino/BangleApps)

- **Hardware** (from the [Bangle.js 2 page](https://www.espruino.com/Bangle.js2)): Nordic 64 MHz nRF52840 (Cortex-M4, BLE), 1.3" 176×176 always-on LCD, GPS/Glonass (AT6558), heart-rate monitor (Vcare VC31), Kionix KX022 accelerometer, compass, barometer, 175 mAh battery.
- **What it does:** The app loader and app collection for the open, JavaScript-programmable Bangle.js smartwatch — hackable health, GPS and sensor apps.
- **Build notes:** Run the [app loader](https://banglejs.com/apps) in a Web Bluetooth browser, or write your own app by following [Building your first Bangle.js application](https://www.espruino.com/Bangle.js+First+App). All code in the repo is MIT.
- **Last push:** 2026-12-18 · **Difficulty:** Beginner (JavaScript, no soldering).

## 5. OpenEarable 2 — [OpenEarable/open-earable-2](https://github.com/OpenEarable/open-earable-2)

- **Hardware:** nRF5340 (build target `openearable_v2/nrf5340/cpuapp`), BMX160 IMU (its test script reads accelerometer and gyroscope samples over I²C), microSD slot, J-Link SWD pads for flashing. The project describes itself as a fully open-source platform for ear-based sensing with true wireless audio and a broad sensor array — see [openearable.com](https://openearable.com/) for the sensor list.
- **What it does:** Firmware for an open earable for research and development: raw sensor data over Bluetooth, sensor fusion, audio.
- **Build notes:** nRF Connect SDK v3.4.1 with the matching toolchain; the README includes a main-board test script and per-core hex files for flashing. License field on GitHub is "other" — check the repo.
- **Last push:** 2026-12-01 · **Difficulty:** Advanced.

## On the radar

- [sparkfun/SparkFun_MAX3010x_Sensor_Library](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library) — Arduino library for the MAX30105 particle sensor and MAX30102 pulse-oximeter, a common starting point for DIY heart-rate / SpO₂ builds (last push 2024-08-14).
