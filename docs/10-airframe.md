# 10 Airframe and Structure

For baseline numbers see [00 Baseline Parameters and Decisions](00-baseline-parameters-and-decisions.md). Boom analysis: [10.1 Ø80 Boom Analysis](10.1-boom-80mm-analysis.md).

## Current state
- Elongated H-frame, space frame; rotors in the pilot's plane; pilot semi-reclined in the center
- Frame material: 4130 chromoly steel, welded
- MTOW 225 kg (see 00)
- Plan geometry: 2100 mm between booms, 2500 mm between module axes on a boom; overall 4100 × 3700 mm (propeller D 1.6 m); disc-to-disc gap 900 mm laterally, 500 mm longitudinally; blade tip to frame 250 mm; frame width at boom attachment points 400 mm
- Height offset: front boom lower, rear boom higher by Δh ≈ 450 mm. Set by the folding scheme (Option C); ≤ ~0.3 m is enough to keep the rear propellers out of the front propellers' wake, so there is margin
- Booms: 4 half-booms hinged near the frame (y ≈ 0.33 m from the centerline, vertical hinge axis); reach from hinge to module axis L ≈ 0.92 m; tube Ø80 × 2.5 mm, roll-wrapped prepreg, 0/±45/90 = 50/40/10, Tg ≥ 120–130 °C; module clamp 105 mm long, tube ends flush with it (52.5 mm past the module axis); tube tolerance Ø80 0/−0.1 for a clamp bore of Ø80 +0.1/+0.2
- Boom-with-module frequencies: bending ~16 Hz (below 1P in flight ≥ 19.7 Hz, supercritical design), torsion ≈ 34–40 Hz (window between 1P in cruise ~28 Hz and 2P in hover ~49.5 Hz)
- Folding, Option C: front half-booms fold back, rear ones forward, folded modules stack one above the other; blades (one-piece propellers) are locked parallel to the tube; transport size ~2.5 × 1.0 m. Module height with propellers ≈ 0.37 m (motor end faces ±160 mm + hub 16 mm + airfoil ~8 mm); distance between propeller mid-planes ≈ 0.335 m → ~80 mm margin between folded modules
- Motor cant φ ≈ 5° forward (module rotated about the tube axis), a consequence of the 60–70 km/h cruise speed; plus the motors' own ±3° tilt within the module (see 20)
- Landing gear: no separate skids; the aircraft rests on the lower part of the welded frame with small rubber feet (as on Jetson ONE, YIVTOL Zero); the rubber feet act as shock absorbers
- Static ground clearance of the lowest blade point, front boom: ≥ 450 mm

## Open questions
1. **Boom hinge** (next step): zero-play lock design; torsional stiffness ≥ 5–10 × that of the tube (≥ 130–260 kN·m/rad, ≤ 0.02–0.04° under 100 N·m); design for moments up to 1229 N·m limit (× 1.875 ultimate); tube socket ≥ 1.5–2 D with a bonded sleeve; cant φ locking; "locked" indication for the preflight inspection; mass
   - **Candidate (2026-12-19):** 7075 folding hinge for agricultural drones, Ø80 mm, Alibaba, $109–249 each, MOQ 1 (https://www.alibaba.com/x/1lBgY3x). The listing gives no mass, lock type or load rating; "Heavy Payload" without numbers. Designed for agricultural drones with boom moments several times lower → only a candidate to be checked. **Specification requested from the supplier (2026-12-19), awaiting reply.**
   - Questions to the supplier: (1) drawing/STEP, folding axis (vertical is required for Option C), tube insertion length (≥ 120–160 mm); (2) allowable bending and torsional moment, test data; (3) lock: dual, play take-up, "locked" indication; (4) mass, 7075-T6 certificate; (5) tube attachment (bonded / clamp / bolts) and compatibility with a 2.5 mm wall; ability to lock a cant of φ ≈ 5°.
   - Sample test (1 pc) if the answers are acceptable: static load up to 1.875 × 1229 ≈ 2.3 kN·m; twist measurement under 100 N·m (≤ 0.02–0.04°); zero play when locked; tap test of the boom with module on the hinge (torsional frequency 34–40 Hz); repeated folding cycles with inspection.
   - Fallback: in-house machined 7075-T6 fitting with AN bolts meeting the requirements above.
2. **Cant φ ≈ 5°**: confirm. Check: clearance of the lowest point of the front lower propeller including φ and ±3° (the disc edge drops by R·sin(φ ± 3°) ≈ 30–110 mm; do we still hold 450 mm?); forward drift at liftoff; pilot attitude in hover (≈ φ nose-up)
3. **Frame material and sections**: see [10.2 Frame Layout](10.2-frame-layout-concept-and-mass.md). Welded aluminium rejected (≈ same as thin-wall 4130); choice between thin-wall 4130 (~17 kg) and carbon tubes with bonded Al nodes (~11 kg). Flight time (13 or 15 min) depends on this
4. **Hinge-to-frame joint**: stiffness about y ≥ ~70 kN·m/rad (a regular truss node gives ~2.5 → torsional frequency would drop to ~14 Hz); box / shear panel; FEA. Or a justified "soft" variant ≤ 15 Hz
4a. **Parachute attachment and roll bar**: ~15–20 kN ultimate; **protection of the pilot's arms** from the discs (~0.2 m from the shoulders)
5. **Rubber feet**: model, stiffness, compression travel (include in the clearance), number and placement; 2 m/s hard landing without overloading the booms or the pilot
6. **Battery, seat and seat belt mounting**
7. **Module clamp on the tube**: bonded sleeves against ovalization, glass cloth / sealant between carbon and aluminium (galvanic corrosion), tightening torque
8. **Drag area f** (currently estimated at ~1 m²): affects disc tilt and power in forward flight
9. **Hardware checks**: weigh a module (13.18 or 11.61 kg); blade droop when parked (80 mm margin when folded); tap test of the boom with module and bench spin-up 700 → 2245 rpm (torsion 34–40 Hz, 2P at low thrust ~39–43 Hz); static boom load 1.5 × 1170 N

## Reference: wake-based method for the height offset Δh
The rear propeller is clear of the front propeller's wake if Δh ≥ d·tanφ_l + (c − g·tanχ)/cosφ_l, where d = 2.1 m; g = d − 2R = 0.5 m; c ≈ 0.16 m (margin); φ_l is the cant of the lower discs (φ ∓ 3°); tanχ = (v_i + V·sinθ)/(V·cosθ). Worst case is maximum speed: g·tanχ ≈ 175–180 mm ≈ c → Δh ≈ 2100·tanφ_l. At φ = 5°: 75 mm (both sides converging toward the nose) … 300 mm (one side turned). The adopted 450 mm covers both cases.

## Decisions
| Date | Decision | Rationale |
|---|---|---|
| 2026-12-16 | Boom folding Option C: hinges near the frame (y ≈ 0.33 m), front booms fold back / rear forward, module over module; Δh ≈ 0.45 m (rear higher); d = 2100 mm unchanged | Minimum transport size (~2.5 × 1.0 m); EZ6324 propellers are one-piece, so blades are locked parallel to the tube. Δh 0.45 m keeps the rear propellers out of the front wake with margin regardless of module orientation (≤ ~0.3 m needed) |
| 2026-12-16 | Boom Ø80 × 2.5 mm, 50/40/10, 2-blade propellers | Module I_y ≈ 0.3 kg·m² (propeller 0.64 kg) → torsional frequency 34–40 Hz in the window between 1P cruise (~28 Hz) and 2P hover (~49.5 Hz) |
| 2026-12-16 | Boom spacing in plan 2100 mm; module axis spacing on a boom 2500 mm (both booms) | Own calculation; consistent with 4.1 × 3.7 m overall size and 250 mm clearance to the frame |
| 2026-12-16 | Lowest blade point of the front boom ≥ 450 mm above ground (static) | Estimate: blade deflection 30–50 mm + grass/tussocks 150 mm + ground slope or landing with ~5° bank (~130 mm) + margin 100 mm ≈ 410–430 mm; no separate shock absorbers. For level pads without tall grass. Rubber foot compression is covered by the 100 mm margin; to be checked after the feet are selected |
| 2026-12-16 | Frame: 4130 chromoly steel, welded | Matches the technical specification (section 5) |
| 2026-12-16 | Landing gear: lower part of the frame with small rubber feet (as on Jetson ONE, YIVTOL Zero), no separate skids; rubber feet act as shock absorbers | Simplicity and low mass |
