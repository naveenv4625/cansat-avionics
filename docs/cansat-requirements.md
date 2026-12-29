# CanSat Requirements

What the CanSat must do, why, and how each requirement is checked.
Numbers marked *target* are design goals that may be refined after testing.

**Last updated:** 2026-12-28

**Verification methods:** **T** = test, **A** = analysis (calculation or simulation),
**I** = inspection, **D** = demonstration

**Status:** ✅ verified · ⏳ open

---

## 1. Mission

| ID | Requirement | Rationale | Method | Status |
|---|---|---|---|---|
| M-1 | The CanSat shall eject from the rocket at apogee and descend under its own parachute. | Core mission: independent payload recovery, as in CanSat competitions. | D (flight) | ⏳ |
| M-2 | The CanSat shall transmit live telemetry (time, flight state, altitude, temperature, battery voltage) over LoRa at ≥ 1 Hz from power-on to landing. | Primary mission: live data at the ground station. | T | ⏳ |
| M-3 | The CanSat shall determine its flight state (pad → ascent → descent → landed) from its own sensor data. | Primary mission: onboard autonomy. | T (replay of logged data, elevator ride) | ⏳ |
| M-4 | The CanSat shall log all sensor data to microSD at ≥ 50 Hz for the whole flight. | Backup if telemetry drops out; high rate for post-flight analysis. | T | ⏳ |
| M-5 | The CanSat shall sound its buzzer once the landed state is detected. | Recovery aid: no GPS on board. | D | ⏳ |

## 2. Sensing and calibration

| ID | Requirement | Rationale | Method | Status |
|---|---|---|---|---|
| S-1 | Altitude shall be zeroed at power-on from averaged ground pressure. | Relative altitude above the launch site. | T | ✅ Startup calibration (2026-10-04): reads ≈ 0 ± 0.5 m at rest |
| S-2 | Gyro bias shall be measured and removed at every power-on. | Bias changes each power-up and with temperature. | T | ✅ Startup calibration (2026-10-04) |
| S-3 | Corrected accelerometer readings shall be within 0.05 m/s² of 1 g in all six orientations. | Accurate launch detection and acceleration data. | T | ✅ [Test 02](tests/02-accelerometer-calibration.md): within 0.010 m/s² |
| S-4 | The barometer shall see outside air pressure through 3–4 vent holes of 2–3 mm, evenly spaced around the can near the BMP388, plus matching holes in the rocket body tube at the can's position. | A sealed can reads its own trapped pressure. Even spacing cancels crosswind effects during descent. | I; T (closed-can elevator ride matches an open board within 1 m) | ⏳ |
| S-5 | The BMP388 shall be mounted on standoffs near the vents, on the opposite side of the sled from the Feather and radio. | It measures its own chip temperature, so it must be kept away from heat sources and in the airflow. | I; T (closed can powered 30 min, compare with a thermometer) | ⏳ |
| S-6 | The IMU shall be rigidly screwed down (no foam), with one sensor axis along the can's axis. The axis used shall be recorded in the CAD and the firmware. | Foam lets the sensor wobble, which shows up in the data. Known axis for analysis. | I | ⏳ |
| S-7 | Data shall be written to the SD card at least once per second. | A crash or power loss loses at most 1 s of data. | T (pull power during logging, check the file) | ⏳ |

## 3. Fit and ejection

| ID | Requirement | Rationale | Method | Status |
|---|---|---|---|---|
| F-1 | Can outside diameter: 63.0 mm *target* (≥ 1.5 mm clearance in the BT-80 tube, ID 64.97 mm). | Must slide out freely when the ejection charge fires. | I (calipers); T (printed 10 mm test ring in the real tube) | ⏳ |
| F-2 | Packed, the CanSat shall slide out of the tube under its own weight, with nothing protruding beyond its outside diameter (flush screw heads, recessed switch). | A jam would also trap the rocket's parachute. | T (fit test, rocket tipped nose-down); I | ⏳ |

## 4. Structure

| ID | Requirement | Rationale | Method | Status |
|---|---|---|---|---|
| ST-1 | Every component shall be held mechanically (screws, straps, zip ties); none by tape or friction alone. | Launch, ejection and landing shocks. | I | ⏳ |
| ST-2 | The CanSat shall survive a landing at 5 m/s on hard ground and keep working. | Landing is the hardest load (estimated up to ~250 g for a few ms on frozen ground). | T (drop the complete, powered can from 1.3 m onto concrete 5 times; check data and that nothing came loose) | ⏳ |
| ST-3 | Mounts shall be designed for at least 2× the peak launch acceleration from OpenRocket. | Safety margin. | A | ⏳ |
| ST-4 | The bottom of the can (ejection-charge side) shall be closed and solid, with wadding or a protector between it and the charge. | Hot ejection gas and residue. | I (inspect after first ejection) | ⏳ |
| ST-5 | The parachute attachment shall hold a 3 kg static load for 1 minute without damage. | Opening jolt, with margin (≈ 25× a 120 g CanSat's weight). | T (pull test) | ⏳ |
| ST-6 | The SD card shall be taped in; battery and STEMMA QT plugs shall be secured (tape, hot glue or tie-downs); wires shall be tied down near solder joints. | Push-push SD sockets and friction-fit plugs can come loose under shock. | I | ⏳ |
| ST-7 | The sled shall be keyed to the shell (slot or rail) and clamped by the top cap so it cannot rotate or slide. | Holes in the shell must stay aligned with parts on the sled. | I | ⏳ |
| ST-8 | The heaviest components (battery, buzzer) shall be mounted at the bottom of the can to bring the centre of gravity down, so the CanSat hangs bottom-down under its parachute. | Stable descent, and keeps the antenna vertical. | I (CAD mass properties: centre of gravity); T (parachute drop test) | ⏳ |
| ST-9 | Total CanSat mass ≤ 120 g including its parachute *target* (goal 100 g). | Rocket performance on an E12; descent rate. | I (scale) | ⏳ |

## 5. Power

| ID | Requirement | Rationale | Method | Status |
|---|---|---|---|---|
| P-1 | The CanSat shall run ≥ 2 h in flight configuration (radio and logging on) on the 400 mAh LiPo. | Pad waits can be 30–60 min; margin for delays. | T (endurance run) | ⏳ |
| P-2 | A power switch (Feather EN to GND) shall turn the CanSat on and off without opening the can. | Power on just before loading; no disassembly at the pad. | D | ⏳ |
| P-3 | Battery voltage shall be included in telemetry and logs. | Go/no-go check on the pad. | T | ⏳ |

## 6. Radio

| ID | Requirement | Rationale | Method | Status |
|---|---|---|---|---|
| R-1 | Telemetry range ≥ 0.5 km line of sight with the can closed *target* (goal 1 km). | Covers apogee and drift distance. | T (range walk with the closed can) | ⏳ |
| R-2 | The 78 mm wire antenna shall run straight along the can's axis, ≥ 5–10 mm from the battery and other metal. | Vertical antenna under the parachute matches the ground station; metal detunes it. | I | ⏳ |

## 7. Recovery and operations

| ID | Requirement | Rationale | Method | Status |
|---|---|---|---|---|
| O-1 | CanSat descent rate 4–6 m/s. | Gentle enough for the electronics without drifting far. | A (parachute size); T (drop test from a height) | ⏳ |
| O-2 | Buzzer clearly audible from 10 m outdoors. | Finding the CanSat after landing. | D | ⏳ |
| O-3 | The shell or a band on it shall be brightly coloured (e.g. orange), and the parachute shall not be white. | Visibility on snow. | I | ⏳ |
| O-4 | The sled, USB-C port and SD card shall be reachable by removing only the top cap. | Quick data download and fixes at the field. | D | ⏳ |
| O-5 | A launch-day checklist shall cover power-on, a telemetry check, packing order and the fit check. | Repeatable, safe procedure. | I | ⏳ |

---

## Planned verification tests

| Test | Verifies |
|---|---|
| Fit test with printed test ring, then full packed fit check | F-1, F-2 |
| Elevator ride with the closed can | S-4, M-3 |
| Temperature check: closed can powered 30 min vs. thermometer | S-5 |
| Replay of logged data through the state machine | M-3 |
| Range walk with the closed can | R-1, M-2 |
| Endurance run | P-1 |
| Landing drop test (1.3 m onto concrete, ×5) | ST-2, S-7 |
| Parachute drop test from a height | O-1, ST-8 |
| Parachute attachment pull test (3 kg, 1 min) | ST-5 |
| OpenRocket simulation with measured masses | ST-3 |
| CAD mass properties (mass and centre of gravity) | ST-8, ST-9 |
| Flight | M-1 to M-5 |
