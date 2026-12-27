# Octet eVTOL Technical Specification

_Living document, updated as the project progresses. Original dated 2026-12-15; numbers synchronized with document 00 on 2026-12-21; the steel boom center section (document 10.3) added on 2026-12-22. If a number here differs from [00 Baseline Parameters and Decisions](00-baseline-parameters-and-decisions.md), the number in 00 is correct._

## 1. General information and purpose

The Octet aircraft (name chosen 2026-12-27) is a private single-seat crewed eVTOL multicopter (coaxial X8 layout, H-type frame) for recreational low-altitude flight. Commercial use, passenger carriage and flight over people are not intended.

**Use cases**

- Short flights of 10–15 min within visual line of sight from a level site without vegetation (landing on grass only in an emergency).

- Hovering and moving at up to 10–30 m above water, a field or another soft surface.

- Transport to the flying site on a trailer with the booms folded.

**Operating limitations (design)**

| Parameter | Value |
|---|---|
| Crew | 1 pilot, up to 85 kg (up to 88 kg with gear) |
| Conditions | Daytime only, visual meteorological conditions, no precipitation |
| Wind | Up to 8 m/s, gusts up to 10 m/s (to be refined by testing) |
| Temperature | 0 to +35 °C (limited by the battery) |
| Height above the surface | No more than 30 m; the first 50 hours up to 5 m |
| Site | Level only, no vegetation, sand or small stones; landing on grass only in an emergency |
| Flight area | Unpopulated, away from settlements and airspace restrictions |
| Prohibited | Flight over people, at night, in icing, with a passenger |

## 2. Regulatory basis and requirements

The aircraft has no type certificate; its status and the procedure for flight approval in Ukraine must be clarified with the State Aviation Service before the first piloted flight.

- [ ] Determine the classification: amateur-built aircraft / ultralight / experimental aircraft.

- [ ] Clarify the requirements for registration, technical inspection and pilot approval.

- [ ] Coordinate the flight area, taking into account martial law restrictions and coordination with air defense.

- [ ] Third-party liability insurance.

**Design references (not mandatory)**

- USA: FAA Part 103 (ultralight), empty weight up to 254 lb (~115 kg); some single-seat eVTOLs fly in this class. Our aircraft with its battery (~140 kg without the pilot) does not fit this limit, so it is only a reference.

- EASA SC-VTOL, special conditions for VTOL; useful as a source of requirements for fault tolerance and failure analysis.

- ASTM F3264 / F2245, load and test methods for light aircraft.

Note: all design margins in this specification follow light aircraft engineering practice and do not demonstrate compliance with any standard.

## 3. Main performance characteristics

MTOW 225 kg (fixed in 00). Target: 15 min of flight (2 min hover + 13 min cruise, 25% reserve); the current mass budget gives ~9 min, so mass outside the battery must be cut (sections 12–13). Calculated values will be refined by bench tests.

| Characteristic | Requirement | Note |
|---|---|---|
| Maximum takeoff mass (MTOW) | 225 kg | 240 kg is the limit of the modules and the parachute; do not exceed |
| Mass without battery | ≤ 182.4 kg (for 15 min); current estimate 198.9 kg | Pilot 85 kg + 2 kg gear; budget in 90 and section 12 |
| Battery mass | 26.1 kg per the current budget; ~42.6 kg for 15 min | Open question in 00 |
| Maximum thrust | 528 kg (4 × 132 kg) | T-Motor data for X-A16-24S |
| Thrust-to-weight | 2.35 by the motors (528 / 225); ≈ 1.55 by battery peak power | Thrust is limited by the battery (30); with a 42.6 kg pack ≈ 1.9–2.0 |
| Load per axis in hover | ~56 kg (552 N), ~1485 rpm | 42% of the axis maximum |
| Power | Hover ~31–34 kW, cruise ~24–26 kW | ±20% estimate |
| Flight time | Target 15 min + 25% capacity reserve | Currently ~9 min (see 00, 10.2) |
| Horizontal speed | Cruise 60–70 km/h; maximum 100 km/h | Software limit in the FC; 30–40 km/h during tests |
| Vertical speed | Climb ≤ 2 m/s, descent ≤ 1.5 m/s | Protection against vortex ring state |
| Bank angle | ≤ 25° | |
| Flight altitude | ≤ 30 m above the surface | |
| Onboard voltage | 24S, 72–105 V | ESC limit 126 V |
| Single motor failure | Controlled flight and landing | Redundancy requirement, section 11 |
| Single power bus failure | Controlled landing on 4 propellers | Section 8 |

## 4. General layout and dimensions

Layout: coaxial X8, four axes with two propellers each, H-type frame, pilot semi-reclined in the center. The main layout requirement: no 1.6 m propeller disk crosses the pilot zone, with at least 250 mm clearance from the blade tip to the frame.

**Adopted layout: elongated "H", rotors in the pilot's plane (not above the helmet)**

| Parameter | Value |
|---|---|
| Propeller diameter | 1.6 m |
| Minimum clearance from blade tip to frame | 250 mm |
| Frame width at the boom mounts | 400 mm |
| Frame width at the pilot's shoulders | ~0.9 m |
| Length of the central frame | ~2.8 m |
| Lateral distance between rotor centers | 2.5 m (±1.25 m from the centerline) |
| Longitudinal distance between rotor centers | 2.1 m (±1.05 m from the center) |
| Gap between blade tips of adjacent rotors | 0.5 m |
| Boom reach from the frame to the rotor axis | 1.05 m |
| Overall size over the blade tips | 4.1 × 3.7 m |

In plan, the central frame follows the contour of the disks: narrow (~320 mm) at the booms and widened in the cockpit to 650 mm at the top and 500 mm at the bottom (between tube axes). The tapers between them pass ~250 mm from the propeller circles, which is the smallest clearance.

**Layout requirements**

- No part of the pilot's body extends beyond the frame outline. Along the wide part and the tapers there are side guards (mesh or panels) over the full height of the upper and lower propeller rotation zone.

- The side control sticks and the pilot's elbows are within the 0.9 m width; the legs are in the narrow 400 mm part.

- The center of mass of the aircraft with the pilot is within ±20 mm of the geometric center of the rotors in plan.

- Batteries are in the center, low, near the boom roots.

- Booms: 4 half-booms on hinges next to the frame (y ≈ 0.30 m from the plane of symmetry). The hinge-to-frame joint must be stiff (≥ ~70 kN·m/rad), otherwise the boom torsional frequency drops to ~14 Hz (see 10.2).

- The center section of each boom (between the hinges, ±300 mm from the centerline, 580 mm long) is a 4130 steel tube 3″ × 0.049″ (Ø76.2 × 1.24 mm), welded to the frame under the upper longerons; its axis is ≈52 mm below the longeron axis. The center section is not removable; only the carbon half-booms fold (decision 2026-12-22, see 10.3).

- Folding, Option C: front half-booms fold back, rear ones forward, folding angle 84.5° at the front and 71.6° at the rear, the front boom first, propellers held by soft inserts; transport width ~1.50 m (decision 2026-12-26, 10.10). Purchased hinge, 7075 for Ø80 (decision 2026-12-25); our own test of a sample is required before flight (10.4).

- Module cant φ ≈ 5° forward (rotation about the tube axis), working version, a consequence of the 60–70 km/h cruise; plus the motors' own ±3° tilt inside the module, converging toward the aircraft center (see 10, 20).

- The landing gear height gives the front axis lower propeller a ground clearance of ≈ 0.25 m (static; no shock absorbers). Takeoff and landing only from a level site without vegetation.

**Vertical separation of the booms**

The front boom is mounted lower in the frame than the rear one (side view). In forward flight the wake of the front propellers is carried back and down, so a raised rear rotor works less in that wake and uses less power; the same approach is used on tandem helicopters (the CH-47 rear rotor is higher than the front one).

| Parameter | Requirement |
|---|---|
| Height of the rear boom above the front (Δh) | 190 mm (decision 2026-12-26, was 450; margin to the front propeller wake at 100 km/h ~40 mm instead of 160, to be checked in flight) |
| Ground clearance of the front axis lower propeller | ≈ 0.25 m (static); boom axes: front 0.53 m, rear 0.72 m (2026-12-26) |
| Position in plan | Unchanged: Δh does not affect the 250 mm clearances or the 4.1 × 3.7 m overall size |
| Center of mass | The ±20 mm requirement in plan remains; vertical CG position between the planes of the front and rear booms |

- There is no gain in hover; the effect appears at roughly 5–15 m/s, when the front propeller wake reaches the rear ones. Estimate the gain by calculation or measure it in testing; roughly a few percent of power in forward flight.

- In forward flight the aircraft pitches nose down (10–15° adds another ~0.35–0.5 m of rear rotor height), so Δh strengthens this effect at lower speeds too.

- Near the ground the front (lower) propellers enter ground effect earlier: a nose-up moment is possible on landing and takeoff: the center of the front lower propeller is 0.37 m above the ground and its thrust rises by roughly ~40%, the rear lower one (0.82 m) by ~6% (Cheeseman–Bennett formula by center height; for the front one this is already beyond its accuracy, z/R < 0.5; the effect is smaller for the upper propellers). The controller compensates for it; check on the tether (section 14).

- The frame design must give both booms the same mounting stiffness despite the different node heights.

## 5. Airframe structure

The airframe consists of a central welded 4130 space frame and two transverse booms (front and rear) with coaxial modules at the ends: the center of each boom is a steel tube welded to the frame, the outer parts are folding carbon half-booms; there are no separate skids, the landing gear is formed by the lower part of the frame with rubber pads. Frame mass from the 3D model 21.7 kg (2026-12-26, without welds; breakdown in document 10), included in the mass budget.

**Design loads**

| Case | Limit load | Ultimate (× 1.5) |
|---|---|---|
| Vertical load factor in flight | +2.5 g / −0.5 g | +3.75 g / −0.75 g |
| Thrust per axis | 132 kg (X-A16 maximum) | 198 kg |
| Hard landing | Vertical speed 0.9 m/s, 4 g on the landing gear | 6 g |
| Ground rollover | Side impact on a boom, 2 g | 3 g |
| Transport | 3 g vertical, 1 g lateral, booms folded | 4.5 g / 1.5 g |

**Materials**

| Component | Material | Requirements |
|---|---|---|
| Central frame, pilot cage | 4130 steel (normalized), tubes ~22–25 × 0.9–1.2 mm | TIG welding with ER70S-2 or ER80S-D2 filler; no post-weld heat treatment |
| Booms, outer sections | Carbon tube Ø80 × 2.5 mm (for the X-A16 clamp), T700/epoxy prepreg, layup 0/±45/90 = 50/40/10, Tg ≥ 120–130 °C | 4 half-booms on hinges next to the frame; reach from the hinge to the module axis ≈ 0.95 m; Ø80 tube tolerance 0/−0.1 |
| Booms, center section | 4130 steel, tube 3″ × 0.049″ (Ø76.2 × 1.24 mm), 580 mm, joints at ±300 mm | Welded to the longerons through double 4130 gussets 2 × 0.9 mm; V-struts, braces and crossed ties between the sides ¾″ × 0.035″; a ¾″ diagonal in each of the nose and tail end frames (10.9). Weld in a jig, machine the hinge fits after welding. Before flight: FEA and a fatigue check of the weld around the tube (10.3) |
| Boom folding joints (hinges) | 6061-T6 or 7075-T6 on bolts; the inner half may be steel, welded to the center tube | Purchased 7075 hinge for Ø80 with a 76.2 → 80 mm adapter sleeve selected; accept after testing a sample (10.4). No aluminum welding in load-bearing joints |
| Landing gear | Four rubber pads Ø50 × 80 mm under the lower 4130 frame tubes, no separate skids | Landing up to 0.9 m/s with ≤ 4 g while the propellers carry 2/3 of the weight (verify by a drop test with ballast); auto-landing 0.5 m/s; the pads compress ~8 mm standing and up to ~26 mm on landing |
| Fasteners | AN/NAS aircraft bolts, self-locking nuts or safety wire | No threaded joint without locking |

**Stiffness and vibration**

- Moment at the cantilever root: ~0.44 kN·m in hover, ~1.23 kN·m at maximum thrust (limit); ultimate × 1.875 (1.5 × 1.25 for the composite) ≈ 2.3 kN·m. Deflections in 10.1.

- Boom-with-module frequencies: bending ~16 Hz (below 1P in flight ≥ 19.7 Hz, supercritical design); torsion 34–40 Hz, in the window between 1P in cruise (~28 Hz) and 2P in hover (~49.5 Hz). 1P in hover ≈ 24.8 Hz (~1485 rpm). Torsion in the 16–30 Hz range is unacceptable; do not add braces or change the tube without recalculation (10.1).

- Boom-to-frame joint (simplified beam model, 10.3): stress in the center tube ~230 MPa at limit load (×1.5 ≈ 340 MPa, 4130 yield ~517 MPa, less near the welds); rotational stiffness about the boom axis ≈ 230 kN·m/rad versus ≥ 70 required. The critical case is full thrust on one side of the boom and none on the other.

- Verification: finite element analysis, then a tap test of the assembled frame with an accelerometer.

- Motor clamps and folding joints must have no play; check tightening torques every 10 hours.

## 6. Cockpit and passive pilot safety

The pilot sits semi-reclined (seat back 30–40° from vertical) in a carbon seat inside a steel cage that protects against the propellers and rollover.

| Element | Requirement |
|---|---|
| Seat | Carbon shell ~2.2 kg; under it an energy-absorbing insert (crush foam or aluminum honeycomb) ≥ 50 mm thick |
| Energy absorption | Vertical load on the pilot's spine ≤ 15 g in a fall from 3 m onto a hard surface (target, verify by testing with a ballast dummy) |
| Belts | Five-point, with a single quick-release buckle; attachment points to the cage designed for 9 g forward |
| Pilot cage | Transverse 4130 roll hoop 1¼″ × 0.049″ behind the head, top at 1.28 m, R150 bends, with two struts and two braces (10.6); in a rollover the helmet does not touch the ground provided the seat back is reclined at least 35°. If needed, two straight tubes can be welded on forward to the front cockpit cross tube |
| Cockpit sides | On each side a 4130 ¾″ × 0.035″ V-brace with the apex on the lower tube in the middle of the cockpit (x = 0) and two uprights; frame torsion ~491 N·m/° (10.5). If the frame needs more torsional stiffness, two ¾″ × 0.035″ braces are welded behind the pilot's back (+0.66 kg, ~577 N·m/°, sketch in 10.5) |
| Equipment mounting | Four ¾″ × 0.035″ cross tubes: three on the floor (x = −0.10, +0.22 and +0.70 m) and one under the toes (x ≈ +0.90 m, z 0.39). They carry the two batteries, the seat and the foot tray (10.7) |
| Propeller protection | No part of the body can reach a propeller disk from the strapped-in position |
| Helmet | Motorcycle or aviation helmet, with a headset for audio warnings |
| Noise | Hearing protection: noise-canceling headset (noise level estimate is an open question) |
| Egress | Leave the aircraft within ≤ 10 s after the motors are switched off, without tools |
| Fire safety | The battery compartment is separated from the pilot by a fire-resistant bulkhead; on site, Li-ion extinguishing means (a large volume of water for cooling, a fire blanket) |

**Ballistic parachute**

- Rocket deployment, rated for MTOW ≥ 240 kg, mass 8–10 kg.

- Manual activation by the pilot; automatic activation is an open question.

- All motors are switched off automatically before activation (interlock against the canopy getting into the propellers).

- The minimum effective deployment altitude is taken from the manufacturer's data; below it only the seat and landing gear provide protection.

## 7. Propulsion

Four coaxial T-Motor X-A16-24S modules: in total 8 KV35 motors, 8 × 24S FOC 260A ESCs and 8 EZ6324 propellers 1.6 m in diameter. Total maximum thrust 528 kg, propulsion mass 52.7 kg (13.18 kg ±2% per module per T-Motor; weigh on receipt).

| Parameter | Value (per axis) | Source |
|---|---|---|
| Motor / ESC / propeller | 2 × X-A16 KV35 / 2 × 24S FOC 260A / 2 × EZ6324 | [T-Motor](https://shop.tmotor.com/products/x-a16-24-coaxial-uav-propulsion-system) |
| Rated thrust | 55–60 kg | T-Motor |
| Maximum thrust | 132 kg | [T-Motor, selection guide](https://shop.tmotor.com/blog/heavy-lift-uav-propulsion-system-guide) |
| Mass with wires and propellers | 13.18 kg ±2%; 8 AWG wires 2.4 m each | [T-Motor](https://www.ligpower.com/product/x-a16-24s-uav-propulsion-system.html) |
| Mounting tube diameter | 80 mm | T-Motor |
| Recommended battery | 24–28S LiPo | T-Motor |
| Maximum ESC voltage | 126 V | T-Motor |
| Control protocol | DroneCAN / PWM | T-Motor |
| Protection | IPX5, −20…+55 °C | T-Motor |

**Requirements**

- Rotation: on each axis the upper and lower propellers spin in opposite directions; upper propellers (top view): front left and rear right clockwise, front right and rear left counterclockwise; the lower ones the opposite. This way all upper propellers together and all lower propellers together give zero net yaw moment.

- Module orientation (fixed 2026-12-25): the propeller planes of each pair converge toward the aircraft center; the front pairs converge rearward, the rear pairs forward. Diagram and directions in document 20.

- ESC control via DroneCAN with telemetry (current, rpm, temperature) for each motor.

- Hover at no more than 60% of axis thrust; maximum continuous setting 80% for no longer than 30 s.

- Winding temperature in hover does not exceed the manufacturer's limit; monitored via telemetry, with a warning to the pilot.

- Shortening the stock power wires is allowed only with the same cross-section (8 AWG) and crimped lugs.

- Propellers: balanced before installation, edges inspected before every flight, replaced after any contact.

- Bench test of each axis before installation on the aircraft (section 14).

## 8. Electrical power system

Power is split into two independent 24S buses: bus A feeds the four upper motors, bus B the four lower ones. Failure of one bus leaves 4 propellers with balanced yaw and ~55–60% of the thrust of each axis, enough for a controlled landing.

**Architecture**

| Element | Bus A | Bus B |
|---|---|---|
| Loads | Upper motors of axes 1–4 | Lower motors of axes 1–4 |
| Battery | 24S, capacity and mass an open question (30) | 24S, capacity and mass an open question (30) |
| Main contactor | Yes, controlled by the emergency switch | Yes, controlled by the emergency switch |
| Precharge circuit | Yes | Yes |
| Fuse per motor | 4 | 4 |
| BMS | Separate | Separate |

- The buses are not galvanically connected; cross-feeding only through diodes to the avionics.

- The avionics are powered from both buses through DC-DC converters with diode OR and have their own backup battery for ≥ 10 min.

**Battery**

| Parameter | Requirement |
|---|---|
| Chemistry | High-drain Li-ion 21700 (candidate Molicel P50B). Semi-solid-state cells (3C continuous) cannot deliver hover power, see 30 |
| Configuration | 24S per bus, parallel groups by capacity |
| Voltage | 72–105 V (3.0–4.4 V per cell) |
| Pack specific energy | ~200 Wh/kg (P50B with enclosure, BMS, busbars) |
| Current | ≥ 5C continuous, ≥ 10C in 10 s peaks |
| Total current | ~390 A average, up to ~900 A peak |
| Temperature | Operating 10–45 °C; below 10 °C, preheat before flight |
| Protection | Enclosure with a fire-resistant bulkhead, venting to the outside, temperature sensors on each group |

**Wiring**

- Main runs: aluminum busbars or cable, copper only at connectors and end branches.

- Stock motor wires, 8 AWG, 2.4 m each, not extended. Battery-to-power-unit cables 50 mm² (calculation in 30).

- The cross-section is sized for heating ≤ 30 °C above ambient at average current.

- Power cables run in tight pairs (+/−), away from the GPS/compass: ≤ 12 mm between conductor axes, preferably twisted, including the loop at the hinge.

- Power cables do not pass under or over the Cube; they cross to the other side along the floor cross tubes; ≥ 100 mm from the power busbars to the Cube.

- The + and − busbars in the power units are stacked with an insulator between them; the frame is not used as a current conductor.

- Signal wires separate from power wires, crossing at right angles.

- Two 24S batteries (≈13.0 kg each): A under the shins (x ≈ +0.55 m), B under the seat (x ≈ −0.15 m). Light electronics (~1 kg) in the nose (10.7).
- The two power units (buses A and B) are near the aircraft center, on either side of the Cube, between the batteries.

- Locking connectors (AS150, EC8 or bolt-on power terminals), with no possibility of reversing polarity.

**Charging**

- Charging only off the aircraft or under BMS control, on a non-flammable surface, supervised.

- Balancing every cycle; tracking of cycles and internal resistance of each group.

## 9. Flight control system

Flight controller: CubePilot Cube Orange+ running ArduPilot (octaquad X8 frame), ESCs via DroneCAN. The pilot flies in stabilized modes; the pilot has no direct control of individual motor speeds.

**Sensors**

| Sensor | Purpose | Requirement |
|---|---|---|
| 3 × IMU (built into the Cube) | Attitude, angular rates | Vibration-isolated mounting, vibration ≤ 30 m/s² |
| GNSS: Holybro H-RTK mosaic-H (primary, dual-antenna heading) + CubePilot Here4 (backup); RTK corrections not used | Position, velocity, heading | Jamming and spoofing protection (Septentrio); mosaic-H antennas spaced as widely as possible (≥ 0.5 m); heading taken from GNSS, not the compass |
| RM3100 compass in the Here4 | Heading backup | On a non-magnetic mast 100–150 mm above the roll hoop, ≥ 0.5 m from power cables; the Cube's internal compass is not used |
| Ainstein US-D1 radar (primary, 0.5–50 m) + LightWare LW20/C lidar (backup, 0.2–100 m), pointing down | Height above the surface | For landing and altitude hold |
| Holybro H-Flow optical flow (with a ToF lidar up to 30 m) | Position hold near the ground without GNSS; GPS ↔ flow switching by a pilot toggle | Works up to ~10 m height |
| Barometer | Altitude | Shielded from propeller downwash; ground effect compensation (GND_EFFECT_COMP) |
| ESC telemetry | Current, rpm, temperature of each motor | Via DroneCAN |

**Pilot controls**

- Left stick: throttle (vertical speed) and yaw; right stick: pitch and roll.

- Buttons: mode switch, "land here", position hold.

- Emergency motor cutoff switch under a guard, acting on the contactors independently of the controller.

- Parachute activation handle.

**Flight modes**

| Mode | Behavior | Use |
|---|---|---|
| Position hold (Loiter) | Sticks command velocity; released sticks give hover in place | Primary |
| Altitude hold (AltHold) | Attitude and altitude stabilization without GNSS | Backup on GNSS loss |
| Stabilize | Sticks command tilt angles, throttle commands thrust | Emergency, only after training |
| Land | Automatic descent ≤ 0.5 m/s with position hold | Emergency |

**Requirements**

- Firmware limits: speed ≤ 100 km/h (30–40 km/h during tests), tilt ≤ 25°, altitude ≤ 30 m, geofence.

- The slow response of 1.6 m propellers is accounted for in tuning: the speed controllers are first tuned with ballast on the tether.

- On motor loss the controller redistributes thrust and alerts the pilot; on bus loss, automatic landing mode.

- Controller redundancy (a second independent controller) is an open question (section 17).

- ArduPilot is not certified for crewed aircraft; all responsibility for the configuration lies with the builder.

## 10. Avionics, communication, pilot indication

The pilot sees the charge, height and the status of each motor on one display, and hears critical warnings in the helmet headset. The ground station receives the same telemetry in real time.

| Component | Function | Requirement |
|---|---|---|
| Pilot display (8") | Always: charge in % and minutes, bus A/B voltage, height above ground, vertical speed, ground speed, status of the 8 motors and thrust margin, mode, position source, alarm line. Everything else only when out of limits | Sunlight-readable, powered from the avionics bus |
| Audio warnings | Low charge, overheating, motor/bus failure, GNSS loss, geofence exit | Voice messages in the headset, prioritized by criticality |
| External indicators | Ready for takeoff, motors armed | Visible to ground crew |
| Telemetry radio link | Data to the ground station | Range ≥ 1 km, frequencies permitted for use |
| Ground station | Flight monitoring, log recording | Laptop or tablet with Mission Planner / QGroundControl |
| Flight recorder | Controller log + ESC telemetry | All flights stored, analysis after every flight |
| Voice communication | Pilot ↔ ground observer | Headset with a radio |
| Video camera | Recording the flight and the pilot's view | For incident analysis |

**Warning thresholds (initial, to be refined)**

| Event | Warning | Action |
|---|---|---|
| Charge ≤ 35% | Yellow | End the flight |
| Charge ≤ 25% | Red | Land immediately |
| Motor or ESC temperature above the manufacturer's limit −10 °C | Yellow | Reduce load |
| Motor failure | Red | Land as soon as possible |
| Bus failure | Red | Automatic landing |
| GNSS loss | Yellow | Switch to AltHold, land |

## 11. Failure analysis and redundancy (FMEA)

The aircraft survives the failure of any single motor, ESC or one power bus. Loss of a whole axis (both motors) or of the flight controller is catastrophic, so its probability is reduced by design and inspections.

| Failure | Consequence | Severity | Measures |
|---|---|---|---|
| One motor or ESC | The axis loses ~40–45% of thrust, yaw unbalanced | High | Thrust margin 2.35 by the motors (≈ 1.55 by the battery); thrust redistribution by the controller; motor shutdown test on the tether |
| Bus A or B | 4 propellers keep working, yaw balanced | High | Each bus's battery must on its own provide hover power (~30–35 kW, ~400 A) for ≥ 2 min |
| Both motors of one axis | Uncontrolled rotation, fall | Catastrophic | The motors of one axis on different buses; bus A and B cables routed separately; parachute |
| Propeller breakage | Vibration, loss of axis thrust, debris | Catastrophic | Preflight inspection; vibration detection with motor shutdown; the cage protects the pilot |
| Flight controller | Loss of stabilization | Catastrophic | Backup power; 3 IMUs; a backup controller is an open question |
| Battery overheating or fire | Loss of a bus, danger to the pilot | Catastrophic | BMS, temperature sensors, fire-resistant bulkhead, immediate landing |
| GNSS loss | No position and heading hold | Medium | Two receivers (the primary with jamming and spoofing protection), optical flow with manual switching, AltHold mode |
| Compass disturbance from currents | Uncontrolled yaw, "toilet bowling" | High | Heading from GNSS (moving baseline), the Cube's internal compass disabled, backup Here4 mounted remotely |
| Loss of avionics power | Loss of control | Catastrophic | Power from both buses via diode OR + backup battery |
| Failure of a boom or folding joint | Loss of an axis | Catastrophic | Factor 1.5, locks with visual check, periodic inspection |
| Crack in the weld of the boom center tube | Loss of stiffness, then loss of an axis | Catastrophic | FEA and fatigue testing, dye penetrant inspection of the weld on the frame schedule, repair only by welding |
| Vortex ring state | Sudden loss of thrust in a fast descent | High | Descent limited to ≤ 1.5 m/s in the firmware |
| Pilot error | Leaving the flight envelope | High | Loiter mode by default, geofence, simulator training |

## 12. Mass budget and balance

The battery is whatever remains up to the 225 kg MTOW after everything else. The detailed budget and actual weights are kept in document [90 Budget and Procurement](90-budget-and-procurement.md); below is the 2026-12-16 estimate with the frame mass as of 2026-12-25.

| Subsystem | Estimate, kg |
|---|---|
| Pilot | 85 |
| Helmet and gear | 2 |
| Propulsion, 4 X-A16-24S modules | 52.7 |
| Half-booms Ø80 × 2.5 mm | 3.7 |
| Boom hinges × 4 (purchased, estimate) | 6.9 |
| 4130 frame with steel boom center sections, roll hoop, cross tubes, reinforcement and rubber pads (3D model, 2026-12-26) | 21.7 |
| Seat and belts | 3.5 |
| Galaxy GRS 4/240 parachute with attachment | 6.4 |
| Avionics, sensors, display (≤ 1 kg), controls | 3.5 |
| Power wiring, busbars, contactors, fuses (outside the modules) | 5.5 |
| Fairings, guards | 3.0 |
| Mass growth reserve | 5.0 |
| **Total without battery** | **198.9** |
| **Battery (remainder)** | **26.1** |
| **Total** | **225** |

For 15 min of flight the mass without the battery must be ≤ 182.4 kg, i.e. ~16.5 kg must be cut. Candidate: a lighter frame (carbon on Al nodes ~11 kg instead of 21.7 kg, revisiting the "4130 steel" decision); the frame alone is not enough.

**Mass control rules**

- Every component is weighed before installation; the actual mass is entered in the table.

- Structural overweight is compensated by reducing the battery, not by raising the MTOW: every extra kilogram costs ~18 s of flight.

- MTOW 240 kg (the limit of the modules and the parachute) is an absolute limit to which the aircraft is never loaded.

**Balance**

- Center of mass with the pilot within ±20 mm of the geometric center of the rotors in plan; no axis carries more than 57 kg in hover.

- Calculated position: 18–23 mm behind the rotor center with the parachute, 2 mm ahead without it (10.7). To be refined by weighing.

- The seat's longitudinal position is adjustable (±50 mm) for the pilot's height.

- Balance is checked by weighing on four scales (one under each landing pad) with the pilot in the flight position.

- The pilot's static lean in flight shifts the center of mass; this is checked on the tether with shifting ballast.

## 13. Energy budget and flight profile

Target profile: 2 min hover + 13 min cruise, 25% capacity reserve → ~8.3 kWh needed, battery ≈ 42.6 kg (P50B, ~24S19P, 456 cells). Under the current budget 26.1 kg remains for the battery (≈ 24S11P–12P, ~5.0 kWh) → ~9 min.

**Calculation assumptions** (to be refined on the test stand)

| Parameter | Value |
|---|---|
| Hover power | ~31–34 kW |
| Cruise power at 60–70 km/h | ~24–26 kW (±20% estimate) |
| Usable capacity | 75% |
| P50B 24S13P peak power | ~64 kW short-term, ~37 kW continuous |

**Flight time by frame** (MTOW 225 kg, P50B, document 10.2)

| Frame | Time, module 13.18 kg |
|---|---|
| 4130 "standard" ~23.4 kg | ~8.7 min |
| **Current budget, 21.7 kg frame** (with heavier hinges, interpolated) | **~9 min** |
| 4130 thin-wall ~17.4 kg | ~10.9 min |
| Carbon + Al nodes ~11.3 kg | ~13.1 min |

**Rules**

- Takeoff only with charge ≥ 95% and cell temperature ≥ 15 °C.

- Planned flight time in the first 50 hours no more than 8 min.

- In cold weather and gusty wind the flight time is reduced by 25%.

## 14. Test program

The pilot gets into the aircraft only after it has passed all the unmanned stages. Each stage ends with a pass criterion; a failed criterion sends the work back to the previous stage.

1. **Single-axis test stand.** Thrust, current, rpm, temperature from 10% to 100% throttle; 10 min at hover thrust (~56 kg).

    - Criterion: actual efficiency and temperature within the assumptions; mass table recalculated.

2. **Battery test.** Discharge of one bus at hover current and at peak currents, monitoring heating and voltage sag.

    - Criterion: one bus holds hover power for 2 min without overheating.

3. **Static frame tests.** Boom loading up to 1.5 × maximum thrust, including asymmetric (thrust on one side of the boom only), tap test for natural frequencies, landing gear drop with ballast.

    - Criterion: no permanent deformation; bending ~16 Hz, torsion of the boom with module 34–40 Hz (see 10.1).

4. **Assembled aircraft on the ground.** All motors run with the aircraft anchored to the ground; vibration, compass disturbance, emergency switch.

    - Criterion: IMU vibration ≤ 30 m/s², the emergency switch stops all motors in < 1 s.

5. **Tethered hover with 88 kg ballast.** ESC tuning, shutting down one motor and one bus in flight, ballast shifting.

    - Criterion: stable hover and controlled landing after each failure.

6. **Free unmanned flights with ballast.** Controlled from the ground, expanding the envelope: altitude, speed, wind, full discharge to 20%.

    - Criterion: ≥ 10 flight hours without incidents; flight time confirmed.

7. **Pilot on the tether.** Hover at 1–2 m over a soft surface, an observer with a duplicate emergency switch.

8. **Free piloted flights.** The first 50 hours up to 5 m height and up to 8 min; the envelope is expanded gradually.

All stages are documented: controller logs, video, a report with the date and result.

## 15. Operation and maintenance

Every flight starts with a preflight inspection per the checklist; scheduled maintenance is based on flight hours and battery cycles.

**Preflight checklist**

- [ ] Propellers: no cracks, edge chips or play on the shaft

- [ ] Booms and folding joints locked, lock indicators in the "locked" position

- [ ] Motor clamps not shifted (witness marks)

- [ ] Power connectors locked, no signs of heating

- [ ] Charge of both buses ≥ 95%, cell voltage difference ≤ 20 mV, temperature ≥ 15 °C

- [ ] Parachute: safety pin removed, repack date not expired

- [ ] Belts and buckle, helmet, headset

- [ ] Controller: no pre-arm errors, GNSS 3D fix, dual-antenna heading correct, geofence active

- [ ] Emergency switch tested on the ground

- [ ] Site clear within a 20 m radius, observer in place, extinguishing means nearby

- [ ] Wind and weather within the section 1 limits

**Scheduled maintenance**

| Interval | Work |
|---|---|
| After every flight | Log analysis: vibration, temperatures, motor imbalance; propeller inspection |
| Every 10 hours | Tightening torques of all load-bearing joints; inspection of welds |
| Every 50 hours | Dye penetrant inspection of the frame welds; motor bearings per the manufacturer's schedule |
| Every 50 battery cycles | Capacity and internal resistance measurement; replacement at > 20% capacity loss |
| After any hard contact | Propeller replacement, inspection of the booms and landing gear for defects |
| Annually | Parachute repack per the manufacturer's requirements |

**Storage**

- Batteries removed, 40–60% charge, in a fire-resistant container, at 10–25 °C.

- Aircraft with the booms folded, propellers secured against rotation.

**Logs**: flight hours of the aircraft and each motor, cycles of each battery, all defects and replacements.

## 16. Bill of materials (BOM) and cost budget

Indicative budget: $28–42k with a 15% reserve. The X-A16 price is from the T-Motor store; the rest are rough estimates without price checks and need refining.

| Group | Contents | Qty | Cost, USD |
|---|---|---|---|
| Propulsion | [T-Motor X-A16-24S](https://shop.tmotor.com/products/x-a16-24-coaxial-uav-propulsion-system) (2 motors, 2 ESCs, 2 propellers) | 4 | 8,572 |
| Battery | Li-ion 21700 (candidate P50B), capacity an open question, 2 buses | 1 set | 6,000–8,500 |
| Parachute | Ballistic, rocket deployment, MTOW ≥ 240 kg | 1 | 3,000–5,000 |
| Airframe | 4130 tubes, Ø80 carbon tubes, 6061/7075 fittings, landing gear, AN/NAS hardware | 1 set | 1,500–2,500 |
| Avionics | Cube Orange+, mosaic-H + Here4 GNSS, US-D1 radar, LW20/C lidar, H-Flow, telemetry, display, camera | 1 set | 1,500–2,500 |
| Electrical | 2 contactors, 2 BMS, fuses, busbars, connectors, DC-DC, backup battery | 1 set | 1,500–2,500 |
| Cockpit | Carbon seat, crush foam, 5-point belts, control sticks | 1 set | 500–1,000 |
| Charging | 24S balancing charger, fire-resistant container | 1 set | 1,000–2,000 |
| Test equipment | Thrust stand, tether, 88 kg ballast, accelerometer | 1 set | 1,000–2,000 |
| **Total** | | | **24,600–36,600** |
| 15% reserve | Propeller replacement, shipping, customs, mistakes | | 3,700–5,500 |
| **With reserve** | | | **28,300–42,100** |

The per-component mass of the same items is kept in the mass table (section 12).

## 17. Risks and open questions

The biggest risk is overweight combined with lower-than-expected propeller efficiency: together they can cut flight time to 8–10 min.

**Risks**

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Structural mass exceeds the budget by 5–10 kg | High | −1.5–3 min of flight | Weighing every part, 2 kg reserve in the budget |
| Actual efficiency < 7.3 g/W | Medium | Shorter flight time, higher temperature | Single-axis test stand before buying the battery |
| The battery cannot sustain peak currents (semi-solid-state rejected) | Medium | Voltage sag, overheating | Single-bus discharge test; fallback is LiPo |
| Boom resonance | Medium | Vibration, IMU faults, fatigue | Calculation and tap testing before the first flight |
| Sluggish stabilization due to the inertia of large propellers | Medium | Oscillation, poor gust response | Tuning on the tether, wind limits |
| Regulatory ban on flying | Medium | Project stopped | Inquiry to the State Aviation Service before buying components |
| Supply delays and customs restrictions | Medium | Schedule slip | Order the propulsion first |

**Open questions**

- [x] Hinge location: next to the frame, Option C (2026-12-16). The inner half attaches to the Ø76.2 mm steel center tube (2026-12-22); a purchased Ø80 hinge needs an adapter sleeve. A purchased 7075 hinge for agricultural drones was chosen (2026-12-25); waiting for the supplier's specification and a sample (document 10).

- [ ] Battery chemistry and supplier: purchased packs or our own assembly from cells?

- [ ] Backup flight controller: needed or not, and how to switch between controllers?

- [ ] Parachute model, its minimum deployment altitude, and whether automatic activation is needed?

- [ ] Noise level in the cockpit and at 30 m.

- [ ] Aircraft classification and approval procedure in Ukraine (section 2).

- [ ] Adjustable seat or fixed for a single pilot?

- [x] Δh 190 mm (2026-12-26, was 450). Boom axes 0.53 / 0.72 m, front lower propeller clearance 0.25 m at φ ≈ 5° (2026-12-25, documents 10.2, 10.5). The cant φ is still to be confirmed.

## Sources

- [T-Motor X-A16-24S product page](https://shop.tmotor.com/products/x-a16-24-coaxial-uav-propulsion-system)

- [T-Motor heavy-lift UAV propulsion system selection guide](https://shop.tmotor.com/blog/heavy-lift-uav-propulsion-system-guide)
