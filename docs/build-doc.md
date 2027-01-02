# Build Log

Newest entries at the top.

## 2027-01-01: First complete CAD of the CanSat

![Exploded view of the complete CanSat CAD](images/2027-01-01_cansat-exploded.jpg)

- Added the battery bay to the sled and modeled the clamp that holds the LiPo down
  (`battery_clamp.SLDPRT`). The clamp is a flat bar across the battery's width, screwed
  onto two posts on the sled with M2 × 8 mm screws.
- Added the wire slots through the sled: one under the Feather's antenna end for the
  sensor and SD card wires, and one at the battery-plug corner for the battery lead.
- Changed the insert holes in the posts from 3.2 mm to 2.8 mm, the hole size the
  inserts' listing recommends.
- Added four bosses inside the cup's rim for the cap screws, each with a 45° support
  underneath so it prints without support material.
- Modeled the top cap: four counterbored M2 screw holes into the bosses, a slot for the
  power switch lever, and two holes joined by a groove on the underside for the
  parachute's Kevlar cord.
- Added three 2 mm vent holes around the cup wall, below the bosses, so the barometer
  reads the outside air pressure.

**Next:** Print all the parts, starting with an insert test piece to confirm the 2.8 mm
holes; test-fit the cup in the rocket's body tube when the kit arrives; test-fit the
boards, buzzer and battery on the printed sled.

---

## 2026-12-30 to 2026-12-31: Mounting posts and fasteners

- Standardised on M2 screws with heat-set inserts for everything. The SD board's 2.2 mm
  holes only take M2, and an M2 screw also holds the Feather's 2.5 mm holes: the clamping
  force holds the board, and it could shift at most 0.25 mm.
- Finished a first draft of the placement of every component on the sled.
- Added mounting posts for every component on the sled:
  - 6.5 mm outside diameter, 3.2 mm holes for the inserts (about 1.5 mm of plastic
    around each insert).
  - Feather posts 6 mm tall; SD board, BMP388, LSM6DSOX and buzzer posts 3 mm tall.
  - Blind holes measured from the top of each post (5 mm for the 4 mm inserts,
    6.5–7 mm for the 6 mm inserts), leaving at least 1 mm of plate underneath. Parts on
    the other side of the plate don't have to line up with the posts, as long as two
    posts aren't directly opposite each other.
- Feather + LoRa stack mounting: at the USB end, two M2 × 18 mm screws go through the
  whole stack (wing → 11 mm spacer → Feather) into 6 mm inserts. The antenna-end holes
  don't line up between the two boards, so that end uses short screws through the
  Feather only. Modeled the 11 mm M2 spacers that sit between the two boards and added
  them to the stack assembly.
- The buzzer's mounting tabs are 3.5 mm thick, so it needs M2 × 8 mm screws instead of
  M2 × 6 mm to grip the full insert.
- Decided how the top cap attaches: four M2 × 6 mm socket-head screws in counterbores,
  into heat-set inserts in bosses at the cup's rim. The cap is thickened to about 4 mm
  at the screws so there's enough plastic under each head. The parachute opening load
  is roughly 30 N, about 7–8 N per screw.
- Modeled the power switch mount: the switch sits flush in a pocket in a thickened pad
  at the top edge of the sled, with an opening below it for the pins and wires. The
  lever points toward the cap and slides across the can, so launch and landing loads
  (which act along the can) can't push it to off.
- Fastener list: 18 M2 × 4 mm and 2 M2 × 6 mm heat-set inserts; 14 M2 × 6 mm,
  4 M2 × 8 mm and 2 M2 × 18 mm screws; 2 × 11 mm spacers.
- Rocket: the can needs a BT-80 tube (64.97 mm inside). The Estes Pro Series II
  Super Big Bertha uses a BT-80 tube with a 29 mm motor mount and is the one I am looking 
  at.

**Next:** Model the top cap, battery cradle and clamp bar, wire slots and zip-tie
holes; run Interference Detection; print an insert test piece and a test ring
to check the fit in the tube.

---

## 2026-12-29: Sled, SD board model and full assembly
 
- Modeled the microSD breakout (`sd_board.SLDPRT`) from the dimensions in Adafruit's
  open-source PCB files: 31.75 × 25.4 mm board, four 2.2 mm mounting holes on a 20.32 mm
  square (M2 screws; M2.5 won't fit) and 8 pin holes at 2.54 mm spacing.
- Designed the electronics sled (`sled.SLDPRT`): a 3 mm plate that slides into the can's
  rails and splits it into two sides.
- Placed the electronics on the sled (`sled_assembly.SLDASM`):
  - Feather side: the Feather + LoRa FeatherWing stack and the buzzer.
  - Sensor side: the LiPo in a cradle, the BMP388, the LSM6DSOX and the SD board.
- Put the sled into the can in the full assembly (`CanSat_full.SLDASM`).
- The first layout had the Feather stack lying across the can. Near the round wall there
  isn't enough height for the 22 mm stack, so it hit the wall. Turned it lengthwise,
  where there's about 26 mm of room.
- Wiring plan:
  - The two sensors are chained with STEMMA QT cables. The Feather's own STEMMA QT port
    sits under the radio wing, so the chain connects through a cut STEMMA QT cable
    soldered to the Feather's SDA, SCL, 3V and GND pins.
  - SD board on SPI (SCK, MO, MI, with CS on pin 5), powered from 3V through its onboard
    regulator.
  - Buzzer on pin 12; power switch between EN and GND.
  - The LiPo's lead is only 25 mm, so the battery sits next to the Feather's battery
    plug or gets a short extension.
  - Wires cross the plate through two slots: one under the Feather for the sensor and
    SD wires, and one at the battery end for the battery plug.
- Launch planning: targeting the Michigan Team-1 launch at Birch Run on 2027-01-16
  (alternate 01-23). Flyers need a Tripoli or NAR membership.
 
**Next:** Finish the sled layout (room for the battery plug, clearance for the sensor
cables, switch placement), add the mounting posts, wire slots and zip-tie slots, then
design the top cap and print a test ring to check the fit in the tube.
 
---

## 2026-12-25 to 2026-12-27: Requirements and first CAD

- Restarted the project over winter break. Target: flight-ready by 2027-01-12, aiming
  for the Michigan Team-1 launch on 2027-01-16 (alternate 01-23).
- Worked out the deployment design: the CanSat ejects from the rocket at apogee, pushed
  out by the motor's ejection charge, and comes down under its own parachute. So it
  needs its own shell, must slide out of the tube freely, and needs a buzzer to be
  found (no GPS).
- Wrote a [requirements document](cansat-requirements.md): 33 requirements, each with a
  rationale and how it will be verified (test, analysis, inspection or demonstration).
- Started the CAD in SolidWorks:
  - Imported Adafruit's STEP models of the boards.
  - Made stacking-header models by modifying KiCad's pin-socket models: used FeatureWorks
    to recover editable features, extended the socket body to 8.5 mm and added long tails.
  - Built the Feather + LoRa FeatherWing stack assembly. The boards sit about 11 mm apart
    (8.5 mm socket + 2.5 mm male-header spacer).
  - First draft of the can's cup: 63.0 mm outside diameter for about 2 mm clearance in
    the BT-80 tube (64.97 mm inside), 1.6 mm walls, one-piece bottom and walls (a
    removable top cap will close it), and internal rails for the electronics sled (pairs of ribs:
    1.6 mm thick, 2 mm tall, 3.4 mm channel).

![Feather + LoRa stack](images/2026-12-28_stacked-feather-lora.JPG)
![CanSat shell, first draft](images/2026-12-28_Cansat-shell-first-draft.JPG)

**Next:** Design the sled (plate + foot), place the electronics, check for interference,
set the can length, add the wall features (vents, buzzer holes, switch opening) and check
the mass.

---

## 2026-10-13: Accelerometer calibration verified (Test 02 complete)
 
- Averaged the run 1 and run 2 calibration constants and moved them into a shared
  header (`include/accel_calibration.h`), so the flight code and the calibration tool
  use the same numbers.
- Added an `accel_verify` PlatformIO environment: it builds the calibration tool with a
  `-DVERIFY_MODE` flag, which corrects every sample before averaging and prints the
  magnitude √(x² + y² + z²) for each position.
- **Problem:** The verification code added every reading to the sums twice (once
  corrected, once raw), which would have made each average ~19.6 m/s².
  **Cause:** The new corrected-sum line was added next to the old raw-sum lines instead
  of replacing them, in all six copied blocks.
  **Fix:** Deleted the old lines. Caught in code review before the run.
- **Verification result:** all six orientations passed. Corrected on-axis readings were
  within **0.009 m/s²** of ±9.81 and magnitudes within **0.010 m/s²** of 9.81 (limit:
  0.05). Leftover offsets ≤ 0.004 m/s², leftover scales within 0.08% of 1.
- **Before vs. after:** worst-case error went from **0.152 → 0.009 m/s² (~17×)**, mean
  error from 0.092 → 0.005 m/s².
- Constants measured in three sessions over two days agree within 0.025 m/s² (offsets)
  and 0.1% (scales).
- Data: `data/2026-10-13_accel-verification.txt`
- Full report: [Test 02](tests/02-accelerometer-calibration.md)
**Next:** Static noise test, then the MAX17048 battery monitor.

## 2026-10-10: Accelerometer 6-position calibration (run 1)
 
- Fixed the remaining bugs in the calibration tool (`src/accel_cal.cpp`) and ran the
  6-position calibration: each axis pointed straight up, then straight down, averaging
  500 readings of all three axes per position.
- **Results (run 1, hand-clamped fixture):**
  | Axis | Up (m/s²) | Down (m/s²) | Offset (m/s²) | Scale |
  |---|---|---|---|---|
  | X | 9.85 | −9.88 | −0.0126 | 1.0061 |
  | Y | 9.79 | −9.93 | −0.0677 | 1.0057 |
  | Z | 9.97 | −9.69 | +0.1393 | 1.0026 |
  
  Offsets ≤ 0.14 m/s², scale errors 0.3–0.6%. Worst uncorrected reading was
  0.16 m/s² off (Z up).
- Cross-check: X's sideways readings agreed with its up/down offset; Z's disagreed by
  ~0.17 m/s², consistent with ~0.5–1° of tilt when the board was stood on edge.
- The board was held between two boxes by hand, so I'm redoing the calibration with the
  board fixed to a block and hands off during measurement. Run 1 is kept for comparison
  (repeatability check).
- Raw log: `data/2026-10-10_accel-calibration-run1-handclamped.txt`
**Next:** Calibration run 2 with a proper fixture, then a verification run with the
correction applied, then the Test 02 report.
 
---
 
## 2026-10-05: Multi-environment PlatformIO setup + calibration tool
 
- Restructured `platformio.ini` into a shared `[env]` plus two environments:
  `main` (flight code) and `accel_cal` (calibration tool), using `build_src_filter`
  so each builds a different file from `src/`.
- Enabled PlatformIO's `log2file` monitor filter so every Serial Monitor session is
  saved to a log file automatically (estimated ~2 KB/s, ~7 MB per hour of logging).
- Wrote the first version of the accelerometer 6-position calibration tool.
**Next:** Debug the calibration tool and run the calibration.
 
---
 
## 2026-10-04: Startup calibration for barometer and gyro
 
- Added a startup **gyro bias calibration**: average 500 readings while still, then
  subtract the offsets from every reading. The gyro now reads ≈ 0 rad/s at rest.
- Added a startup **barometer ground calibration**: average the pressure at power-up and
  use it as the altitude reference, so altitude reads ≈ 0 m at the starting point.
  Altitude is computed from the same reading's pressure instead of `readAltitude()`
  (which takes a second, separate reading).
- **Problem:** Both calibrations "averaged" a single reading.
  **Cause:** The sensor read was outside the averaging loop, so the same value was
  added hundreds of times.
  **Fix:** Moved the read inside the loop.
- **Problem:** Altitude read ~3 m off right after calibration.
  **Cause:** The first readings after configuring the BMP388 hadn't settled yet and
  pulled the ground-pressure average off.
  **Fix:** Discard the first 50 readings before averaging. Altitude now starts at
  ≈ 0 m, with ~±0.5 m wander at rest (normal noise and drift).
- Calibration results print as `#` comment lines before the CSV header so every log
  records them.
- Decided: gyro bias is recalibrated every startup (it changes each power-on and with
  temperature); accelerometer offset/scale will be calibrated once with the 6-position
  method and hard-coded (gravity must still read 9.81 m/s²).
**Next:** Accelerometer 6-position calibration.
 
---

## 2026-10-03: Test 01 analysis, plotting script, LSM6DSOX bring-up

![Test 01 altitude plot](images/2026-10-02_elevator-altitude-plot.png)

- Wrote the [Test 01 report](tests/01-elevator-altitude-test.md) and committed the
  exact firmware used for the test.
- Wrote `analysis/plot_elevator_test.py`: parses the Serial logs, recomputes altitude
  from raw pressure (applying the Run 2 reference correction), calculates the height
  change for each run, and saves the plot above.
- Connected the LSM6DSOX by daisy-chaining it off the BMP388's second STEMMA QT port
  (shared I2C bus: BMP388 at 0x77, LSM6DSOX at 0x6A).
- Configured ±16 g accelerometer and ±2000 °/s gyro ranges, and now read
  acceleration, rotation rate, and temperature alongside the barometer.
- Switched Serial output to one CSV line per reading with a `millis()` timestamp, and
  enabled PlatformIO's `time` and `log2file` monitor filters so every session is saved
  automatically.
- Result: <e.g. flat on desk: ax ≈ 0, ay ≈ 0, az ≈ 9.8 m/s²; gyro ≈ 0 at rest>

**Next:** IMU sanity checks (flip test), battery monitor, startup ground calibration,
then Test 02 (elevator test with barometer + accelerometer).

---

## 2026-10-02: Elevator altitude test (BMP388)

- Rode an elevator between the 1st and 14th floors while logging pressure and altitude.
- **Result:** Measured 38.3 m going down and 37.6 m going up (~38 m, ~2.9 m per floor);
  The two runs agree within 0.7 m. Elevator speed ≈ 1.6 m/s.
- **Problem:** Run 2 was logged with the wrong sea-level reference pressure.
  **Fix:** Recomputed altitude from the raw pressure readings. Height difference unaffected.
- After stopping, readings settled in ~18 s, with each reading closing ~25% of the
  remaining gap, matching IIR filter coefficient 3 updating once per 2 s reading.
- Pressure drift on the 1st floor was only ~0.3 m over 10 minutes.
- Full report: [Test 01](tests/01-elevator-altitude-test.md)

**Next:** Write up the report, plot the data, connect the LSM6DSOX IMU.

## 2026-10-01: First read from BMP388 chip ID with raw I2C

![Serial output showing chip ID 0x50](images/2026-10-01_bmp388_first_reading.jpg)

- Connected the BMP388 to the Feather over STEMMA QT (I2C).
- Researched the Arduino `Wire` (I2C) library and the BMP388 datasheet's
  register map before using any sensor-specific library, to understand
  what it does before using it.
- Wrote a raw I2C read of the CHIP_ID register (`0x00`) at the sensor's address (`0x77`).
- **Result:** read `0x50`, which matches the datasheet for the BMP388 sensor.

**Next:** Add the Adafruit BMP3XX library, then read temperature, pressure,
and altitude, and check that the values make sense.

---

## 2026-09-29: Toolchain setup + first upload

![Blink test](images/2026-09-29_blink-test.gif)

- Created a PlatformIO firmware project in VS Code (Adafruit Feather ESP32-S3 No PSRAM, Arduino framework)
- **Problem:** Upload failed with "Could not open COM3, port busy."

  **Fix:** Entered the bootloader manually (hold BOOT, tap RESET) for the
  first upload.
- Successful blink test on ESP32-S3 with serial output

**Next:** Connect and code I2C sensors for bench testing

---

## 2026-09-28: Parts arrived

![Components laid out](images/2026-09-28_components-overview.jpg)

- Received the Adafruit order: ESP32-S3 Feather, LoRa FeatherWing, BMP388, LSM6DSOX, microSD breakout, 400 mAh LiPo, buzzer.
- Found that I need a second Feather + radio for the ground station; ordered along with stacking headers, breadboard, and hookup wire.

**Next:** set up PlatformIO, blink the LED, read both sensors over STEMMA QT.

---

<!-- Template for each entry:

## YYYY-MM-DD: Short title

![What the photo shows](images/YYYY-MM-DD_short-description.jpg)

- What I did
- What went wrong and how I fixed it
- Numbers/results, if any

**Next:** what comes next

-->
