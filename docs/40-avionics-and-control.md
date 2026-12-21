# 40 Avionics and Control

For baseline numbers see [00 Baseline Parameters and Decisions](00-baseline-parameters-and-decisions.md).

## Current state
- Platform: ArduPilot (Copter) on a CubePilot Cube Orange+
- Height-above-ground sensors (working choice): primary, Ainstein US-D1 radar (24 GHz, 0.5–50 m, 100 Hz, IP67, 110 g, UART); backup, LightWare LW20/C lidar (0.2–100 m, up to 388 Hz, IP67, 19 g, UART/I2C)
- Connection: RNGFND1 = US-D1, RNGFND2 = LW20/C, both ORIENT = down (25); barometer + GPS remain the basis for altitude
- GNSS: Holybro H-RTK mosaic-H (Septentrio mosaic-H), multi-band (L1/L2/E5), anti-jamming and anti-spoofing, dual-antenna heading (moving baseline yaw, requires ArduPilot 4.5+), ~$780, UART connection. RTK corrections are not used
- Backup GNSS: CubePilot Here4 (u-blox NEO-F9P, L1/L5, RM3100 compass, barometer, IMU), DroneCAN, ~$225–268; basic EW protection; update the bootloader per CubePilot bulletin SB_0000010 before flying
- Heading: primary source is the mosaic-H dual GNSS antennas (independent of magnetic interference from the 24S motors and frame); place the antennas as far apart on the frame as possible (0.1° at a 1 m baseline); backup is the RM3100 compass in the Here4
- Optical flow (for EW / GPS jamming): Holybro H-Flow, PAA3905E1 (from 5 lx, 42°, 80 mm – 30 m) + Broadcom AFBR-S50LV85D ToF lidar (up to 30 m) + IMU, DroneCAN, 15.2 g, ~$125; CAN connection
- EKF3 source switching by a pilot switch (RCx_OPTION = 90 "EKF Pos Source"): low, SRC1 GPS (POSXY/VELXY = GPS, POSZ = Baro); middle, SRC2 optical flow (POSXY = None, VELXY = Optical Flow, POSZ = Baro); EK3_SRC_OPTIONS = 0. Manual switching lets the pilot reject a jammed or spoofed GPS; an automatic Lua script is not used
- Flow limitations: works only low, over texture and with light; in Loiter/PosHold on flow the aircraft will not climb above RNGFNDx_MAX; a false flow estimate can tilt the aircraft sharply → tilt angle limits and tethered tests
- Placement: under the center of the frame below the seat, outside the rotor downwash cones; landing gear out of the radar field of view (43°×30°); sensor plane parallel to the ground in hover; vibration isolation, lidar lens protection; RNGFNDx_GNDCLR = distance to the ground when parked
- Pilot display: Lilliput 819H/T, 8", 1024×768, 1000 nits, optical bonding, full IP65 (entire housing), 9–36 V DC supply, operating temperature −25…+75 °C. Displays key flight parameters only: the USB touch is not connected, so there is no pilot interaction. Placement: front center of the cockpit, between the pilot's knees and feet (~0.6–0.9 m from the eyes)
- Display connection: Cube Orange+ TELEM2 (SERIAL2_PROTOCOL = 2, MAVLink2, 115200) → Raspberry Pi (UART) → HDMI → 819H/T. The Pi TX → FC line is not connected, so the display physically cannot send a command to the FC; data streams are set via SR2_*. The display and Pi are powered from a separate avionics BEC, not from the FC bus

## Open questions
- ArduPilot configuration for a coaxial octocopter (frame type, motor order)
- Redundancy: second FC, GPS, avionics power
- Pilot controls (sticks, throttle, emergency button)
- Pilot indications: parameters on screen (AGL/baro altitude, vertical speed, charge/voltage, flight mode, EKF source GPS/flow, warnings), digit height ≥ 10–15 mm
- 819H/T display: software on the Pi (custom pymavlink dashboard or an off-the-shelf solution), read-only file system, Pi boot time (20–40 s) before flight; actual monitor mass with mount; sun visor; freezer test (LCD response time at −20 °C); vibration resistance of the mount; backup indication (LED warning lights) in case of display/Pi failure
- Procurement of the 819H/T: not available at retail in Ukraine; through a Lilliput partner (proxis.ua) or shipping from the US
- PID tuning, flight modes, altitude and speed limits
- Rangefinder: use in AltHold/Loiter (terrain following, "hops" over bushes) or only for landing; RNGFNDx_MAX only at a test-verified value
- Does it make sense to drop the separate LW20/C lidar, given the H-Flow already has a 30 m ToF lidar? Pros: one fewer component, less mass and wiring; cons: radar + one lidar instead of two independent rangefinders, the H-Flow lidar and optical sensor share one housing (common point of failure)
- Dual-GNSS logic in ArduPilot: mosaic-H primary, Here4 backup; automatic switching or blending; behaviour when the Here4 is jammed/spoofed while the mosaic-H still holds a signal
- Here4 placement: away from power wires and motors (because of the compass)
- Placement of the two mosaic-H antennas on the frame: baseline, height above the frame, distance from power wires and motors

## Decisions
| Date | Decision | Rationale |
|---|---|---|
| 2026-12-16 | Platform: ArduPilot on a CubePilot Cube Orange+ | — |
| 2026-12-16 | Height sensors: Ainstein US-D1 radar (primary) + LightWare LW20/C lidar (backup) | Different physics → different failure modes: radar works over dust, snow and water; lidar is accurate over the last 0.2–0.5 m, where the radar's minimum is 0.5 m. Rejected: TF03 (1 m minimum), NRA24 (no data without motion → pre-arm error), T132 (~18 Hz) |
| 2026-12-16 | Optical flow: Holybro H-Flow (primary); EKF source switching (GPS ↔ flow) by a manual pilot switch | EW in Ukraine jams and spoofs GPS; H-Flow is DroneCAN, 30 m lidar, works from 5 lx, ~$125. Alternative: ARK Flow MR (lidar up to 50 m). Rejected: HereFlow (very short-range lidar), MicoAir MTF-02P (small-drone class, needs > 60 lx) |
| 2026-12-16 | GNSS: Holybro H-RTK mosaic-H (primary); RTK not used | Septentrio active interference and spoofing mitigation (EW in Ukraine) + dual-antenna heading independent of the compass; best price among dual-antenna Septentrio receivers. Considered: ARK mosaic-X5 (AIM+, CAN, but $1150+ and no heading), mosaic-G5 (cheaper, protection unverified), UM982 (no EW protection), Here4 (basic protection; possible backup). A CRPA antenna is not considered |
| 2026-12-16 | Backup GNSS: CubePilot Here4 | Native to the Cube, DroneCAN, provides a second receiver and an independent RM3100 compass as heading backup; inexpensive |
| 2026-12-16 | Pilot display: Lilliput 819H/T (8", 1000 nits, full IP65) + Raspberry Pi, MAVLink over TELEM2, touch not connected | 8" is easier to read at 0.6–0.9 m; full IP65 against dust, dripping water, snow; optical bonding for contrast in sunlight; −25 °C and a 9–36 V supply from the avionics bus. Considered: 819H/C (same without touch), 719H/C (7", IP65 front bezel only), Xenarc 892GFC/802YH, Winmate R08L100, Portkeys HS8 (not sealed), DWIN DMG80600T080_09WN + ESP32 (cheaper, but the enclosure must be built in-house), Modbus LED panel |
