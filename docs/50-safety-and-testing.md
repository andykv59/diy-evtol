# 50 Safety and Testing

For baseline numbers see [00 Baseline Parameters and Decisions](00-baseline-parameters-and-decisions.md).

## Current state
- Testing has not started
- Operating condition (2026-12-25): takeoff and landing only from a level site without vegetation, sand or small stones. Landing on grass only in an emergency: level, ~250 mm minus blade deflection remains to the blades; with 5° roll, ~150 mm minus deflection

## Open questions
- Ballistic parachute: model, minimum deployment altitude
- Failure analysis (motor, ESC, battery, FC) and aircraft behaviour
- Pilot protection: cage, seat, belts, helmet
- Test program: test stand → unmanned tethered → ballast → piloted tethered → free flight
- Ground effect on the front propellers with the boom axis at 0.53 m: check the nose-up moment on the tether
- Preflight inspection checklist (level site, no vegetation or stones; including cleanliness of the lidar lens and radar radome)

## Height sensor tests (US-D1 radar + LW20/C lidar, see 40)
Risks: dust and snow in the downwash → lidar reports a false low height; water → lidar loses signal; landing gear in the radar's field of view → constant false height; the radar's 0.5 m threshold.
1. Bench: compare readings of both sensors with a tape measure over grass, soil, concrete, water (Mission Planner → Status → rangefinder1/2)
2. Heights 0.2 / 0.5 / 1 / 3 / 10 m: accuracy and how switching between sensors behaves near the 0.5 m threshold
3. Unmanned tethered: hover over dry soil and snow under full downwash, RFND log
4. Deliberately disconnect each sensor in the air while tethered: check the transition to the backup sensor and barometer without an altitude jump
5. Set RNGFNDx_MAX from the actual range over the worst surface
6. Landing from 3 m on different surfaces: smoothness, no "bounce" over grass

## Optical flow tests (Holybro H-Flow, GPS ↔ flow switching by a pilot switch, see 40)
Risks: false flow estimate → sharp tilt to the maximum angle; uniform surfaces (snow, water, wet concrete), dusk, dust and snow in the downwash → loss of flow or false flow; on flow the aircraft does not climb above RNGFNDx_MAX.
1. Bench: orientation check (flow vs attitude in Mission Planner), calibration over a textured surface in good light
2. Limit tilt angles (ANGLE_MAX) and Loiter speed to conservative values for the whole test period
3. Unmanned tethered, GPS mode: compare flow-derived and GPS velocity in the logs (drift, noise)
4. Tethered hover: switch GPS → flow → GPS with the switch, with no position or attitude jump
5. Simulated GPS loss (receiver disconnected) while hovering on flow; separately, EKF failsafe behaviour
6. Surfaces and conditions: grass, soil, concrete, snow, water; day / dusk; dust and snow under full downwash
7. Heights 0.5–10 m: where flow quality degrades; behaviour near RNGFNDx_MAX
8. Compare the H-Flow lidar with the US-D1 and LW20/C, as input for the question of dropping the LW20/C
9. First free flights on flow only with ≥ 15 m of clear space all around

## Decisions
| Date | Decision | Rationale |
|---|---|---|
| | | |
