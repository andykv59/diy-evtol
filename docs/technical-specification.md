# eVTOL Technical Specification

_Living document, updated as the project progresses. Original dated 2026-12-15; numbers synchronized with document 00 on 2026-12-21. If a number here differs from [00 Baseline Parameters and Decisions](00-baseline-parameters-and-decisions.md), the number in 00 is correct._

## 1. General information and purpose

The aircraft is a private single-seat crewed eVTOL multicopter (coaxial X8 layout, H-type frame) for recreational low-altitude flight. Commercial use, passenger carriage and flight over people are not intended.

**Use cases**

- Short flights of 10–15 min within visual line of sight from a prepared site.

- Hovering and moving at up to 10–30 m above water, a field or another soft surface.

- Transport to the flying site on a trailer with the booms folded.

**Operating limitations (design)**

| Parameter | Value |
|---|---|
| Crew | 1 pilot, up to 85 kg (up to 88 kg with gear) |
| Conditions | Daytime only, visual meteorological conditions, no precipitation |
| Wind | Up to 8 m/s, gusts up to 10 m/s (to be refined by testing) |
| Temperature | 0 to +35 °C (limited by the battery) |
| Height above surface | No more than 30 m; up to 5 m for the first 50 hours |
| Flying area | Unpopulated, away from settlements and airspace restrictions |
| Prohibited | Flight over people, at night, in icing conditions, with a passenger |

## 2. Regulatory basis and requirements

The aircraft has no certified type; its status and the procedure for flight approval in Ukraine must be clarified with the State Aviation Service before the first piloted flight.

- [ ] Determine the classification: amateur-built aircraft / ultralight aircraft / experimental aircraft.

- [ ] Clarify the requirements for registration, technical inspection and pilot approval.

- [ ] Coordinate the flying area, taking into account martial law restrictions and coordination with air defence.

- [ ] Third-party liability insurance.

**Design references (non-binding)**

- USA: FAA Part 103 (ultralight), empty weight up to 254 lb (~115 kg); some single-seat eVTOLs fly in this class. Our aircraft with battery (~140 kg without pilot) does not fit this limit, so it is only a reference.

- EASA SC-VTOL: special conditions for VTOL; useful as a source of fault tolerance and failure analysis requirements.

- ASTM F3264 / F2245: load and test methods for light aircraft.

Note: all design margins in this specification are taken from light-aircraft engineering practice and do not demonstrate compliance with any standard.

## 3. Main performance characteristics

MTOW is 225 kg (fixed in 00). The target is 15 min of flight (2 min hover + 13 min cruise, 25% reserve); the current mass budget gives ~10 min, so mass outside the battery must be cut (sections 12–13). Calculated values are refined by bench testing.

| Characteristic | Requirement | Note |
|---|---|---|
| Maximum takeoff mass (MTOW) | 225 kg | 240 kg is the limit of the modules and the parachute, never exceed |
| Mass without battery | ≤ 182.4 kg (for 15 min); current estimate 196.3 kg | Pilot 85 kg + gear 2 kg; budget in 90 and section 12 |
| Battery mass | 28.7 kg in the current budget; ~42.6 kg for 15 min | Open question in 00 |
| Maximum thrust | 528 kg (4 × 132 kg) | T-Motor data for X-A16-24S |
| Thrust / weight | 2.35 by motors (528 / 225); ≈ 1.55 by battery peak power | Thrust is limited by the battery (30); with a 42.6 kg pack ≈ 1.9–2.0 |
| Load per axis in hover | ~56 kg (552 N), ~1485 rpm | 42% of axis maximum |
| Power | Hover ~31–34 kW, cruise ~24–26 kW | Estimate ±20% |
| Flight time | Target 15 min + 25% capacity reserve | Currently ~10 min (see 00, 10.2) |
| Horizontal speed | Cruise 60–70 km/h; maximum 100 km/h | Software limit in the FC; 30–40 km/h during testing |
| Vertical speed | Climb ≤ 2 m/s, descent ≤ 1.5 m/s | Protection against vortex ring state |
| Tilt angle | ≤ 25° | |
| Flight altitude | ≤ 30 m above surface | |
| Onboard bus voltage | 24S, 72–105 V | ESC limit 126 V |
| Single motor failure | Controlled flight and landing | Redundancy requirement, section 11 |
| Single power bus failure | Controlled landing on 4 propellers | Section 8 |

## 4. General layout and dimensions

Layout: coaxial X8, four axes with two propellers each, H-type frame, pilot semi-reclined in the center. The key layout requirement: no 1.6 m propeller disc crosses the pilot zone, with at least 250 mm clearance from the blade tip to the frame.

**Adopted layout: elongated "H", rotors in the pilot's plane (not above the helmet)**

| Parameter | Value |
|---|---|
| Propeller diameter | 1.6 m |
| Minimum blade tip to frame clearance | 250 mm |
| Frame width at boom attachment | 400 mm |
| Frame width at the pilot's shoulders | ~0.9 m |
| Central frame length | ~2.8 m |
| Rotor center spacing, lateral | 2.5 m (±1.25 m from the axis) |
| Rotor center spacing, longitudinal | 2.1 m (±1.05 m from the center) |
| Blade tip gap between adjacent rotors | 0.5 m |
| Boom reach from frame to rotor axis | 1.05 m |
| Overall size over blade tips | 4.1 × 3.7 m |

In plan view the central frame follows the outline of the discs: narrow (400 mm) at the booms and widened to ~0.9 m at the pilot's shoulders. The tapers between them run 250 mm from the propeller circles; the smallest clearance is at the corners of the wide section.

**Layout requirements**

- No part of the pilot's body extends beyond the frame outline. Side guards (mesh or panels) run along the wide section and tapers over the full height of the upper and lower propeller rotation zone.

- Side control sticks and the pilot's elbows stay within the 0.9 m width; legs within the 400 mm narrow section.

- Center of mass of the aircraft with pilot within ±20 mm of the geometric center of the rotors in plan.

- Batteries in the center, low, near the boom roots.

- Booms: 4 half-booms hinged near the frame (y ≈ 0.33 m from the centerline). The hinge-to-frame joint must be stiff (≥ ~70 kN·m/rad), otherwise the boom torsional frequency drops to ~14 Hz (see 10.2).

- Folding, Option C: front half-booms fold back, rear ones forward, folded modules stack one above the other, blades are locked parallel to the tube; transport size ~2.5 × 1.0 m. Hinge design is an open question (section 17, document 10).

- Module cant φ ≈ 5° forward (rotation about the tube axis), working value, a consequence of the 60–70 km/h cruise; plus the motors' own ±3° tilt within the module (see 10, 20).

- Landing gear height gives ≥ 0.45 m ground clearance for the lower propeller of the front axis (static; no shock absorbers).

**Vertical boom separation**

The front boom is mounted lower in the frame than the rear one (side view). In forward flight the wake of the front propellers is carried back and down, so the raised rear rotor works less in this wake and uses less power; the same approach is used on tandem helicopters (the CH-47 rear rotor is higher than the front).

| Parameter | Requirement |
|---|---|
| Rear boom height above front boom (Δh) | ≈ 450 mm (selected 2026-12-16; set by folding Option C, ≤ ~0.3 m is enough to clear the wake) |
| Ground clearance of the front axis lower propeller | ≥ 0.45 m (static), defines the landing gear height |
| Plan position | Unchanged: Δh does not affect the 250 mm clearances or the 4.1 × 3.7 m overall size |
| Center of mass | The ±20 mm requirement in plan still applies; vertical CG position between the front and rear boom planes |

- There is no gain in hover; the effect appears at roughly 5–15 m/s, when the front propellers' wake reaches the rear ones. The size of the gain is to be estimated by calculation or measured in testing, roughly a few percent of power in forward flight.

- In forward flight the aircraft pitches nose-down (10–15° adds another ~0.35–0.5 m of rear rotor height), so Δh strengthens this effect at lower speeds too.

- Near the ground the front (lower) propellers enter ground effect earlier: a nose-up moment is possible during landing and takeoff: at 0.45 m clearance the thrust of the front lower propeller rises by ~25%, the rear one (~0.9 m) by ~5% (Cheeseman–Bennett estimate). The controller compensates; to be checked on a tether (section 14).

- The frame design must give both booms equal mounting stiffness despite the different node heights.

## 5. Airframe structure

The airframe consists of a central welded 4130 truss and two lateral carbon booms (front and rear) with coaxial modules at the ends; there are no separate skids: the landing gear is the lower part of the truss with rubber feet. Frame mass is an open question: thin-wall 4130 ~17 kg or carbon with Al nodes ~11 kg (see 10.2); the mass budget currently carries 20 kg.

**Design loads**

| Case | Limit load | Ultimate (× 1.5) |
|---|---|---|
| Vertical load factor in flight | +2.5 g / −0.5 g | +3.75 g / −0.75 g |
| Thrust per axis | 132 kg (X-A16 maximum) | 198 kg |
| Hard landing | Vertical speed 2 m/s, 4 g on the landing gear | 6 g |
| Rollover on the ground | Side impact on a boom, 2 g | 3 g |
| Transport | 3 g vertical, 1 g lateral, booms folded | 4.5 g / 1.5 g |

**Materials**

| Item | Material | Requirements |
|---|---|---|
| Central truss, pilot cage | 4130 steel (normalized), tubes ~22–25 × 0.9–1.2 mm | TIG welding with ER70S-2 or ER80S-D2 filler; no post-weld heat treatment |
| Booms | Carbon tube Ø80 × 2.5 mm (for the X-A16 clamp), T700/epoxy prepreg, layup 0/±45/90 = 50/40/10, Tg ≥ 120–130 °C | 4 half-booms hinged near the frame; reach from hinge to module axis ≈ 0.92 m; tube tolerance Ø80 0/−0.1 |
| Boom attachment and folding fittings | 6061-T6 or 7075-T6, bolted joints only | No aluminium welding in load-bearing fittings |
| Landing gear | Lower part of the welded 4130 truss with small rubber feet (as on Jetson ONE, YIVTOL Zero); the feet act as shock absorbers | 2 m/s hard landing with ≤ 4 g (verify by drop test with ballast); foot compression included in the 0.45 m clearance |
| Fasteners | AN/NAS aircraft bolts, self-locking nuts or safety wire | No threaded joints without locking |

**Stiffness and vibration**

- Moment at the cantilever root: ~0.44 kN·m in hover, ~1.23 kN·m at maximum thrust (limit); ultimate × 1.875 (1.5 × 1.25 for the composite) ≈ 2.3 kN·m. Deflections in 10.1.

- Boom-with-module frequencies: bending ~16 Hz (below 1P in flight ≥ 19.7 Hz, supercritical design); torsion 34–40 Hz, in the window between 1P in cruise (~28 Hz) and 2P in hover (~49.5 Hz). 1P in hover ≈ 24.8 Hz (~1485 rpm). Torsion in the 16–30 Hz band is unacceptable; do not add braces or change the tube without recalculation (10.1).

- Verification: finite element analysis, then a tap test of the assembled frame with an accelerometer.

- Motor clamps and folding fittings must be free of play; tightening torque checked every 10 hours.

## 6. Cockpit and passive pilot safety

The pilot sits semi-reclined (seatback 30–40° from vertical) in a carbon seat inside a steel cage that protects against the propellers and rollover.

| Item | Requirement |
|---|---|
| Seat | Carbon shell ~2.2 kg; underneath, an energy-absorbing insert (crush foam or aluminium honeycomb) ≥ 50 mm thick |
| Energy absorption | Vertical load on the pilot's spine ≤ 15 g in a 3 m drop onto a hard surface (target, verify with a ballast dummy test) |
| Belts | Five-point, single quick-release buckle; cage attachment points designed for 9 g forward |
| Pilot cage | 4130 tubes around the head and shoulders; in a rollover the helmet does not touch the ground |
| Propeller protection | No part of the body can reach a propeller disc from the belted position |
| Helmet | Motorcycle or aviation helmet with a headset for audio warnings |
| Noise | Hearing protection: noise-cancelling headset (noise level estimate is an open question) |
| Egress | Leave the aircraft in ≤ 10 s after motor shutdown, without tools |
| Fire safety | Battery compartment separated from the pilot by a fireproof bulkhead; Li-ion firefighting means on site (large volume of water for cooling, fire blanket) |

**Ballistic parachute**

- Rocket-deployed, rated for MTOW ≥ 240 kg, mass 8–10 kg.

- Manual activation by the pilot; automatic activation is an open question.

- All motors shut down automatically before activation (interlock against the canopy entering the propellers).

- Minimum effective deployment altitude per manufacturer data; below it, only the seat and landing gear provide protection.

## 7. Propulsion

Four T-Motor X-A16-24S coaxial modules: in total 8 KV35 motors, 8 24S FOC 260 A ESCs and 8 EZ6324 propellers of 1.6 m diameter. Total maximum thrust 528 kg, propulsion mass 46.4–52.7 kg (11.61 or 13.18 kg per module per different T-Motor data; to be weighed).

| Parameter | Value (per axis) | Source |
|---|---|---|
| Motor / ESC / propeller | 2 × X-A16 KV35 / 2 × 24S FOC 260 A / 2 × EZ6324 | [T-Motor](https://shop.tmotor.com/products/x-a16-24-coaxial-uav-propulsion-system) |
| Rated thrust | 55–60 kg | T-Motor |
| Maximum thrust | 132 kg | [T-Motor selection guide](https://shop.tmotor.com/blog/heavy-lift-uav-propulsion-system-guide) |
| Mass with wires and propellers | 11.61 or 13.18 kg (13.2 used in calculations) | T-Motor (two different pages) |
| Mounting tube diameter | 80 mm | T-Motor |
| Recommended battery | 24–28S LiPo | T-Motor |
| Maximum ESC voltage | 126 V | T-Motor |
| Control protocol | DroneCAN / PWM | T-Motor |
| Protection | IPX5, −20…+55 °C | T-Motor |

**Requirements**

- Rotation: on each axis the upper and lower propellers spin in opposite directions; diagonal axes are mirrored so that all upper propellers together and all lower propellers together give zero net yaw moment.

- ESC control via DroneCAN with per-motor telemetry (current, rpm, temperature).

- Hover at no more than 60% of axis thrust; maximum continuous setting 80% for no longer than 30 s.

- Winding temperature in hover stays below the manufacturer's limit; monitored via telemetry with a pilot warning.

- Shortening the stock power wires is allowed only with the same gauge (8 AWG) and crimped lugs.

- Propellers: balanced before installation, edges inspected before every flight, replaced after any contact.

- Bench test of each axis before installation on the aircraft (section 14).

## 8. Electrical power system

Power is split into two independent 24S buses: bus A feeds the four upper motors, bus B the four lower ones. Losing one bus leaves 4 propellers with balanced yaw and ~55–60% of each axis's thrust, enough for a controlled landing.

**Architecture**

| Item | Bus A | Bus B |
|---|---|---|
| Loads | Upper motors of axes 1–4 | Lower motors of axes 1–4 |
| Battery | 24S, capacity and mass an open question (30) | 24S, capacity and mass an open question (30) |
| Main contactor | Yes, controlled by the emergency switch | Yes, controlled by the emergency switch |
| Precharge circuit | Yes | Yes |
| Fuse per motor | 4 | 4 |
| BMS | Separate | Separate |

- The buses are galvanically isolated; cross-feeding only through diodes to the avionics.

- The avionics are powered from both buses through DC-DC converters with a diode OR and have their own backup battery for ≥ 10 min.

**Battery**

| Parameter | Requirement |
|---|---|
| Chemistry | Li-ion 21700 high-drain (candidate Molicel P50B). Semi-solid-state cells (3C continuous) cannot sustain hover power, see 30 |
| Configuration | 24S per bus, parallel groups according to capacity |
| Voltage | 72–105 V (3.0–4.4 V per cell) |
| Pack specific energy | ~200 Wh/kg (P50B including enclosure, BMS, busbars) |
| Current | ≥ 5C continuous, ≥ 10C peaks for 10 s |
| Total current | ~390 A average, up to ~900 A peaks |
| Temperature | Operating 10–45 °C; below 10 °C, preheat before flight |
| Protection | Enclosure with fireproof bulkhead, venting to the outside, temperature sensors on every group |

**Wiring**

- Main runs: aluminium busbars or cable, copper only at connectors and end branches.

- Gauge sized for ≤ 30 °C rise above ambient at average current.

- Power cables run in tight (+/−) pairs, away from the GPS/compass.

- Locking connectors (AS150, EC8 or bolted power terminals), polarity cannot be reversed.

**Charging**

- Charge only off the aircraft or under BMS control, on a non-flammable surface, supervised.

- Balance every cycle; track cycles and internal resistance of each group.

## 9. Flight control system

Flight controller: CubePilot Cube Orange+ running ArduPilot (octaquad X8 frame), ESCs via DroneCAN. The pilot flies in stabilized modes; the pilot has no direct control of individual motor speeds.

**Sensors**

| Sensor | Purpose | Requirement |
|---|---|---|
| 3 × IMU (built into the Cube) | Attitude, angular rates | Vibration-isolated mount, vibration ≤ 30 m/s² |
| GNSS: Holybro H-RTK mosaic-H (primary, dual-antenna heading) + CubePilot Here4 (backup); RTK corrections not used | Position, velocity, heading | Anti-jamming and anti-spoofing (Septentrio); mosaic-H antennas spaced as far apart as possible (≥ 0.5 m); heading from GNSS, not the compass |
| Compass | Heading backup | Mounted ≥ 0.5 m from power cables, or disabled |
| Ainstein US-D1 radar (primary, 0.5–50 m) + LightWare LW20/C lidar (backup, 0.2–100 m), facing down | Height above surface | For landing and altitude hold |
| Holybro H-Flow optical flow (with ToF lidar up to 30 m) | Position hold near the ground without GNSS; GPS ↔ flow switching by a pilot switch | Works up to ~10 m height |
| Barometer | Altitude | Shielded from propeller downwash; ground effect compensation (GND_EFFECT_COMP) |
| ESC telemetry | Current, rpm, temperature of each motor | Via DroneCAN |

**Pilot controls**

- Left stick: throttle (vertical speed) and yaw; right stick: pitch and roll.

- Buttons: mode switch, "land here", position hold.

- Emergency motor cutoff switch under a protective cover, acting on the contactors independently of the controller.

- Parachute activation handle.

**Flight modes**

| Mode | Behaviour | Use |
|---|---|---|
| Loiter (position hold) | Sticks command velocity; released sticks mean hover in place | Primary |
| AltHold (altitude hold) | Attitude and altitude stabilization without GNSS | Backup on GNSS loss |
| Stabilize | Sticks command tilt angles, throttle commands thrust | Emergency, only after training |
| Land | Automatic descent ≤ 1 m/s with position hold | Emergency |

**Requirements**

- Firmware limits: speed ≤ 100 km/h (30–40 km/h during testing), tilt ≤ 25°, altitude ≤ 30 m, geofence.

- The slow response of 1.6 m propellers is accounted for in tuning: rate controllers are tuned first with ballast on a tether.

- On motor loss the controller redistributes thrust and alerts the pilot; on bus loss, automatic landing mode.

- Flight controller redundancy (a second independent controller) is an open question (section 17).

- ArduPilot is not certified for crewed aircraft; all responsibility for the configuration lies with the builder.

## 10. Avionics, communication, pilot indications

The pilot sees charge, altitude and the state of each motor on one display, and hears critical warnings in the helmet headset. The ground station receives the same telemetry in real time.

| Component | Function | Requirement |
|---|---|---|
| Pilot display (5–7") | Charge in % and minutes, altitude, vertical speed, mode, state of 8 motors, state of buses A/B | Sunlight-readable, powered from the avionics bus |
| Audio warnings | Low charge, overheating, motor/bus failure, GNSS loss, geofence breach | Voice messages in the headset, prioritized by criticality |
| External indicators | Ready for takeoff, motors armed | Visible to ground crew |
| Telemetry radio link | Data to the ground station | Range ≥ 1 km, frequencies permitted for use |
| Ground station | Flight monitoring, log recording | Laptop or tablet with Mission Planner / QGroundControl |
| Flight recorder | Controller log + ESC telemetry | All flights stored, analysis after every flight |
| Voice communication | Pilot ↔ ground observer | Headset with radio |
| Video camera | Recording of the flight and the pilot's view | For incident analysis |

**Warning thresholds (initial, to be refined)**

| Event | Warning | Action |
|---|---|---|
| Charge ≤ 35% | Amber | End the flight |
| Charge ≤ 25% | Red | Land immediately |
| Motor or ESC temperature above manufacturer limit −10 °C | Amber | Reduce load |
| Motor failure | Red | Land as soon as possible |
| Bus failure | Red | Automatic landing |
| GNSS loss | Amber | Switch to AltHold, land |

## 11. Failure analysis and redundancy (FMEA)

The aircraft survives the failure of any single motor, ESC or power bus. Loss of a whole axis (both motors) or of the flight controller is catastrophic, so its probability is reduced by design and inspection.

| Failure | Effect | Severity | Mitigation |
|---|---|---|---|
| One motor or ESC | Axis loses ~40–45% of thrust, yaw unbalanced | High | Thrust margin 2.35 by motors (≈ 1.55 by battery); thrust redistribution by the controller; tethered motor-cut test |
| Bus A or B | 4 propellers working, yaw balanced | High | Each bus's battery must alone supply hover power (~30–35 kW, ~400 A) for ≥ 2 min |
| Both motors of one axis | Uncontrolled rotation, fall | Catastrophic | Motors of one axis on different buses; bus A and B cables routed separately; parachute |
| Propeller failure | Vibration, loss of axis thrust, debris | Catastrophic | Preflight inspection; vibration detection with motor shutdown; cage protects the pilot |
| Flight controller | Loss of stabilization | Catastrophic | Backup power; 3 IMUs; backup controller is an open question |
| Battery overheating or fire | Loss of a bus, threat to the pilot | Catastrophic | BMS, temperature sensors, fireproof bulkhead, immediate landing |
| GNSS loss | No position or heading hold | Medium | Two receivers (primary with anti-jamming and anti-spoofing), optical flow with manual switching, AltHold mode |
| Compass interference from currents | Uncontrolled yaw, "toilet bowling" | High | Heading from GNSS (moving baseline), compass relocated or disabled |
| Avionics power loss | Loss of control | Catastrophic | Power from both buses through a diode OR + backup battery |
| Boom or folding fitting failure | Loss of an axis | Catastrophic | 1.5 factor, locks with visual check, life inspection |
| Vortex ring state | Sudden loss of thrust in fast descent | High | Descent limited to ≤ 1.5 m/s in firmware |
| Pilot error | Exceeding the envelope | High | Loiter as default mode, geofence, simulator training |

## 12. Mass budget and balance

The battery gets whatever is left up to the 225 kg MTOW after everything else. The detailed budget and actual weights are kept in [90 Budget and Procurement](90-budget-and-procurement.md); below is the 2026-12-16 estimate.

| Subsystem | Estimate, kg |
|---|---|
| Pilot | 85 |
| Helmet and gear | 2 |
| Propulsion, 4 X-A16-24S modules | 52.7 (or 46.4) |
| Half-booms Ø80 × 2.5 mm | 4.1 |
| Boom hinges × 4 | 5.0 |
| 4130 frame with fittings | 20 |
| Seat and belts | 3.5 |
| Galaxy GRS 4/240 parachute with attachment | 6.4 |
| Avionics, sensors, display (≤ 1 kg), controls | 3.5 |
| Power wiring, busbars, contactor, fuses | 6.0 |
| Fairings, guards | 3.0 |
| Mass growth reserve | 5.0 |
| **Total without battery** | **196.3** |
| **Battery (remainder)** | **28.7** |
| **Total** | **225** |

For 15 min of flight the mass without battery must be ≤ 182.4 kg, so ~13.9 kg must be cut. Candidates: modules, if they are really 11.61 kg (−6.3 kg); a lighter frame (carbon with Al nodes ~11 kg instead of 20 kg, revisiting the "4130 steel" decision); power wiring (−1 kg).

**Mass control rules**

- Every component is weighed before installation; the actual mass is entered in the table.

- Structural overweight is compensated by a smaller battery, not by raising MTOW: every extra kilogram costs ~18 s of flight.

- MTOW 240 kg (limit of the modules and the parachute) is an absolute limit the aircraft is never loaded to.

**Balance**

- Center of mass with pilot within ±20 mm of the geometric center of the rotors in plan; no axis carries more than 57 kg in hover.

- The seat position is adjustable fore/aft (±50 mm) for the pilot's height.

- Balance is checked by weighing on four scales (one under each landing gear foot) with the pilot in flight position.

- The pilot's static lean in flight shifts the center of mass; this is checked on a tether with movable ballast.

## 13. Energy budget and flight profile

Target profile: 2 min hover + 13 min cruise, 25% capacity reserve → ~8.3 kWh needed, battery ≈ 42.6 kg (P50B, ~24S19P, 456 cells). The current budget leaves 28.7 kg for the battery (≈ 24S13P, ~5.6 kWh) → ~10 min.

**Design assumptions** (to be refined on the test stand)

| Parameter | Value |
|---|---|
| Hover power | ~31–34 kW |
| Cruise power at 60–70 km/h | ~24–26 kW (estimate ±20%) |
| Usable capacity | 75% |
| P50B 24S13P peak power | ~64 kW short-term, ~37 kW continuous |

**Flight time by frame and module mass** (MTOW 225 kg, P50B, document 10.2)

| Frame | Module 13.18 kg | Module 11.61 kg |
|---|---|---|
| 4130 "standard" ~23.4 kg | ~8.7 min | ~11.0 min |
| 4130 thin-wall ~17.4 kg | ~10.9 min | ~13.2 min |
| Carbon + Al nodes ~11.3 kg | ~13.1 min | ~15.4 min |

**Rules**

- Take off only with ≥ 95% charge and cell temperature ≥ 15 °C.

- Planned flight time during the first 50 hours: no more than 8 min.

- In cold weather and gusty wind, flight time is reduced by 25%.

## 14. Test program

The pilot boards the aircraft only after it has passed all unmanned stages. Each stage ends with a pass criterion; a failed criterion sends the work back to the previous stage.

1.  **Single-axis test stand.** Thrust, current, rpm, temperature from 10% to 100% throttle; 10 min at hover thrust (~56 kg).

    - Criterion: actual efficiency and temperature within assumptions; mass table recalculated.

2.  **Battery testing.** Discharge of one bus at hover current and peak currents, monitoring heating and voltage sag.

    - Criterion: one bus holds hover power for 2 min without overheating.

3.  **Static frame testing.** Boom loading up to 1.5 × maximum thrust, tap test for natural frequencies, landing gear drop with ballast.

    - Criterion: no permanent deformation; bending ~16 Hz, boom-with-module torsion 34–40 Hz (see 10.1).

4.  **Assembled aircraft on the ground.** All motors run with the aircraft tied down; vibration, compass interference, emergency switch.

    - Criterion: IMU vibration ≤ 30 m/s², the emergency switch stops all motors in < 1 s.

5.  **Tethered hover with 88 kg ballast.** Controller tuning, cutting one motor and one bus in flight, shifting ballast.

    - Criterion: stable hover and controlled landing after each failure.

6.  **Free unmanned flights with ballast.** Controlled from the ground, expanding the envelope: altitude, speed, wind, full discharge to 20%.

    - Criterion: ≥ 10 flight hours without incidents; flight time confirmed.

7.  **Pilot on a tether.** Hover at 1–2 m over a soft surface, observer with a duplicate emergency switch.

8.  **Free piloted flights.** First 50 hours: up to 5 m altitude and up to 8 min; envelope expanded gradually.

All stages are documented: controller logs, video, a report with date and result.

## 15. Operation and maintenance

Every flight starts with a preflight inspection per checklist; scheduled maintenance is based on flight hours and battery cycles.

**Preflight checklist**

- [ ] Propellers: no cracks, edge chips or play on the shaft

- [ ] Booms and folding fittings locked, lock indicators in the "locked" position

- [ ] Motor clamps not shifted (witness marks)

- [ ] Power connectors locked, no signs of heating

- [ ] Both buses charged ≥ 95%, cell voltage spread ≤ 20 mV, temperature ≥ 15 °C

- [ ] Parachute: safety pin removed, repack date not exceeded

- [ ] Belts and buckle, helmet, headset

- [ ] Controller: no errors before arming, GNSS 3D fix, dual-antenna heading correct, geofence active

- [ ] Emergency switch checked on the ground

- [ ] Site clear within a 20 m radius, observer in place, firefighting means nearby

- [ ] Wind and weather within the limitations of section 1

**Scheduled maintenance**

| Interval | Work |
|---|---|
| After every flight | Log analysis: vibration, temperatures, motor imbalance; propeller inspection |
| Every 10 hours | Tightening torques of all load-bearing joints; weld inspection |
| Every 50 hours | Dye penetrant inspection of truss welds; motor bearings per manufacturer schedule |
| Every 50 battery cycles | Capacity and internal resistance measurement; replace at > 20% capacity loss |
| After any hard contact | Replace propellers, NDT of booms and landing gear |
| Annually | Parachute repack per manufacturer requirements |

**Storage**

- Batteries removed, 40–60% charge, in a fireproof container, at 10–25 °C.

- Aircraft with booms folded, propellers secured against rotation.

**Logs**: flight hours of the aircraft and of each motor, cycles of each battery, all defects and replacements.

## 16. Bill of materials (BOM) and cost budget

Indicative budget: $28–42k including a 15% reserve. The X-A16 price is from the T-Motor store; the rest are rough estimates with unverified prices that need refinement.

| Group | Contents | Qty | Cost, USD |
|---|---|---|---|
| Propulsion | [T-Motor X-A16-24S](https://shop.tmotor.com/products/x-a16-24-coaxial-uav-propulsion-system) (2 motors, 2 ESCs, 2 propellers) | 4 | 8,572 |
| Battery | Li-ion 21700 (candidate P50B), capacity an open question, 2 buses | 1 set | 6,000–8,500 |
| Parachute | Ballistic, rocket-deployed, MTOW ≥ 240 kg | 1 | 3,000–5,000 |
| Airframe | 4130 tubes, Ø80 carbon tubes, 6061/7075 fittings, landing gear, AN/NAS hardware | 1 set | 1,500–2,500 |
| Avionics | Cube Orange+, GNSS mosaic-H + Here4, US-D1 radar, LW20/C lidar, H-Flow, telemetry, display, camera | 1 set | 1,500–2,500 |
| Electrical | 2 contactors, 2 BMS, fuses, busbars, connectors, DC-DC, backup battery | 1 set | 1,500–2,500 |
| Cockpit | Carbon seat, crush foam, 5-point belts, control sticks | 1 set | 500–1,000 |
| Charging | 24S balancing charger, fireproof container | 1 set | 1,000–2,000 |
| Test equipment | Thrust stand, tether, 88 kg ballast, accelerometer | 1 set | 1,000–2,000 |
| **Total** | | | **24,600–36,600** |
| 15% reserve | Propeller replacement, shipping, customs duties, mistakes | | 3,700–5,500 |
| **With reserve** | | | **28,300–42,100** |

Component masses of the same items are kept in the mass table (section 12).

## 17. Risks and open questions

The largest risk is overweight combined with lower-than-expected actual propeller efficiency: together they can cut flight time to 8–10 min.

**Risks**

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Structural mass exceeds budget by 5–10 kg | High | −1.5–3 min of flight | Weigh every part, 2 kg reserve in the budget |
| Actual efficiency < 7.3 g/W | Medium | Shorter flight time, higher temperature | Single-axis stand test before buying the battery |
| Battery cannot sustain peak currents (semi-solid-state rejected) | Medium | Voltage sag, overheating | Single-bus discharge test; fallback is LiPo |
| Boom resonance | Medium | Vibration, IMU glitches, fatigue | Calculation and tap test before the first flight |
| Sluggish stabilization due to large propeller inertia | Medium | Oscillation, poor gust response | Tuning on a tether, wind limits |
| Regulatory ban on flying | Medium | Project stopped | Inquiry to the State Aviation Service before buying components |
| Supply delays and customs restrictions | Medium | Schedule slip | Order the propulsion system first |

**Open questions**

- [x] Hinge location: near the frame, Option C (2026-12-16). Still open: hinge design; candidate is a 7075 agricultural-drone hinge, awaiting the supplier's specification (document 10).

- [ ] Battery chemistry and supplier: purchased packs or in-house assembly from cells?

- [ ] Backup flight controller: needed or not, and how to switch between controllers?

- [ ] Parachute model, its minimum deployment altitude, and whether automatic activation is needed?

- [ ] Noise level in the cockpit and at 30 m.

- [ ] Aircraft classification and approval procedure in Ukraine (section 2).

- [ ] Adjustable seat, or fixed for a single pilot?

- [x] Δh ≈ 450 mm (2026-12-16). Still open: cant φ ≈ 5° and its effect on the clearance of the front lower propeller (document 10).

## Sources

- [T-Motor X-A16-24S product page](https://shop.tmotor.com/products/x-a16-24-coaxial-uav-propulsion-system)

- [T-Motor heavy-lift UAV propulsion system selection guide](https://shop.tmotor.com/blog/heavy-lift-uav-propulsion-system-guide)
