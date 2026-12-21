# 00 Baseline Parameters and Decisions

The single source of truth for numbers and decisions across all work areas. If a number here differs from one in an area document, the number here is correct.
Full description of the aircraft: [Technical Specification](technical-specification.md).

## Concept
- Private single-seat crewed eVTOL for recreation; non-commercial personal use
- Layout: H-frame (space frame), coaxial octocopter, pilot semi-reclined in the center
- References: Jetson, YIVTOL

## Baseline parameters
| Parameter | Value | Status |
|---|---|---|
| MTOW | 225 kg | fixed |
| Pilot mass | 85 kg | fixed |
| Overall dimensions | ~4.1 × 3.7 m (own calculation) | working |
| Distance between front and rear booms (plan view) | 2100 mm | working |
| Distance between module axes on one boom | 2500 mm (both booms) | working |
| Boom height offset Δh (rear higher) | ≈ 450 mm | working |
| Boom folding | Option C: hinges near the frame, front booms fold back / rear booms fold forward, module stacked over module; transport size ~2.5 × 1.0 m | selected |
| Boom | carbon Ø80 × 2.5 mm, 0/±45/90 = 50/40/10; half-boom length measured from the hinge | selected |
| Blade tip to frame clearance | 250 mm | working |
| Frame width at boom attachment points | 400 mm | working |
| Ground clearance of the lowest blade point, front boom (static) | ≥ 450 mm | working |
| Propulsion | 4 coaxial T-Motor X-A16-24S modules: 8 KV35 motors, 8 24S FOC 260 A ESCs, 8 EZ6324 propellers | selected |
| Propeller diameter | 1.6 m (EZ6324) | selected |
| Cruise speed | 60–70 km/h | fixed |
| Maximum speed | 100 km/h, software limit in the FC | fixed |
| Speed limit during flight testing | 30–40 km/h | fixed |
| Battery | 24S | selected |
| Flight controller | Cube Orange+ | selected |
| Frame material | 4130 chromoly steel, welded | selected |
| Landing gear | lower part of the frame with small rubber feet (shock absorbers), no separate skids | selected |

## Decision log
| Date | Area | Decision | Rationale |
|---|---|---|---|
| before 2026-12-15 | 10 Airframe | Elongated H, rotors in the pilot's plane (not overhead) | — |
| before 2026-12-15 | 10 Airframe | Front boom lower than rear boom (side view) | Better efficiency in forward flight |
| 2026-12-16 | — | Project split into work areas 00–90 | Work organization |
| 2026-12-16 | 10 Airframe | Frame: 4130 steel, welded | Matches the technical specification |
| 2026-12-16 | 10 Airframe | Landing gear: lower part of the frame with rubber feet (as on Jetson ONE, YIVTOL Zero) | Simplicity and low mass |
| 2026-12-16 | 10 Airframe | Lowest blade point of the front boom ≥ 450 mm above ground; no separate shock absorbers, rubber feet only | Estimate ~410–430 mm + margin (details in 10). Ground effect exists at this height (~+25% thrust on the front lower propeller at R = 0.8 m); eliminating it is not a goal |
| 2026-12-16 | 10 Airframe | Boom spacing in plan 2100 mm, module axis spacing on a boom 2500 mm | Gives 4.1 × 3.7 m overall size and 250 mm blade-to-frame clearance |
| 2026-12-16 | — | Cruise 60–70 km/h, maximum 100 km/h (software limit), 30–40 km/h during testing | Cruise is the minimum-power point (~26 kW vs ~34 kW in hover, ±20% estimate); maximum follows US Part 103 / Jetson ONE as a reference, open cockpit. Consequence: motor cant φ ≈ 5°, Δh depends on module orientation (see 10) |
| 2026-12-16 | 10 Airframe | Boom folding Option C, Δh ≈ 0.45 m; boom Ø80 × 2.5 mm, 50/40/10; 2-blade propellers | Minimum transport size; torsional frequency 34–40 Hz, clear of resonances (details in 10, 10.1) |
| 2026-12-16 | — | MTOW reduced to 225 kg | Owner's decision. Hover thrust per axis 552 N (~1485 rpm, 1P ≈ 24.8 Hz); disc tilt at 60–70 km/h 4.4–6.0°, so cant φ ≈ 5° stays |

## Top-level open questions
- **Mass budget**: with MTOW 225 kg and an 85 kg pilot, the aircraft gets 140 kg; of that, modules 46–53 kg and booms ~5 kg → ~82–89 kg left for the frame, hinges, battery, parachute, avionics and seat. To be allocated (see 10, 30, 50)
- **Battery and flight time**: 15 min is desired (2 min hover + 13 min cruise, 25% reserve) → battery ~42.6 kg (~8.3 kWh) instead of the ~28.7 kg currently available (~10 min). About 13.9 kg must be cut outside the battery (see 90, 30). Side benefit of the larger pack: peak power ~93 kW → thrust-to-weight ≈ 1.9–2.0 instead of 1.55
- **Pilot display** ≤ 1 kg (owner's requirement)
- **Motor cant φ ≈ 5°**: confirm and check its effect on ground clearance, takeoff and pilot attitude (see 10)
- **Regulatory classification** of the aircraft in Ukraine (see 60)
