# 20 Propulsion

For baseline numbers see [00 Baseline Parameters and Decisions](00-baseline-parameters-and-decisions.md).

## Current state
- 4 coaxial T-Motor X-A16-24S modules (24S supply): per axis 2 × X-A16 KV35 motor, 2 × 24S FOC 260 A ESC, 2 × EZ6324 Ø1.6 m propeller
- Per axis: rated thrust 55–60 kg, maximum 132 kg (T-Motor bench data for the coaxial pair, so coaxial losses are already included), mass 13.18 kg ±2% with propellers and wires ([T-Motor](https://www.ligpower.com/product/x-a16-24s-uav-propulsion-system.html), confirmed 2026-12-26), 8 AWG power wires 2.4 m long, Ø80 mm mounting tube, ESC up to 126 V, DroneCAN / PWM (details in the technical specification, section 7)
- At MTOW 225 kg: ~56 kg per axis in hover (~1485 rpm), 42% of maximum, thrust-to-weight ≈ 2.35
- ESCs are part of the module, boxes on either side of the tube (per STEP)

- Per the T-Motor drawing, the motors in the module are tilted ±3° relative to the tube axis in opposite directions (the disk planes converge on one side of the module). The horizontal thrust components of the upper and lower propellers cancel each other (~0.14% loss of vertical thrust); the purpose is stronger yaw control through thrust vectoring. In the H-frame (tubes running laterally) the tilt acts fore/aft, with a 1.25 m arm to the yaw axis: ~0.065 m of yaw moment per 1 N change in rotor thrust, the same order as the propeller reaction torque. Wrong module orientation relative to rotation direction cancels yaw authority
- Orientation rule: the yaw moment from the tilt must add to the reaction torque. Left side: the rotor whose thrust tilts forward must spin counterclockwise (top view), the one tilting aft clockwise; right side: the opposite

### Motor pair orientation (fixed 2026-12-25)
The propeller planes of each pair converge toward the aircraft center: the front pairs converge rearward, the rear pairs forward. The angle between the propeller planes in a pair is 6° (3° per motor).

![Motor pair orientation, view from the right side](../images/motor-pair-orientation-right-side.svg)

*Diagram: the tilt is exaggerated, the overall module cant φ ≈ 5° forward is not shown. Blue: upper propellers, orange: lower propellers.*

Distance between the propeller planes at the disk edges: ~240 mm on the center side and ~410 mm on the outside (calculation: 2 × 163·cos 3° ∓ 2 × 800·sin 3°; 163 mm is from the tube axis to the propeller mid-plane, per STEP; assumed the same for the upper propeller).

Rotation directions, top view (CW clockwise, CCW counterclockwise); motor number in ArduPilot in parentheses:

| Module | Upper propeller | Lower propeller | Converges |
|---|---|---|---|
| Front left | CW (2) | CCW (5) | rearward |
| Front right | CCW (1) | CW (6) | rearward |
| Rear left | CCW (3) | CW (8) | forward |
| Rear right | CW (4) | CCW (7) | forward |

- The directions follow from the orientation rule above and match the OctoQuad X layout in the [ArduPilot code](https://discuss.ardupilot.org/uploads/short-url/sJoAe13QJ2sm6aMS7XfSvEM58TZ.cpp) (a copy of AP_MotorsMatrix.cpp from the forum; check against your firmware version before setup)
- Two mirrored module variants are needed, 2 of each (looking from the aircraft center outward along the tube): **A**: upper CW, converging to the left (front left and rear right); **B**: upper CCW, converging to the right (front right and rear left). A module cannot be flipped upside down instead of using the other variant: the converging side would change while the upper propeller would spin the same way, and the tilt would cancel yaw control
- With cant φ = 5°, the lower disk of the front pairs is tilted forward 8° and the upper one 2°; for the rear pairs it is the opposite. For front clearance this is the worse of the two options (see 10.2)

- EZ6324 propeller: one-piece carbon (non-folding), 2 blades, 0.64 kg, 24" pitch (T-Motor data). Per the EZ63 drawing: diameter 1600.2 mm (the website says 1612.9; we use the drawing), hub thickness 16 mm, hub length ~180 mm, max blade chord ~90 mm (estimated from scale), blade airfoil protrudes ~±8 mm past the hub faces (estimate); mounting: 4 × Ø6 on a Ø40 circle, Ø14 center bore, two 8 mm slots 58 mm apart

Manufacturer documentation (3D model, drawings) is available from T-Motor and is not redistributed in this repository.

## Open questions
1. **X-A16 rotation directions**: confirm with T-Motor before ordering whether 2 modules of variant A and 2 of variant B can be supplied (see "Motor pair orientation"), or whether we can change the rotation direction and swap the propellers ourselves. The orientation itself was decided on 2026-12-25
2. **EZ6324 propellers**: are upper and lower mirrored (CW/CCW) versions with the same pitch? Tightening torque and locking of the 4 × M6 bolts
3. **Module wires**: confirm with T-Motor where the 2.4 m is measured from and which end of the ESC they exit (it should be the end facing the frame, see 30). The module mass was settled on 2026-12-26: 13.18 kg, weigh on receipt
4. **Single motor failure**: can the aircraft hold on 7 motors (thrust of a module with one propeller, reaction torque imbalance, yaw control margin)?
5. **ESC and motor cooling** in hover in hot weather; routing of power wires along the booms through the hinge
6. **Module thrust bench tests**: thrust/current/rpm, vibration (together with the boom tests from 10)

## Decisions
| Date | Decision | Rationale |
|---|---|---|
| 2026-12-25 | The propeller planes of each pair converge toward the aircraft center; upper propellers: front left CW, front right CCW, rear left CCW, rear right CW; lower ones the opposite | The yaw moment from the 3° tilt adds to the propeller reaction torque; the directions match the standard OctoQuad X layout in ArduPilot. Converging outward would also work, but with reversed directions |
