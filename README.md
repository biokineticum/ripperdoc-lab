# RIPPERDOC LAB

> *The future isn't arriving. It's already on your wrist, in your ear, and on your bench.*

**Ripperdoc Lab is a hobbyist repository.** It is a curated, hand-verified logbook of interesting **DIY and open-source projects** — and, more importantly, **how they are actually built** — for people who want to be ready for the cyberpunk era. That era is not a distant sci-fi setting. Parts of it are here now:

- **AI assistants** that already sit between us and our data, our health and our decisions.
- **Continuous health monitoring** — ECG, PPG, SpO₂, HRV, motion — moving from clinics to the skin.
- **DIY wearables** — wrist computers, smartwatches and earables that makers build and flash themselves.
- **Exoskeletons and powered prosthetics** — developing in labs and, increasingly, in open repos.
- **EEG, EMG and brain-computer interfaces** — from research-grade open boards to Neuralink-class ambitions.
- **Sensory augmentation** — belts that buzz north, wearables that give you a sense of distance.

The point is not to buy the future. The point is to **understand it, build it, and own it**.

## What belongs here

- Open-source / open-hardware projects with a **public repo, schematics, firmware or build guide** you can actually follow.
- **Hacker / maker builds**: Pip-Boy-style wrist computers, Arduino / ESP32 / Raspberry Pi / nRF / Teensy wearables, DIY biometric monitors, open exoskeletons and prosthetics, EEG / EMG / EOG / BCI rigs, haptic and sensory-substitution devices.
- Build logs that record **what hardware was really used** (MCU, sensors, actuators), what works, and what does not.
- Honest status notes — experimental, archived or legacy projects are welcome **if they are labeled as such**.

## What doesn't belong here

- **Mainstream flagship consumer gadgets** — Garmin, Apple Watch, Fitbit, Oura, Whoop and their kin. They are great products; they are just not what this lab is about.
- Closed, black-box devices with no way to see or modify the hardware or firmware.
- Marketing pages, hype and unverified claims. Every link here should be **checked**, and every hardware spec should come from the project's own page or repo.
- Medical claims. Nothing in this repo is medical advice, and none of the listed projects is endorsed as a medical device.

## Active in-house builds

- **[DIY optical HR + SpO₂ watch](projects/diy-optical-hr-spo2-watch/README.md)** — XIAO ESP32-C3 + MAX30102 wrist build streaming raw Red/IR PPG over BLE/USB; cited repos, pinout, ~170 PLN single-store BOM and v0.1 → v1.0 roadmap.

## Category index

| Category | Focus | Projects |
| --- | --- | :---: |
| [Wrist computers & Pip-Boy builds](categories/wrist-computers-pipboy.md) | Pip-Boy builds, open smartwatches, wrist terminals | 5 |
| [DIY health & biometrics](categories/diy-health-biometrics.md) | ECG / PPG / SpO₂ / HRV / IMU monitors, open biometric boards | 5 |
| [Exoskeletons & augmentation](categories/exoskeletons-augmentation.md) | Open exoskeletons, powered legs and prosthetic hands | 5 |
| [EEG, EMG & BCI neurotech](categories/eeg-bci-neurotech.md) | Open biopotential boards, EEG / EMG rigs, BCI software | 5 |
| [Sensory, haptics & biohacking](categories/sensory-haptics-biohacking.md) | Haptic compass belts, distance senses, DIY haptic platforms | 5 |

Each category also has a short **"On the radar"** section with extra verified pointers that are not counted in the table above.

## Safety first

This is a hobby lab, and some builds touch your body or move your limbs.

- **LiPo / Li-ion cells** next to skin need proper protection circuits and chargers sized for the cell.
- **Anything with electrodes** (EEG / EMG / ECG): run it from a battery, never while connected to mains-powered equipment. The PiEEG-16 project says exactly this in its own README.
- **Exoskeletons and actuators** can hurt you. Prototype on a bench or a mannequin first.
- **Implants** (magnets, chips) are real medical procedures — talk to a licensed professional. This repo only links to tooling and documentation.
- None of this is a medical device.

## How we log builds

1. Copy [`templates/project-entry.md`](templates/project-entry.md).
2. Fill in every section: Overview, Hardware / MCU stack, BOM, Build notes, Repo / schematic links, Difficulty, Cyberpunk readiness notes.
3. **Only write specs you have read** on the project's repo or page. If something is unclear, write "not stated" rather than guessing.
4. Check every URL (`curl -sIL <url>` or `gh api repos/<owner>/<repo>`) and note the date you checked.
5. Add the entry to the matching file in [`categories/`](categories/) and send a pull request (or just commit it if you own the repo).

Difficulty ratings are **editorial estimates**, not statements from the original authors.

## Repository layout

```text
ripperdoc-lab/
├── README.md
├── LICENSE
├── projects/
│   └── diy-optical-hr-spo2-watch/README.md
├── templates/
│   └── project-entry.md
└── categories/
    ├── wrist-computers-pipboy.md
    ├── diy-health-biometrics.md
    ├── exoskeletons-augmentation.md
    ├── eeg-bci-neurotech.md
    └── sensory-haptics-biohacking.md
```

## Own builds

One project from the maintainer's own bench is listed in the biometrics category: [`imu_dareczin`](https://github.com/biokineticum/imu_dareczin), a DIY ±200 g wireless IMU blueprint built from a XIAO ESP32-C3 and an H3LIS200DL accelerometer.

## License

The text in this repository is released under the [MIT License](LICENSE). Every linked project keeps its own license — check the project page before reusing its code or hardware files.

*Maintained by Dariusz Mosler / [Biokineticum](https://github.com/biokineticum). Link and spec status last checked on 2026-12-19.*
