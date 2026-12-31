# Third-party licenses (CAD)

My own CAD files (the can, sled, top cap and the assemblies) are covered by this repository's
MIT license ([LICENSE](../LICENSE)). The third-party models below keep their own licenses.

---

## Adafruit CAD Parts

Source: https://github.com/adafruit/Adafruit_CAD_Parts

Used (unmodified):
- `5323_Feather_ESP32-S3.step`: 5323 Feather ESP32-S3
- `3229_Radio_FeatherWing_(stand-in_for_3231_LoRa).step`: 3229 Radio FeatherWing, used as a stand-in for the 3231 RFM95W LoRa FeatherWing (same board outline)
- `3966_BMP388_QT.step`: 3966 BMP388
- `4517_LSM6DSOX-LIS3MDL_(stand-in_for_4438).step`: 4517 LSM6DSOX+LIS3MDL, used as a stand-in for the 4438 LSM6DSOX (same board outline)
- `3898_400mAh_LiPo.step`: 3898 400 mAh LiPo battery
- `1739_Large_Piezo_Buzzer.step`: 1739 piezo buzzer
- `805_Slide_Switch.step`: 805 slide switch
- `*.step.SLDPRT` files: SolidWorks parts generated when importing the STEP models above (one per board or component), same license

```
MIT License

Copyright (c) 2016 Adafruit Industries

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## KiCad 3D models

Source: https://github.com/KiCad/kicad-packages3D
License: [Creative Commons Attribution-ShareAlike 4.0 (CC-BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/legalcode),
with KiCad's exception for electronic designs that use the models.

| My file | Based on | Original author | Changes |
|---|---|---|---|
| `Male_header_12-pin.step`, `Male_header_16-pin.step` | PinHeader_1x12 / 1x16_P2.54mm_Vertical | Copyright (C) 2017, kicad StepUp | None (renamed only) |
| `12_pin_modified_stacking_header.SLDPRT`, `16_pin_modified_stacking_header.SLDPRT` | PinSocket_1x12 / 1x16_P2.54mm_Vertical | Copyright (C) 2017, Terje Io | Socket body extended from 7.0 to 8.5 mm; long tails added to match Feather stacking headers |

The modified stacking header parts are shared under the same license, **CC-BY-SA 4.0**.
