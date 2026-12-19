# Project entry template

Copy this file into the matching category file (or into a new file) and fill in every section.

**Rules**

- Write only what you have **read** on the project's repo or page. Unknown → write `not stated`.
- Every URL must be checked (`curl -sIL <url>` or `gh api repos/<owner>/<repo>`). Record the check date.
- Difficulty is **your own estimate** — say so.
- No mainstream flagship gadgets (Garmin, Apple Watch, Fitbit, ...).

---

## <Project name>

### Overview

- **What it is:** one or two sentences.
- **What it does:** the concrete function (e.g. "streams 8-channel EEG over USB").
- **Author / maintainer:** name or organisation.
- **License:** as shown on the repo (`none declared` if empty).
- **Status:** active / maintained / legacy / archived — plus the date of the last push you saw.

### Hardware / MCU stack

| Role | Part | Source (where you read it) |
| --- | --- | --- |
| MCU / SBC | e.g. ESP32-C3, RP2040, Raspberry Pi 5 | README / docs link |
| Sensors / AFE | e.g. ADS1299, MAX30001, BMI323 | |
| Actuators / output | e.g. coin vibration motors, brushless motor + ODrive | |
| Power | e.g. 3.7 V LiPo + dedicated charger | |
| Software stack | e.g. Arduino IDE, PlatformIO, Zephyr, Python | |

### BOM (bill of materials)

| Qty | Part | Notes / link |
| ---: | --- | --- |
| 1 | | |

### Build notes

1. Prerequisites (tools, SDKs, skills).
2. Fabrication / printing / soldering steps.
3. Flashing firmware.
4. First run / bring-up test.
5. Known pitfalls, safety warnings.

### Repo / schematic links

- Repository: <url>
- Schematics / PCB / CAD: <url>
- Docs / wiki / build guide: <url>
- Link check date: YYYY-MM-DD

### Difficulty

`Beginner` / `Intermediate` / `Advanced` — *editorial estimate*. One line on why (soldering, SMD, CAN bus, SDK setup, ...).

### Cyberpunk readiness notes

- **Body proximity:** worn on skin / in ear / on limbs / none.
- **Openness:** hardware, firmware, data formats — what is actually open?
- **Hackability:** how easily can you modify or extend it?
- **Risks:** safety, privacy, regulatory.
- **Next step:** what you would build or test next.
