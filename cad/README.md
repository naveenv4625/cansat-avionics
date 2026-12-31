# CAD

Mechanical design of the CanSat, made in SolidWorks.

**Status:** work in progress, first draft (2026-12-27)

## Contents

| File | What it is |
|---|---|
| `CanSat_full.SLDASM` | Full assembly: the sled with all electronics inside the can |
| `sled_assembly.SLDASM` | The sled with the electronics mounted on it |
| `sled.SLDPRT` | Electronics sled: a plate that slides into the can's rails, with the Feather side and the sensor side |
| `sd_board.SLDPRT` | MicroSD breakout board+ (simplified model, drawn from the dimensions in Adafruit's open-source PCB files) |
| `stacked_feather+lora.SLDASM` | ESP32-S3 Feather and LoRa FeatherWing, joined with stacking headers |
| `11mm_M2_spacer.SLDPRT` | 11 mm spacer between the Feather and the LoRa wing at the USB end (2.4 mm hole for M2 screws) |
| `*.step.SLDPRT` (e.g. `Board_1.step.SLDPRT`, `10K_2.step.SLDPRT`) | Parts SolidWorks created when importing the Adafruit STEP models, one per board or component; the assemblies need them |
| `Cansat_shell.SLDPRT` | The can's shell: one-piece bottom and walls, with internal rails for the sled (first draft; top cap to come) |
| `12_pin_modified_stacking_header.SLDPRT`, `16_pin_modified_stacking_header.SLDPRT` | 12- and 16-pin Feather stacking headers (modified from KiCad models, see below) |
| `Male_header_12-pin.step`, `Male_header_16-pin.step` | Male headers on the LoRa wing (KiCad models) |
| `5323_Feather_ESP32-S3.step`, `3229_Radio_FeatherWing_(stand-in_for_3231_LoRa).step`, `3966_BMP388_QT.step`, `4517_LSM6DSOX-LIS3MDL_(stand-in_for_4438).step`, `3898_400mAh_LiPo.step`, `1739_Large_Piezo_Buzzer.step`, `805_Slide_Switch.step` | Part models from Adafruit's CAD library |

## Opening the files

- Open `CanSat_full.SLDASM` in SolidWorks to see everything together. Every file the assembly uses is in this folder (collected with Pack and Go); the Adafruit and KiCad models are linked as STEP files.
- SolidWorks files open only in the same version or newer. STEP exports for other CAD programs will go in `exports/`.

## Key dimensions

| | Value |
|---|---|
| Rocket body tube | BT-80, inside diameter 64.97 mm (2.558 in) |
| Can outside diameter | 63.0 mm (about 2 mm clearance) |
| Wall | 1.6 mm |
| Rails | Two pairs of ribs: 1.6 mm thick, 2.0 mm tall, 3.4 mm channel for a 3 mm sled plate |
| Feather-to-wing gap | About 11 mm (8.5 mm socket + 2.5 mm male-header spacer) |

Full requirements: [`docs/cansat-requirements.md`](../docs/cansat-requirements.md)

## Third-party models and licenses

My own files here (the can, sled, top cap and assemblies) are under the repository's MIT license.
The third-party models keep their own licenses; full details and license text are in
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

- **Adafruit CAD Parts** ([github.com/adafruit/Adafruit_CAD_Parts](https://github.com/adafruit/Adafruit_CAD_Parts)):
  board models, MIT License, Copyright (c) 2016 Adafruit Industries.
- **KiCad 3D models** ([github.com/KiCad/kicad-packages3D](https://github.com/KiCad/kicad-packages3D)):
  male headers (by kicad StepUp) and the stacking headers, which are modified from
  pin-socket models by Terje Io. CC-BY-SA 4.0; the modified stacking headers are shared
  under CC-BY-SA 4.0 too.
