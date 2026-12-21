# 20 Propulsion

For baseline numbers see [00 Baseline Parameters and Decisions](00-baseline-parameters-and-decisions.md).

## Current state
- 4 coaxial T-Motor X-A16-24S modules (24S supply): per axis 2 × X-A16 KV35 motor, 2 × 24S FOC 260 A ESC, 2 × EZ6324 Ø1.6 m propeller
- Per axis: rated thrust 55–60 kg, maximum 132 kg (T-Motor bench data for the coaxial pair, so coaxial losses are already included), mass with wires and propellers 13.18 kg (X-A16-24S page) or 11.61 kg (summary table), 13.2 kg used in calculations, Ø80 mm mounting tube, ESC up to 126 V, DroneCAN / PWM (details in the technical specification, section 7)
- At MTOW 225 kg: ~56 kg per axis in hover (~1485 rpm), 42% of maximum, thrust-to-weight ≈ 2.35
- ESCs are part of the module, boxes on either side of the tube (per STEP)

- Per the T-Motor drawing, the motors in the module are tilted ±3° relative to the tube axis in opposite directions (the disc planes converge on one side of the module). The horizontal thrust components of the upper and lower propellers cancel each other (~0.14% loss of vertical thrust); the purpose is stronger yaw control through thrust vectoring. In the H-frame (tubes running laterally) the tilt acts fore/aft, with a 1.25 m arm to the yaw axis: ~0.065 m of yaw moment per 1 N change in rotor thrust, the same order as the propeller reaction torque. Wrong module orientation relative to rotation direction cancels yaw authority
- Orientation rule: the yaw moment from the tilt must add to the reaction torque. Left side: the rotor whose thrust tilts forward must spin counterclockwise (top view), the one tilting aft clockwise; right side: the opposite

- EZ6324 propeller: one-piece carbon (non-folding), 2 blades, 0.64 kg, 24" pitch (T-Motor data). Per the EZ63 drawing: diameter 1600.2 mm (website says 1612.9; we use the drawing), hub thickness 16 mm, hub length ~180 mm, max blade chord ~90 mm (estimated from scale), blade airfoil protrudes ~±8 mm past the hub faces (estimate); mounting: 4 × Ø6 on a Ø40 circle, Ø14 center bore, two 8 mm slots 58 mm apart

Manufacturer documentation (3D model, drawings) is available from T-Motor and is not redistributed in this repository.

## Open questions
1. **Rotation directions and module orientation**: are the upper/lower motor directions fixed in the X-A16 (are CW/CCW variants available)? → orientation of each of the 4 modules per the rule above and the motor layout in ArduPilot (see 40). No longer affects frame geometry (Δh 450 mm covers both options), only yaw control
2. **EZ6324 propellers**: are upper and lower mirrored (CW/CCW) versions with the same pitch? Tightening torque and locking of the 4 × M6 bolts
3. **Module mass**: 13.18 or 11.61 kg, to be weighed (affects the mass budget: 4 modules = 46–53 kg)
4. **Single motor failure**: can the aircraft hold on 7 motors (thrust of a module with one propeller, reaction torque imbalance, yaw control margin)?
5. **ESC and motor cooling** in hover in hot weather; routing of power wires along the booms through the hinge
6. **Module thrust bench tests**: thrust/current/rpm, vibration (together with the boom tests from 10)

## Decisions
| Date | Decision | Rationale |
|---|---|---|
| | | |
