# 00 Baseline Parameters and Decisions

The single source of truth for numbers and decisions across all work areas. If a number here differs from the one in a work-area document, the number here is correct.
The full description of the aircraft is in the [Technical Specification](technical-specification.md).

## Concept
- Aircraft name: **Octet**. Small prototype on an X500 V2 frame (work area 70): **Octode**
- Private single-seat crewed eVTOL for recreation, non-commercial personal use
- Layout: H-frame (space frame), coaxial octocopter, pilot semi-reclined in the center
- References: Jetson, YIVTOL

## Baseline parameters
| Parameter | Value | Status |
|---|---|---|
| MTOW | 225 kg | fixed |
| Pilot weight | 85 kg | fixed |
| Pilot height | 1.80 m | fixed |
| Overall dimensions | ~4.1 × 3.7 m (own calculation) | working version |
| Distance between front and rear booms (plan view) | 2100 mm | working version |
| Distance between module axes on one boom | 2500 mm (both booms) | working version |
| Boom height difference Δh (rear higher) | 190 mm (decision 2026-12-26; was 450) | fixed |
| Boom folding | Option C: hinges at ±300 mm from the centerline, front booms fold back 84.5°, rear booms fold forward 71.6°, all propellers stay on; the front boom folds first; transport width ~1.50 m (calculation in 10.10) | selected |
| Boom, outer sections (outboard of the hinges) | Carbon Ø80 × 2.5 mm, 0/±45/90 = 50/40/10 | selected |
| Boom, center section (between hinges, ±300 mm from the centerline, 580 mm tube) | 4130 steel 3″ × 0.049″ (Ø76.2 × 1.24 mm), welded to the frame under the upper longerons, axis ≈52 mm below their axis | selected, pending FEA check |
| Blade tip to frame clearance | 250 mm | working version |
| Frame width at the boom mounts | 400 mm | working version |
| Ground clearance of the lowest blade point, front boom (static) | ≈ 253 mm (previously ≥ 450 mm was required) | fixed |
| Boom axis height above ground | Front 0.53 m, rear 0.72 m (decision 2026-12-26; was 0.98) | fixed |
| Takeoff and landing site | Level only, no vegetation; landing on grass only in an emergency | fixed |
| Propulsion | 4 coaxial T-Motor X-A16-24S modules: 8 KV35 motors, 8 × 24S FOC 260A ESCs, 8 EZ6324 propellers | selected |
| Motor pair orientation | The propeller planes of each pair converge toward the aircraft center; upper propellers (top view): front left CW, front right CCW, rear left CCW, rear right CW (diagram in 20) | fixed |
| Propeller diameter | 1.6 m (EZ6324) | selected |
| Cruise speed | 60–70 km/h | fixed |
| Maximum speed | 100 km/h, software limit in the FC | fixed |
| Speed limit during the test phase | 30–40 km/h | fixed |
| Battery | 24S | selected |
| Flight controller | Cube Orange+ | selected |
| Frame material | 4130 chromoly steel, welded | selected |
| Landing gear | Four rubber pads Ø50 × 80 mm under the lower cockpit tubes, no separate skids; touchdown up to 0.9 m/s, auto-landing 0.5 m/s | selected 2026-12-25, rubber to be checked on a press |
| Overhead protection | Transverse 4130 roll hoop, top 1.28 m above ground, seat back no more upright than 35°; straight tubes forward can be welded on later if needed (10.6) | selected 2026-12-25, shape changed 2026-12-26 |

## Decision log
| Date | Area | Decision | Rationale |
|---|---|---|---|
| before 2026-12-15 | 10 Airframe | Elongated H, rotors in the pilot's plane (not overhead) | — |
| before 2026-12-15 | 10 Airframe | Front boom lower than rear (side view) | Better efficiency in forward flight |
| 2026-12-16 | — | Project split into work areas 00–90 | Work organization |
| 2026-12-16 | 10 Airframe | Frame: 4130 steel, welded | Matches the technical specification |
| 2026-12-16 | 10 Airframe | Landing gear: lower part of the frame with rubber pads (as on Jetson ONE, YIVTOL Zero) | Simplicity and low mass |
| 2026-12-16 | 10 Airframe | Ground clearance of the lowest blade point of the front boom ≥450 mm; no separate shock absorbers, only rubber pads | Estimate ~410–430 mm + margin (details in 10). There is ground effect at this height (~+25% thrust on the front lower propeller at R = 0.8 m); eliminating it is not a goal |
| 2026-12-16 | 10 Airframe | Distance between booms in plan 2100 mm, between module axes on a boom 2500 mm | Gives 4.1 × 3.7 m overall and 250 mm blade-to-frame clearance |
| 2026-12-16 | — | Cruise 60–70 km/h, maximum 100 km/h (software limit), 30–40 km/h during tests | Cruise is the minimum-power point (~26 kW vs ~34 kW in hover, ±20% estimate); maximum follows US Part 103 / Jetson ONE, open cockpit. Consequence: motor cant φ ≈ 5°, Δh depends on module orientation (see 10) |
| 2026-12-16 | 10 Airframe | Boom folding Option C, Δh ≈ 0.45 m; boom Ø80 × 2.5 mm, 50/40/10; 2-blade propellers | Minimum transport size; torsional frequency 34–40 Hz, away from resonances (details in 10, 10.1) |
| 2026-12-16 | — | MTOW reduced to 225 kg | Owner's decision. Hover thrust per axis 552 N (~1485 rpm, 1P ≈ 24.8 Hz); disk tilt at 60–70 km/h 4.4–6.0°, so cant φ ≈ 5° stays |
| 2026-12-21 | 10 Airframe | Front boom axis raised from 0.70 to z ≈ 0.73 m (rear ≈ 1.18 m) | Per the X-A16 STEP model, the lower propeller hub center is ≈ 163 mm below the tube axis (mounting plane 155 mm). Clearance z_low = z_boom − 163·cos φ − R·sin(φ ± 3°) − 3: at 0.70 m and φ = 5° only 423 mm if the lower disk is tilted 8°. 0.73 m gives ≥ 450 mm in both module orientations (details in 10.2) |
| 2026-12-22 | 10 Airframe | The center section of each boom (between the hinges) is a 4130 steel tube 3″ × 0.049″, welded to the frame with 1.2 mm gussets and ¾″ × 0.035″ V-struts, instead of carbon in clamps | The center section is not removable, so clamps, couplers and thick plates are not needed: joints plus center sections ~4.8 kg instead of ~9.9 kg (estimate). Tube stress ~230 MPa operational, stiffness ≈ 230 kN·m/rad (≥ 70 required) by a simplified model; fatigue of the weld around the tube to be checked by FEA and testing (details in 10.3) |
| 2026-12-22 | 10 Airframe | Hinges moved out from ±330 to ±440 mm from the centerline | At ±330 mm the module hit the cockpit (±325 mm) already at ~82–85°. At ±440 mm the boom folds 90° with ~46 mm clearance, width ~1.22 m. 1.0 m is unreachable with this cockpit at any hinge position: the cockpit alone is 650 mm plus two modules of 228 mm. Hinge moment 948 instead of 1076 N·m; mass ≈ +0.6 kg (details in 10.4) |
| 2026-12-25 | 20 Propulsion | The propeller planes of each pair converge toward the aircraft center (front pairs converge rearward, rear pairs forward) | The 3° motor tilt strengthens yaw control; rotation directions match OctoQuad X in ArduPilot. Availability of such modules to be confirmed with T-Motor (details and diagram in 20) |
| 2026-12-25 | 10 Airframe | Boom axes lowered by 200 mm: front 0.53 m, rear 0.98 m. Takeoff and landing only from a level site without vegetation | The 150 mm margin for grass and tussocks is no longer needed. Clearance 253 mm; at 5° roll ≈ 145 mm, the blade touches the ground at ≈ 10.5° roll. Replaces the ≥ 450 mm requirement (12-16) and the 0.73 / 1.18 m heights (12-21). Frame check in 10.5 |
| 2026-12-25 | 10 Airframe | Frame shape: straight sloped top (side 0.71–0.91 m) and two cockpit side diagonals 1″ × 0.035″ | Simplest geometry with acceptable pilot protection; the diagonals add 1.3 kg and give ~3.5× more torsional stiffness (details in 10.5) |
| 2026-12-25 | 10 Airframe | Lower cockpit tubes narrowed from 650 to 500 mm, the top stays 650 mm | Owner's choice; of three options, the smallest stiffness loss (~27%). Static sideways tip-over 24° instead of 31°, 510 mm at seat level. Transport size unchanged (details in 10.5) |
| 2026-12-25 | 10 Airframe | Four rubber pads Ø50 × 80 mm (~50 Shore A) under the cockpit corners on removable mounts; lower cockpit tubes 1″ × 0.049″ instead of 0.035″. Design landing 0.9 m/s instead of 2 m/s | Owner's choice: simpler and lighter than six pads with a replaceable insert (+1.9 kg instead of +4.2). Load factor ~3.8 g while the propellers carry 2/3 of the weight; the frame cannot take a harder landing. Calculation in 10.5 |
| 2026-12-25 | 10 Airframe | Transverse roll hoop behind the pilot's head: 1⅛″ × 0.049″, top at 1.35 m, two struts and two braces ¾″ × 0.035″. If needed later, weld on two straight tubes 1″ × 0.035″ from the hoop bends forward to the front upper cockpit cross tube | Owner's choice: protects the helmet in a rollover (3 g design) with the least mass, +1.65 kg of tubes. The straight tubes add another ~1.7 kg (+3.36 total) and raise torsional stiffness from 461 to 652 N·m/°; decide after tap-testing the finished frame. Calculation in 10.6 |
| 2026-12-25 | 10 Airframe | Four cross tubes ¾″ × 0.035″: three on the floor (x = −0.10, +0.22 and +0.70 m) and one under the toes (x ≈ +0.90 m, z 0.39) | Mounts for the two batteries, the seat and the foot tray (10.7); +0.68 kg |
| 2026-12-25 | 10 Airframe | Cockpit side braces: V-shaped ¾″ × 0.035″ with the apex on the lower tube in the middle of the cockpit (x = 0) instead of a single 1″ brace; the uprights stay | Owner's decision. Same mass, torsion 491 instead of 469 N·m/°, 0.9 m/s landing 209 instead of 275 MPa (10.5). Replaces "two side diagonals 1″" |
| 2026-12-25 | 10 Airframe | No braces behind the pilot's back for now; weld them on if the frame needs more torsional stiffness: two ¾″ × 0.035″ tubes per the sketch in 10.5 | Owner's decision. +18% torsional stiffness (577 instead of 491 N·m/°) for +0.66 kg; tap-testing the frame will show whether they are needed (10.5) |
| 2026-12-25 | 90 Budget | Frame mass in the budget 22.4 kg instead of 20 kg (3D model, without welds) | Owner's decision to include the mass with all changes. The difference is taken from the battery per the specification rule: 26.3 instead of 28.7 kg, ~9 min instead of ~10 |
| 2026-12-25 | 30 Battery | Two power distribution units (buses A and B) near the aircraft center, on either side of the Cube, between the two batteries | 2.9 m of cable to the rear motors instead of 4.1 m from the nose, least copper (10.7) |
| 2026-12-25 | 30 Battery | Battery A at x ≈ +0.55 m, battery B at x ≈ −0.15 m, light electronics (~1 kg) in the nose | Owner's decision. Center of mass −18…−23 mm with the parachute, +2 mm without it, instead of −33…−38 / −13 (10.7) |
| 2026-12-25 | 10 Airframe | Boom joints at ±300 mm instead of ±440, 580 mm steel tubes instead of 836, folding to 78.5°; purchased hinge (Alibaba, 7075, for Ø80) instead of our own design | Owner's decision. Transport width ~1.36 m, frame 1.2 kg lighter. ±300 rather than ±260 because the 100 mm socket of the purchased hinge slides over the steel tube. Do not weld the tubes to final size and do not fly until a sample has been inspected and tested (10.4) |
| 2026-12-25 | 40 Avionics | The internal compass of the Cube Orange+ is not used; the backup heading source is the Here4 compass on a non-magnetic mast above the roll hoop | The field from the power cables near the Cube reaches ~420 µT peak versus ~50 µT for the Earth's field (10.7) |
| 2026-12-25 | 30 Battery | Power cables run in "+"/"−" pairs (≤ 12 mm apart), not under the Cube, the frame is not a conductor; full list in 30 | Less influence of currents on the compass and the Cube (10.7) |
| 2026-12-26 | 10 Airframe | Frame reinforcement: ¾″ × 0.035″ diagonals in the nose and tail end frames, a second crossed diagonal at each boom, gussets 2 × 0.9 mm instead of 1.2 mm, tube end caps | Owner's decision. +0.9 kg (frame 22.1 kg), loss of a whole axis 368 MPa instead of 632, safety factor 1.40 (10.9) |
| 2026-12-26 | 10 Airframe | Boom height difference 190 mm instead of 450: rear boom axis 0.72 m instead of 0.98, front stays 0.53 m. Folding: front booms 84.5°, rear 71.6°, all propellers stay on, the front boom folds first. Model `5_Airframe_lowered_back` | Owner's decision. Lower aircraft, 5.2° slope between the booms. Cost: transport width ~1.50 m instead of 1.36, clearances of the folded booms ~20 mm, margin to the front propeller wake at 100 km/h ~40 mm instead of the 160 required (10.10) |
| 2026-12-26 | 10 Airframe | Roll hoop tube 1¼″ × 0.049″ (Ø31.75 × 1.24) instead of 1⅛″ × 0.049″, same shape, +0.15 kg | Owner's decision. With Δh 190 mm the hoop legs are longer; 3 g rollover onto one corner 418 MPa instead of 505 (safety factor 1.24 instead of 1.02) (10.9) |
| 2026-12-26 | 40 Avionics | Automatic landing (Land): descent ≤ 0.5 m/s at all heights, instead of ≤ 1 m/s | Owner's decision. The pads are designed for 0.9 m/s touchdown, so margin remains. Landing from 30 m takes ~60 s |
| 2026-12-26 | 40 Avionics | Pilot display content: critical data always on screen, less critical data only when out of limits; the 8" screen mockup is kept | Owner's decision, details in 40 |
| 2026-12-26 | 10 Airframe | Roll hoop lower and narrower: top 1.28 m instead of 1.35, corners ±150 mm instead of ±190, bends R150 instead of R100; same 1¼″ × 0.049″ tube, −0.27 kg | Owner's decision: the aircraft looked bulky. 3 g rollover 386 MPa instead of 418. Helmet clearance with a 35° seat back 60 mm instead of 108, so the seat back must be reclined at least 35° (10.6) |
| 2026-12-26 | 20 Propulsion / 90 Budget | X-A16-24S module mass 13.18 kg ±2% (with propellers and 2.4 m 8 AWG wires), 4 modules 52.7 kg; the 11.61 kg variant is no longer considered | Owner checked it against the T-Motor website. Question closed; weigh each module on receipt |
| 2026-12-26 | 30 Battery / 90 Budget | Power wiring in the budget 5.5 kg instead of 6.0; the stock 2.4 m motor wires to the central power units are not extended | Recalculated part by part at the owner's request. The motor wires are already in the module mass. The difference goes to the battery: 26.1 instead of 25.5 kg (details in 30) |
| 2026-12-27 | — | Names: Octet for the aircraft, Octode for the small X500 V2 prototype | Owner's decision. Octet: 8 motors in 4 pairs, like 8 bits in a byte or 8 electrons in a stable shell; octode: a vacuum tube with 8 electrodes. A quick search found no such names in aviation; trademarks not checked. File and model names are not changed; the GitHub repository is renamed to octet-evtol (owner's decision 2026-12-28) |

## Top-level open questions
- **Mass budget**: at MTOW 225 kg and an 85 kg pilot, 140 kg remain for the aircraft; of this, the modules are 52.7 kg (4 × 13.18 per T-Motor) and the booms ~4 kg → ~83 kg for the frame, hinges, battery, parachute, avionics and seat. To be allocated (see 10, 30, 50)
- **Battery and flight time**: 15 min is desirable (2 min hover + 13 min cruise, 25% reserve) → battery ~42.6 kg (~8.3 kWh) instead of the ~26.1 kg left now (~9 min). ~16.5 kg needs to be cut outside the battery (see 90, 30). Side benefit of a bigger pack: peak power ~93 kW → thrust-to-weight ≈ 1.9–2.0 instead of 1.55
- **Pilot display** ≤ 1 kg (owner's requirement)
- **Motor cant φ ≈ 5°**: confirm and check the effect on takeoff and pilot tilt (clearance for φ = 5° see 10.2)
- **Regulatory classification** of the aircraft in Ukraine (see 60)
