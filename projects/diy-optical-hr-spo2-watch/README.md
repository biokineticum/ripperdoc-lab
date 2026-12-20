# DIY Optical HR + SpO₂ Watch — Project Plan

> *A wrist computer that reads your blood through light — and hands you the raw signal, not a black-box number.*

**Status:** planning / parts ordered (2026-12-20) · **Type:** in-house build · **License:** MIT (code + CAD in this repo)

> ⚠️ **Not a medical device.** SpO₂ here is for experiments and biohacking only. Do not use it for any health decision.

---

## 1. Goal & v1 scope

| Item | Decision |
| --- | --- |
| Product | DIY watch: HR + SpO₂ + raw Red/IR PPG stream over BLE and USB |
| Budget | ≤ 200 PLN including shipping, all electronics from one store (Kamami.pl) |
| Data | No cloud — 100% local CSV on PC or phone |
| Priority | Full access to the raw AC/DC signal matters more than the accuracy of any ready-made algorithm |
| Repository | Code and CAD in [`biokineticum/ripperdoc-lab`](https://github.com/biokineticum/ripperdoc-lab) (MIT) |
| Disclaimer | Not a medical device; SpO₂ is for experimentation and biohacking |

## 2. Inspired by — cited open-source repositories

URLs and licenses verified via the GitHub API on 2026-12-20.

| # | Repository | License | Area | What we take from it |
| :-: | --- | --- | --- | --- |
| 1 | [biokineticum/imu_dareczin](https://github.com/biokineticum/imu_dareczin) | no license file | Own baseline | XIAO ESP32-C3 + LiPo platform, CSV logger & PySide6 dashboard (`data_logger.py`, `udp_receiver.py`), warning against charging a small LiPo from the XIAO's built-in 380 mA charger. *Note: imu_dareczin uses an H3LIS200DL over SPI + Wi-Fi UDP, not I2C.* |
| 2 | [biokineticum/ripperdoc-lab](https://github.com/biokineticum/ripperdoc-lab) | MIT | Home | Code, CAD and logs for this build |
| 3 | [Open-Smartwatch/3d-files](https://github.com/Open-Smartwatch/3d-files) | GPL-3.0 | Enclosure | Round 20 mm-strap case layout, STL + `.blend` (`case-light-round-1.6mm-pcb-20mm-straps`), PCB-to-LiPo spacing |
| 4 | [Open-Smartwatch/open-smartwatch-os](https://github.com/Open-Smartwatch/open-smartwatch-os) | GPL-3.0 | Firmware | Modular PlatformIO ESP32 firmware architecture |
| 5 | [sqfmi/Watchy](https://github.com/sqfmi/Watchy) | MIT | Power | Deep-sleep pattern in `src/Watchy.cpp`: `esp_sleep_enable_ext0_wakeup` / `ext1`, `esp_deep_sleep_start()`, `RTC_DATA_ATTR` |
| 6 | [ZSWatch/ZSWatch](https://github.com/ZSWatch/ZSWatch) | GPL-3.0 | Optical reference | Advanced front end (MAX86141 + SFH 7016 + VEMD8082 + MAX32664 + BMI270) — shows what a plain MAX30102 lacks |
| 7 | [Protocentral/healthypi-move-hw](https://github.com/Protocentral/healthypi-move-hw) | MIT | Optical reference | Dual PPG (wrist + finger), SpO₂, 6-axis IMU, 300 mAh LiPo, `enclosure` directory; finger sensor as a reference for the wrist |
| 8 | [Protocentral/protocentral-pulse-express](https://github.com/Protocentral/protocentral-pulse-express) | MIT (per README) | Fallback B | MAX30102 + MAX32664D hardware HR/SpO₂ hub |
| 9 | [sparkfun/SparkFun_MAX3010x_Sensor_Library](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library) | beerware + Maxim + BSD | Driver | MAX30102 FIFO driver (`MAX30105.cpp`), `Example6_FIFO_Readings`, `Example7_Basic_Readings_Interrupts`, `Example8_SPO2` |
| 10 | [aromring/MAX30102_by_RF](https://github.com/aromring/MAX30102_by_RF) | no license file | Signal quality | `algorithm_by_RF`: Red↔IR Pearson correlation filter (`min_pearson_correlation = 0.8`), autocorrelation (`min_autocorrelation_ratio = 0.5`), raw-data logging mode. *Idea only — re-implemented from scratch.* |
| 11 | [millerlp/RD117_ARDUINO](https://github.com/millerlp/RD117_ARDUINO) | no license file | Classic SpO₂ | Fork of Maxim RD117 reference firmware (`algorithm.cpp`, `max30102.cpp`): classic R-ratio + SpO₂ lookup table (the original MaximIntegratedRefDesTeam repo returns 404) |
| 12 | [h2zero/NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) | Apache-2.0 | BLE stack | ESP32-C3 BLE (`NimBLE_Server` example: advertising, `updateConnParams`, notifications) |
| 13 | [JoshDumo/esp32-max30102-nimBLE-HR](https://github.com/JoshDumo/esp32-max30102-nimBLE-HR) | no license file | BLE GATT | Heart Rate Service table (`0x180D`, measurement `0x2A37`) |
| 14 | [JoshDumo/esp32-max30102-nimBLE-PLX](https://github.com/JoshDumo/esp32-max30102-nimBLE-PLX) | no license file | BLE GATT | Pulse Oximeter Service table (`0x1822`, `0x2A5E` spot-check, `0x2A5F` continuous) |

> **License note:** GPL-3.0 repos (Open-Smartwatch, ZSWatch) and repos without a license file are used strictly as **conceptual inspiration**: we read the solution, write our own implementation from scratch under MIT in `ripperdoc-lab`, and credit the source. No code is copied from them.

## 3. Hardware architecture & pinout

```mermaid
flowchart TD
    PPG["MAX30102<br/>Red 660 nm + IR 880 nm, FIFO"] -->|I2C + INT| MCU["XIAO ESP32-C3<br/>NimBLE + deep sleep"]
    IMU["MPU-6050 (optional)<br/>motion gating"] -.->|I2C| MCU
    MCU -->|I2C| OLED["OLED 0.96&quot;<br/>HR, SpO2, battery"]
    LIPO["LiPo 400 mAh<br/>via slide switch"] -->|BAT+ / BAT-| MCU
    MCU --> OUT["BLE + USB<br/>HRS 0x180D, PLX 0x1822, raw PPG"]
    OUT --> PC["PC / Phone<br/>CSV, PySide6 dashboard"]
```

| Signal | XIAO ESP32-C3 | Notes |
| --- | --- | --- |
| MAX30102 VIN / GND | 3V3 / GND | Kamami module runs on 3.3 V |
| MAX30102 SDA / SCL | D4 (GPIO6) / D5 (GPIO7) | Shared I2C bus, address `0x57` |
| MAX30102 INT | D3 (GPIO5) | Open drain: `INPUT_PULLUP`; FIFO interrupt |
| OLED SDA / SCL | D4 / D5 | Same bus, address `0x3C` |
| OLED VCC / GND | 3V3 / GND | — |
| MPU-6050 SDA / SCL | D4 / D5 | Optional; AD0 to GND → address `0x68` |
| MPU-6050 INT | D1 (GPIO3) | Optional; data-ready interrupt |
| Wake button | D2 (GPIO4) to GND | `INPUT_PULLUP`, wakes from deep sleep (GPIO0–5 capable) |
| LiPo | BAT+ / BAT− pads under the XIAO | Slide switch on the + lead; cell has a JST-RCY plug, so use a socket or solder |

**Avoid ESP32-C3 strapping pins:** GPIO2 / D0, GPIO8 / D8, GPIO9 / D9.
Firmware: Arduino + NimBLE-Arduino, MAX30102 sampled at 100 sps driven by INT, deep sleep between measurements following Watchy.

> ⚡ **LiPo charging warning:** the Seeed wiki lists 380 mA fast / 40 mA trickle charging for the XIAO ESP32-C3 — nearly **1C** for a 400 mAh cell, and far more for smaller ones. Following `imu_dareczin`, the 400 mAh Akyga LiPo (with PCM) is charged **externally with a ~50 mA charger** (already owned, excluded from the BOM).

## 4. Bill of materials — single-store order, Kamami.pl, 2026-12-20

One store = one shipping fee. Prices and stock read from the product pages on 2026-12-20; all items were in stock and this exact basket was ordered.

| # | Part (Kamami.pl) | Price (PLN) |
| :-: | --- | --: |
| 1 | [Seeed XIAO ESP32C3](https://kamami.pl/xiao/1181119-xiao-esp32c3-plytka-z-modulem-wifi-esp32-c3-5906623414901.html) | 28.66 |
| 2 | [MAX30102 heart rate & SpO₂ module](https://kamami.pl/czujniki-medyczne/580647-modul-z-ukladem-monitora-pracy-serca-max30102-5906623467419.html) | 20.14 |
| 3 | [modOLED096_I2C 0.96" 128×64 SSD1306 OLED](https://kamami.pl/wyswietlacze-oled-graficzne/234026-modoled096i2c-5906623441334.html) | 20.39 |
| 4 | [Akyga 3.7 V 400 mAh Li-Po (LP403035, PCM, JST-RCY)](https://kamami.pl/akumulatory/584860-akumulator-li-po-akyga-37v400mah-konektorgniazdo-25-jst-rcy-lp403035.html) | 17.24 |
| 5 | [modMPU6050_02 6DoF IMU (optional)](https://kamami.pl/czujniki-6dof-9dof-10dof/233799-modmpu605002-modul-6dof-z-ukladem-mpu6050-5906623441327.html) | 13.90 |
| 6 | [MSK-12C02 SMD slide switch](https://kamami.pl/en/slide-switches/584809-msk-12c02-2-position-smd-slide-switch-horizontal-5906623474981.html) | 2.16 |
| 7 | [TACT-65 tactile switch](https://kamami.pl/en/tact-switch/587389-tact-65-red.html) | 1.23 |
| 8 | [Flywoo ST0011 Kevlar strap 20×200 mm](https://kamami.pl/akcesoria-do-dronow/1209822-pasek-do-akumulatora-kevlar-20-200mm-flywoo-5902186347229.html) | 16.22 |
| 9 | [Black goldpin 1×40, 2.54 mm](https://kamami.pl/zlacza-goldpin/1207864-goldpin-czarny-1x40-szpil-prosty-do-druku-raster-254mm.html) | 1.89 |
| 10 | [M-M jumper wires 10 cm, 40 pcs](https://kamami.pl/przewody-m-m/584966-zestaw-40-szt-przewodow-m-m-w-roznych-kolorach-o-dlugosci-10-cm-5906623461745.html) | 5.92 |
| 11 | [Cynel Sn60Pb40 SW26 flux-cored solder 0.56 mm, 100 g](https://kamami.pl/cyna-olowiowa/549280-cyna-lc60-056mm-100g-5906623404933.html) *(consumable / workshop)* | 32.84 |
| | **Core watch parts (1–10)** | **127.75** (113.85 without IMU) |
| | + solder → **Kamami subtotal** | **160.59** |
| | + shipping, Automat GLS (InPost locker: 13.90) | 8.90 |
| | **Ordered total (gross)** | **169.49** |
| | + 3D print, black PLA / foam (outside store, estimate) | ~10 |

**Why Kamami:** the MAX30102 module costs 20.14 PLN there, while Botland only stocks DFRobot boards at 95.90 PLN (Fermion SEN0344) or 109.00 PLN (Gravity SEN0518) — ~76 PLN more for the sensor alone — and Botland's MPU-6050 was only available from 2027-01-08. Kamami's free shipping starts at 500 PLN, so it does not apply. The "20 mm strap" is really a Kevlar battery strap with a buckle (200 mm) — measure your wrist; Kamami does not sell regular watch straps. The external LiPo charger is already owned and was removed from the basket.

## 5. Optical wrist SpO₂ pitfalls & R-ratio calibration

| Problem | Mitigation |
| --- | --- |
| Light leaking from LED to photodiode without passing through skin | Matte-black optical baffle between LED and detector, ~0.5–1 mm window |
| Varying pressure, sensor lifting off the skin | Tight 20 mm strap, springy foam backing behind the module, sensor slightly convex toward the skin |
| Motion artifacts | IMU motion-gating (drop windows where acceleration variance exceeds a threshold) + Red↔IR Pearson / autocorrelation quality filter as in MAX30102_by_RF |
| Saturation or too weak a signal | Tune LED current and averaging in the MAX30102 registers; DC loop control |
| No trustworthy calibration | Log raw AC and DC for Red and IR, compute R ourselves, fit the curve against a fingertip oximeter |
| Cheap clone modules | Test for swapped Red/IR channels and miswiring, as described in the MAX30102_by_RF README |

**Engineering note:** the MAX30102 has **Red + IR only — no green LED**. On a fingertip that gives a strong signal; on the back of the wrist perfusion is much weaker, and consumer watches typically use green LEDs for HR. Wrist SpO₂ from Red/IR alone is therefore **experimental**. (This is our engineering conclusion, not a quote from any repo.)

$$R = \frac{AC_{\text{red}} / DC_{\text{red}}}{AC_{\text{IR}} / DC_{\text{IR}}}$$

$$\text{SpO}_2 \approx A - B \cdot R$$

A and B are fitted to our own logs. Without induced desaturation the calibration only covers ~94–100%, so lower values are not trusted.

## 6. Roadmap (v0.1 → v1.0)

1. **v0.1 — breadboard + raw finger PPG.** XIAO + MAX30102 + OLED on a breadboard, driver and FIFO per SparkFun_MAX3010x_Sensor_Library (Example6/7), Red/IR logged over USB to CSV.
   *Exit:* clean PPG waveform and HR matching a fingertip oximeter.
2. **v0.2 — BLE HRS + PLX + CSV stream.** NimBLE-Arduino (`NimBLE_Server`), services `0x180D`/`0x2A37` and `0x1822`/`0x2A5F` per the JoshDumo GATT tables, plus a custom characteristic for raw samples; CSV logger from imu_dareczin.
   *Exit:* data visible in a BLE app and a session recorded on the PC.
3. **v0.3 — 3D case with optical baffle.** Round 20 mm-strap case inspired by Open-Smartwatch/3d-files, black baffle and sensor window, Watchy-style deep sleep.
   *Exit:* wrist PPG with no crosstalk with the case closed.
4. **v1.0 — SpO₂ calibration + IMU gating.** Quality filter (Pearson, autocorrelation) re-implemented from the MAX30102_by_RF idea, MPU-6050 motion gating, R-curve fitted against a fingertip oximeter.
   *Exit:* report comparing resting HR and SpO₂, with error computed on our own sessions.

## 7. Open decisions for the next iteration

1. Display: 0.96" OLED (modOLED096_I2C, 20.39 PLN) or a round 1.28" GC9A01 TFT (not yet priced, fits a round case better).
2. IMU in v1 right away (13.90 PLN) or only after the first wrist logs.
3. Stay on XIAO ESP32-C3 as in imu_dareczin, or move to ESP32-S3 / C6.
4. Add a sensor with a green LED (MAX3010x family) for wrist HR — to be priced and checked for availability.
5. Charging: removable cell for the external charger, or a magnetic connector in the case.
6. Strap: Kevlar 20 × 200 mm from Kamami (16.22 PLN) or a proper watch strap bought separately with a second shipment.
