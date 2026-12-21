# 90 Budget and Procurement

## Mass budget
First estimate 2026-12-16 (MTOW 225 kg). The battery gets whatever is left after everything else.
| Subsystem | Estimate, kg | Actual, kg | Note |
|---|---|---|---|
| Pilot | 85 | 85 | fixed |
| Helmet and pilot gear | 2 | | |
| Propulsion: 4 X-A16-24S modules (motors, ESCs, propellers, clamps, wires) | 52.7 | | 13.18 kg/module per T-Motor; if 11.61, 46.4 kg. To be weighed |
| Half-booms Ø80 × 2.5 mm, 4 × ~1.1 m | 4.1 | | 0.94 kg/m |
| Boom hinges ×4 | 5.0 | | estimate, after design |
| 4130 frame with attachment fittings | 20 | | estimate, target after tube sections are chosen |
| Seat and belts | 3.5 | | |
| Galaxy GRS 4/240 parachute + attachment | 6.4 | | 5.9 kg per manufacturer, MTOW 240 kg |
| Avionics, sensors, display, controls (US-D1 0.11 + LW20/C 0.02 + H-Flow 0.015; pilot display ≤ 1 kg, owner's requirement) | 3.5 | | |
| Power wiring, busbars, contactor, fuses | 6.0 | | |
| Fairings, guards | 3.0 | | |
| Mass growth reserve | 5.0 | | |
| **Total without battery** | **196.3** | | |
| **Battery (remainder up to 225 kg)** | **28.7** | | ≈ 24S13P with 21700 cells, ~10 min of flight, see 30 |

**Target: 15 min of flight** (2 min hover + 13 min cruise, 25% reserve) → ~8.3 kWh needed, battery ≈ 42.6 kg (P50B, ~24S19P, 456 cells) → total without battery ≤ 182.4 kg, i.e. cut ≈ 13.9 kg. Candidates: modules, if they are really 11.61 kg (−6.3); a frame lighter than the 20 kg steel one, e.g. ~12 kg (−8, revisiting the "4130 steel" decision); power wiring (−1). Without cuts: ~10 min. MTOW 240 kg without cuts would give ~13.8 min, but at the limit of the modules and the parachute (240 kg), not recommended
| **Total** | **225** | | |

## Procurement
| Item | Qty | Supplier | Price | Status |
|---|---|---|---|---|
| T-Motor X-A16-24S (coaxial module: 2 motors, 2 ESCs, 2 EZ6324 propellers) | 4 | | | |
| Cube Orange+ | 1 | | | |
| Ainstein US-D1 radar altimeter (UART version) | 1 | Ainstein / Sundance | ~£450 | after the 24 GHz check (see 60) |
| LightWare LW20/C lidar | 1 | LightWare / distributors | ~$279 | in question; may be dropped in favour of the H-Flow lidar (see 40) |
| Holybro H-Flow optical flow (SKU 19006) | 1 | Holybro / distributors | ~$125 | to be purchased |
| Holybro H-RTK mosaic-H GNSS (SKU 12051, 2 antennas included) | 1 | Holybro / distributors | ~$780 | to be purchased |
| CubePilot Here4 backup GNSS (HX4-06248) | 1 | CubePilot / distributors | ~$225–268 | to be purchased; after receipt, update the bootloader per bulletin SB_0000010 |

## Open questions
- Overall project budget
