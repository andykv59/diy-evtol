# 30 Battery and Power

For baseline numbers see [00 Baseline Parameters and Decisions](00-baseline-parameters-and-decisions.md).

## Current state
- Voltage 24S
- First estimate (2026-12-16, from the mass budget in 90): ~28 kg remains for the battery → 24S13P with 21700 cells (312 cells, ~21.8 kg of cells + ~30% for enclosure, busbars, BMS, cooling). **2026-12-25:** after updating the frame and hinge masses, ~26.1 kg remains for the battery (2026-12-26, frame with Δh 190 mm, wiring 5.5 kg) → ≈ 24S11P–12P, ~5.0 kWh, ~9 min; continuous P50B power is then ~33 kW instead of ~37, i.e. almost no margin over the ~31–34 kW hover. The table below is still for 24S13P
| Cell | Pack energy | Usable (75%) | Hover ~31 kW | Cruise ~24 kW | Peak power (datasheet) | Continuous (thermal) |
|---|---|---|---|---|---|---|
| Molicel P45B (4.5 Ah, 45 A, 70 g) | 5.05 kWh | 3.8 kWh | ~7.3 min | ~9.5 min | ~48 kW | ~32 kW |
| Molicel P50B (5.0 Ah, 60 A, 71 g) | 5.6 kWh | 4.2 kWh | ~8.2 min | ~10.5 min | ~64 kW | ~37 kW |
- Conclusion: thrust is limited by the battery, not the motors. The modules give up to 4 × 132 kg (thrust-to-weight 2.35), but a P50B 24S13P delivers ~64 kW for short periods → ~87 kg per axis → thrust-to-weight ≈ 1.55; ~37 kW continuous ≈ 1.2. P45B gives even less. Semi-solid-state packs (~285 Wh/kg) are rated only 3C continuous / 10C ≤ 15 s, not enough for hover (31 kW)
- Power distribution units: two (buses A and B), near the aircraft center on either side of the Cube, between the batteries. The stock 2.4 m motor wires reach the units without extension, with no slack at the rear (calculation below, layout in 10.7)

## Power wiring requirements (decision 2026-12-25)
Goal: minimum magnetic field near the Cube and the compass. Calculation and route lengths: 10.7.
- The "+" and "−" of each motor run side by side, ≤ 12 mm between conductor axes, preferably twisted, along the whole length, including the loop at the hinge. Separating them by 100 mm increases the field at the hoop roughly sevenfold.
- Cables cross to the other side along the floor cross tubes, not under or over the Cube.
- In the power units the "+" and "−" busbars are stacked one above the other with an insulator; ≥ 100 mm to the Cube.
- Battery jumpers with a small loop area, "+" and "−" terminals side by side.
- The frame must not be used as a current conductor.
- Signal wires separate from power wires, crossing at right angles.

## Power wiring: lengths, heating, mass (2026-12-26)
Estimate from the frame geometry with Δh 190 mm (own calculation script). Specific parts have not been selected yet.

**The stock 2.4 m wires are long enough; no extension needed.** The ESCs sit on the boom 115–320 mm from the motor axis toward the frame (STEP), so the route along the lower tubes is shorter than to the motor axis:

| Motors | To motor axis | To ESC | Left for the hinge loop and ends |
|---|---|---|---|
| Front | 2.48 m | 2.16 m | 0.24 m |
| Rear | 2.67 m | 2.35 m | **0.05 m** |

- This assumes the wire exits the ESC end facing the frame. If it exits the opposite end, the rear is ~0.16 m short. Exit direction to be confirmed with T-Motor.
- The rear has no slack, so put the rear motor terminals at the rear edge of the power unit or move the units back ~0.1 m: then ~0.15 m remains for the loop at both front and rear. Whether that is enough for folding to be checked on a mockup.

**Heating** (single cable in still air, above ambient; worse in a bundle):

| Cable | Hover | One bus carries everything, 120 s |
|---|---|---|
| 8 AWG to the motor | 41 A, +22 °C | 100 A, ~+70…90 °C |
| 50 mm² from the battery | 180 A, +29 °C | 400 A, ~+40…70 °C |

Hover current from the T-Motor table: 82.7 A per motor pair at 55.6 kg thrust and 92 V. Both cross-sections meet the "≤ 30 °C at average current" requirement, 50 mm² with no margin; 35 mm² fails it (+46 °C). Emergency heating is within the rating of silicone insulation (up to ~180–200 °C).

**Mass outside the modules**

| Part | kg | Source |
|---|---|---|
| Battery-to-unit cables, 50 mm², 4 × 0.5 m | 1.2 | calculation |
| Contactors, 2 with mounting | 0.9 | [GV200](https://cdn.shopify.com/s/files/1/0607/9699/3689/files/gv200.pdf), 0.38 kg each |
| Motor fuses, 8 | 0.6 | estimate ~70 g each; 250 V class [130 g](https://www.eaton.com.cn/cn/zh-cn/skuPage.BSF-125A-DD25.html) |
| Main battery fuses, 2 | 0.3 | estimate |
| Copper busbars 25 × 3 mm, 0.5 m per unit | 0.7 | calculation |
| Precharge, 2 | 0.2 | estimate |
| Unit enclosures, insulators | 0.6 | estimate |
| Lugs, battery connectors | 0.4 | estimate |
| Ties, sleeving, protection at the hinges | 0.4 | estimate |
| Two DC-DC converters and avionics diodes | 0.3 | estimate |
| **Total** | **≈5.5** | probably 4.5–6.5 |

- The motor wires (8 pairs of 2.4 m) are already in the module mass. The BMS and busbars inside the battery are in the battery mass.
- The specification does not explicitly require a main battery fuse. It is included because without it a short circuit between the battery and the motor fuses would not be interrupted by anything. To be confirmed.
- The GV200 carries 400 A continuous only with 4/0 cable (~107 mm²). With 50 mm², check the 400 A for 2 min case against the overload curve or on a test bench.

## Open questions
- Cell type, capacity, battery mass, flight time with reserve
- Division into packs (one shared or separate for each motor pair)
- BMS, fuses, emergency disconnect
- Wires: which ESC end they exit (T-Motor); select fuses and contactors, confirm the main battery fuse
- Thermal management and fire protection
- Charging and storage

## Decisions
| Date | Decision | Rationale |
|---|---|---|
| 2026-12-25 | Power wiring requirements: "+"/"−" pairs ≤ 12 mm, not under the Cube, the frame is not a conductor | Owner's decision; influence of currents on the compass and Cube, calculation in 10.7 |
| 2026-12-25 | Two power units (A and B) near the center, on either side of the Cube, between the batteries | Owner's decision; shortest routes and least copper (10.7) |
| 2026-12-25 | Battery A at x ≈ +0.55 m, battery B at x ≈ −0.15 m, light electronics (~1 kg) in the nose | Owner's decision. Center of mass −18…−23 mm with the parachute, +2 mm without it, instead of −33…−38 / −13 (10.7) |
| 2026-12-26 | Stock 2.4 m motor wires without extension; wiring outside the modules 5.5 kg | Owner: 2.4 m reaches the units in the center. Checked against the geometry: 0.24 m margin at the front, 0.05 m at the rear |
