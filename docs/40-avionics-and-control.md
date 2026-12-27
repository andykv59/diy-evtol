# 40 Avionics and Control

For baseline numbers see [00 Baseline Parameters and Decisions](00-baseline-parameters-and-decisions.md).

## Current state
- Platform: ArduPilot (Copter) on a CubePilot Cube Orange+
- Height-above-ground sensors (working option): primary, Ainstein US-D1 radar (24 GHz, 0.5–50 m, 100 Hz, IP67, 110 g, UART); backup, LightWare LW20/C lidar (0.2–100 m, up to 388 Hz, IP67, 19 g, UART/I2C)
- Connection: RNGFND1 = US-D1, RNGFND2 = LW20/C, both ORIENT = down (25); barometer + GPS remain the basis for altitude
- GNSS: Holybro H-RTK mosaic-H (Septentrio mosaic-H), multi-band (L1/L2/E5), jamming and spoofing protection, dual-antenna heading (moving baseline yaw, needs ArduPilot 4.5+), ~$780, UART connection. RTK corrections are not used
- Backup GNSS: CubePilot Here4 (u-blox NEO-F9P, L1/L5, RM3100 compass, barometer, IMU), DroneCAN, ~$225–268; basic protection against electronic warfare; before flights, update the bootloader per CubePilot bulletin SB_0000010
- Heading: the primary source is the two mosaic-H GNSS antennas (independent of magnetic interference from the 24S motors and the frame); place the antennas as far apart on the frame as possible (0.1° with a 1 m baseline); backup, the RM3100 compass in the Here4 (EK3_SRC1_YAW = 3, GPS with compass fallback)
- **The internal compass of the Cube Orange+ is not used** (decision 2026-12-25); disable it in the ArduPilot parameters. Near the power cables and units the estimated field reaches ~420 µT peak versus ~50 µT for the Earth's field (10.7)
- Here4: on top of the roll hoop, on a non-magnetic mast (carbon, aluminum, plastic) 100–150 mm high, because the hoop is steel. No compass in the nose; only the second mosaic-H antenna goes there
- Cube: ≥ 100 mm from the power busbars, power cables neither under nor over it; powered from a separate converter through a filter; signal wires separate from power wires, crossing at right angles; CAN twisted
- Tethered check: from zero to working thrust, the Here4 compass field changes < 10%, and the discrepancy with the dual-antenna heading is < 10°. The Cube Orange+'s tolerance to a ~0.4 mT field to be checked on a test bench
- Optical flow (in case of electronic warfare / GPS jamming): Holybro H-Flow, PAA3905E1 (from 5 lux, 42°, 80 mm – 30 m) + Broadcom AFBR-S50LV85D ToF lidar (up to 30 m) + IMU, DroneCAN, 15.2 g, ~$125; connected over CAN
- EKF3 source switching by a pilot toggle switch (RCx_OPTION = 90 "EKF Pos Source"): low, SRC1 GPS (POSXY/VELXY = GPS, POSZ = Baro); middle, SRC2 optical flow (POSXY = None, VELXY = Optical Flow, POSZ = Baro); EK3_SRC_OPTIONS = 0. Manual switching lets the pilot reject jammed or spoofed GPS; an automatic Lua script is not used
- Flow limitations: works only low, over texture and with light; in Loiter/PosHold on flow the aircraft will not climb above RNGFNDx_MAX; a false flow estimate can abruptly tilt the aircraft → tilt angle limits and tethered tests
- Placement: underneath, in the center of the frame below the seat, outside the rotor downwash cones; the landing gear not in the radar's field of view (43°×30°); sensor plane parallel to the ground in hover; vibration isolation, lidar lens protection; RNGFNDx_GNDCLR = distance to the ground when parked
- Pilot display: Lilliput 819H/T, 8", 1024×768, 1000 nits, optical bonding, full IP65 (whole enclosure), 9–36 V DC supply, operating temperature −25…+75 °C. Display of key flight parameters only: the touch USB is not connected, so there is no interaction with the pilot. Placement: front center of the cockpit, between the pilot's knees and feet (~0.6–0.9 m from the eyes)
- Display connection: Cube Orange+ TELEM2 (SERIAL2_PROTOCOL = 2, MAVLink2, 115200) → Raspberry Pi (UART) → HDMI → 819H/T. The Pi TX → FC line is not connected, so the display physically cannot send a command to the FC; data streams are set by SR2_*. The display and Pi are powered from a separate avionics BEC, not from the FC bus

## Open questions
- ArduPilot configuration for a coaxial octocopter: rotation directions chosen for OctoQuad X, motor numbers in 20 (2026-12-25); the frame parameters in the firmware still need checking, plus a motor test without propellers
- Redundancy: second FC, GPS, avionics power
- Pilot controls (sticks, throttle, emergency button)
- Pilot indications: data content accepted on 2026-12-26 (section "Pilot display data"); alarm thresholds remain
- 819H/T display: software on the Pi (own pymavlink dashboard or an off-the-shelf solution), read-only file system, Pi boot time (20–40 s) before flight; actual mass of the monitor with mount; sun visor; freezer test (LCD response at −20 °C); vibration resistance of the mount; backup indication (warning LEDs) in case of display/Pi failure
- Display location: proposal of 2026-12-26 is to mount it on the front upper cross tube of the frame (x +0.70 m), ~1.1 m from the eyes, main figures ≥ 18–20 mm; sketch and calculation in 10.7. Confirm the dimensions and mass of the 819H/T specifically with the seller
- Buying the 819H/T: not available at retail in Ukraine; via the Lilliput partner (proxis.ua) or shipping from the USA
- PID tuning, flight modes, altitude and speed limits
- Rangefinder: use it in AltHold/Loiter (terrain following, "jumps" over bushes) or only for landing; RNGFNDx_MAX only as verified by testing
- Does it make sense to drop the separate LW20/C lidar, since the H-Flow already has a ToF lidar up to 30 m? Pros: one component fewer, mass, wiring; cons: radar + one lidar instead of two independent rangefinders, and the H-Flow lidar and optical sensor share one enclosure (common point of failure)
- Dual GNSS logic in ArduPilot: mosaic-H primary, Here4 backup; automatic switching or blending; how to behave when the Here4 is jammed/spoofed while the mosaic-H still holds a signal
- Placement of the two mosaic-H antennas on the frame: baseline, height above the frame, distance from power wires and motors; proposal of 2026-12-25: top of the hoop and the nose, baseline ~1.9 m (10.7)

## Pilot display data (decision 2026-12-26)
Principle: critical data is always visible in large figures (≥ 18–20 mm, ~1.1 m from the eyes). Less critical data appears in the bottom line when it goes out of limits. The data content is accepted; thresholds are initial and will be refined in testing.

**Critical (always on screen)**
| Data | Why | Red |
|---|---|---|
| Charge: minutes and %, from the worse of batteries A / B | Enough to land? | per the specification thresholds |
| Voltage of buses A and B under load | Sag shows earlier than % | one bus lost or sharply sagging |
| Height above ground (radar / lidar) | Landing | near the 30 m ceiling; no rangefinder data |
| Vertical speed | Vortex ring state, impact | descent > 1.5 m/s; below 3 m > 0.9 m/s |
| Ground speed, with the lateral component near the ground | The pads are designed for side drift up to ~0.5 m/s | near the ground > 0.5 m/s |
| Status of the 8 motors and thrust margin | Failure, is there control authority left | motor not running; motor near maximum for a long time |
| Flight mode, armed / disarmed | What the sticks will do | uncommanded mode change |
| Position source: GPS / flow / none | Electronic warfare, drift | no position |
| Alarm line: the single most important one, with an action ("LAND") | No need to search for the cause | |
| Data freshness | A frozen screen is more dangerous than a dark one | data older than 1 s: "NO DATA" instead of figures |

**Less critical**
- Temperatures of motors, ESCs, batteries (the highest of each group).
- Current and power, cell imbalance, Ah used.
- Heading, direction and distance to the takeoff point, distance to the geofence boundary.
- Barometric altitude above the takeoff point, flight time.
- Number of satellites and GNSS quality, Here4 status, interference.
- Link to the ground station, vibration level, wind estimate.
- Parachute readiness, if it has a sensor (before takeoff; in flight only on a fault).
- Preflight checks: on the ground only.

### Screen mockup
**Is 8 inches enough (check of 2026-12-26)? Yes.** All critical data fits on one 162.6 × 121.9 mm (4:3) screen, even the widest values ("15 min", "100%", "29.8 m").

- Figure heights: minutes and height 19 mm, speeds 13.5 mm, percentages 8.5 mm, motors, mode and alarm 7–7.5 mm, voltage 6 mm, labels ~4–5 mm. At 1.09 m that is 60, 43, 27, 22–24, 19 and ~13–15 arcminutes. So only the two main values are ≥ 18–20 mm; the voltage and labels are small.
- The less critical data does not fit permanently alongside: show it in the bottom line when it goes out of limits.
- A 10.1" screen (16:10, ~217 × 136 mm) is a third wider but only ~12% taller. [FA1019/C](https://lilliputdirect.com/FA1019T): 251 × 170 × 33 mm, 0.82 kg, ≤ 19 W, IP not stated. [TK1019H-C](https://www.markertek.com/product/lil-tk1019h-c/lilliput-tk1019h-c-10-1-inch-1500-nits-highbright-monitor-non-touch-1920x1200-ip65-hdmi-vga-usb-c): 264 × 183 × 36 mm, ~1.31 kg, ≤ 19 W, IP65 at the front only. Both 12–24 V, 1500 nits.
- Check before buying: a 1:1 printout placed where the screen will be, wearing a helmet, in the sun. (The mockup image, printout and generator script are in the working files and not yet published.)

- The mockup does not yet include: armed / disarmed, the "NO DATA" view, the flow source and the lateral speed component. Add them during software development.

Critical alarms are duplicated by voice and separate lamps, because the Pi or the screen can fail. An artificial horizon is not needed: flights in daytime, up to 30 m, with the ground visible.

**Auto-landing (decision 2026-12-26): descent ≤ 0.5 m/s at all heights.** ArduPilot parameters: `LAND_SPD_MS` = 0.5 (below 10 m) and `LAND_SPD_HIGH_MS` = 0.5 (above 10 m; if 0, `WP_SPD_DN` applies) ([source](https://ardupilot.org/copter/docs/land-mode.html)). In older firmware these are `LAND_SPEED` and `LAND_SPEED_HIGH` in cm/s, i.e. 50. Landing from 30 m takes ~60 s; account for it in the charge reserve.

## Decisions
| Date | Decision | Rationale |
|---|---|---|
| 2026-12-16 | Platform: ArduPilot on a CubePilot Cube Orange+ | — |
| 2026-12-16 | Height sensors: Ainstein US-D1 radar (primary) + LightWare LW20/C lidar (backup) | Different physics → different failures: the radar works over dust, snow and water; the lidar is precise in the last 0.2–0.5 m, where the radar has a 0.5 m minimum. Rejected: TF03 (1 m minimum), NRA24 (no data without motion → pre-arm error), T132 (~18 Hz) |
| 2026-12-16 | Optical flow: Holybro H-Flow (primary); EKF source switching (GPS ↔ flow) by a manual pilot toggle | Electronic warfare in Ukraine jams and spoofs GPS; H-Flow is DroneCAN, 30 m lidar, works from 5 lux, ~$125. Alternative: ARK Flow MR (lidar up to 50 m). Rejected: HereFlow (very short lidar), MicoAir MTF-02P (small-drone class, needs >60 lux) |
| 2026-12-16 | GNSS: Holybro H-RTK mosaic-H (primary); RTK not used | Septentrio active interference and spoofing mitigation (electronic warfare in Ukraine) + dual-antenna heading without dependence on the compass; the best price among dual-antenna Septentrio units. Considered: ARK mosaic-X5 (AIM+, CAN, but $1150+ and no heading), mosaic-G5 (cheaper, protection not verified), UM982 (no protection against electronic warfare), Here4 (basic protection; possible backup). A CRPA antenna is not considered |
| 2026-12-16 | Backup GNSS: CubePilot Here4 | Native to the Cube, DroneCAN, provides a second receiver and an independent RM3100 compass as a heading backup; inexpensive |
| 2026-12-16 | Pilot display: Lilliput 819H/T (8", 1000 nits, full IP65) + Raspberry Pi, MAVLink over TELEM2, touch not connected | 8" is easier to read from 0.6–0.9 m; full IP65 for dust, dripping water, snow; optical bonding for contrast in the sun; −25 °C and 9–36 V supply from the avionics bus. Considered: 819H/C (same without touch), 719H/C (7", IP65 bezel only), Xenarc 892GFC/802YH, Winmate R08L100, Portkeys HS8 (not sealed), DWIN DMG80600T080_09WN + ESP32 (cheaper, but the enclosure would be DIY), Modbus LED panel |
| 2026-12-25 | The internal compass of the Cube Orange+ is not used; heading from the two mosaic-H antennas, backup is the Here4 compass on a non-magnetic mast 100–150 mm above the roll hoop | Owner's decision. The power cable field near the Cube reaches ~420 µT peak (~8 times the Earth's field), ~3 µT (~6%) at the top of the hoop. Calculation: 10.7 |
| 2026-12-26 | Automatic landing (Land): descent ≤ 0.5 m/s at all heights, instead of ≤ 1 m/s | Owner's decision. The pads are designed for 0.9 m/s touchdown, so margin remains. Landing from 30 m takes ~60 s |
| 2026-12-26 | Pilot display content: critical data always on screen, less critical data only when out of limits; the 8" screen mockup is kept | Owner's decision. The pilot sees what matters at once; the rest does not distract |
