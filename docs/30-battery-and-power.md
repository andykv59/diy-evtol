# 30 Battery and Power

For baseline numbers see [00 Baseline Parameters and Decisions](00-baseline-parameters-and-decisions.md).

## Current state
- Voltage 24S
- First estimate (2026-12-16, from the mass budget in 90): ~28 kg left for the battery → 24S13P with 21700 cells (312 cells, ~21.8 kg of cells + ~30% for enclosure, busbars, BMS, cooling)
| Cell | Pack energy | Usable (75%) | Hover ~31 kW | Cruise ~24 kW | Peak power (datasheet) | Continuous (thermal) |
|---|---|---|---|---|---|---|
| Molicel P45B (4.5 Ah, 45 A, 70 g) | 5.05 kWh | 3.8 kWh | ~7.3 min | ~9.5 min | ~48 kW | ~32 kW |
| Molicel P50B (5.0 Ah, 60 A, 71 g) | 5.6 kWh | 4.2 kWh | ~8.2 min | ~10.5 min | ~64 kW | ~37 kW |
- Conclusion: thrust is limited by the battery, not the motors. The modules deliver up to 4 × 132 kg (thrust-to-weight 2.35), but a P50B 24S13P pack delivers ~64 kW briefly → ~87 kg per axis → thrust-to-weight ≈ 1.55; ~37 kW continuous ≈ 1.2. P45B is even lower. Semi-solid-state packs (~285 Wh/kg) are rated only 3C continuous / 10C for ≤ 15 s, not enough for hover (31 kW)

## Open questions
- Cell type, capacity, battery mass, flight time with reserve
- Split into packs (one common pack or separate packs per motor pair)
- BMS, fuses, emergency disconnect
- Wire gauge, routing on the frame
- Thermal management and fire protection
- Charging and storage

## Decisions
| Date | Decision | Rationale |
|---|---|---|
| | | |
