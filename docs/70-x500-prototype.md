# 70 X500 Prototype "Octode"

Octode is a small unmanned aircraft for working out the Cube Orange+ and ArduPilot. This is a separate work area: its numbers do not apply to the full-size aircraft and do not change document [00](00-baseline-parameters-and-decisions.md). The full-size aircraft referred to below is Octet.

## Current state (2026-12-27)
- Goal: work out the controller, control, sensors and failure handling on small motors before the full-size aircraft.
- Layout: 4×2 coaxial, OctoQuad X frame type, the same as the full-size aircraft.
- Stage: parts in transit. First job once the frame arrives: mounting the motors in pairs, because the stock X500 V2 is designed for 4 motors.
- The parameter file is ready and checked in the ArduCopter 4.7.3 simulator, not yet on hardware.

## Components
| Component | What we have | Data and conclusion |
|---|---|---|
| Frame | Holybro X500 V2 Frame Kit | 500 mm diagonal motor-to-motor, 610 g, Ø16 mm arms, 28 mm between plates, 215 mm landing gear ([Holybro](https://docs.holybro.com/drone-development-kit/px4-development-kit-x500v2)) |
| Motors ×8 | SpeedyBee 2807 1050KV | 47 g, M3 holes on 19 mm, 5 mm shaft, up to 56 A, 3–6S ([Pyrodrone](https://pyrodrone.com/collections/new-products/products/speedybee-2807-1050kv-6s-mario-fold-8-dc-motor)), 6–8" propeller |
| ESCs | SpeedyBee BLS 60A | 2 boards ordered (2026-12-27), 4 motors each. 3–6S, DShot300/600, 45.6 × 44 mm, 30.5 mm holes, 23.5 g ([Flying Tech](https://www.flyingtech.co.uk/product/speedybee-bls-60a-4in1-esc)). No telemetry ([manual](https://www.rcscomponents.kiev.ua/datasheets/20240119-F405_V4_Stack_Manual_EN.pdf)) |
| Controller | Cube Orange+ | Motors on MAIN 1–8 |
| Receiver | RadioMaster DBR4 | CRSF, 4.5–8.4 V, ELRS 3.3.2 from the factory ([RadioMaster](https://radiomasterrc.com/collections/new-collection/products/dbr4-dual-band-xross-gemini-expresslrs-receiver)) |
| Transmitter | RadioMaster TX15 | The internal module works on either 2.4 GHz or 900 MHz, not both at once ([TX15 Max review](https://oscarliang.com/radiomaster-tx15-max/)). Simultaneous dual-band operation of the DBR4 needs an external Nomad module |
| GPS, lidar, other | models not specified | Recommendation: use the ones selected in 40 (Here4, H-Flow, LW20/C), so that what is verified carries over to the full-size aircraft |

### To buy or confirm
- [ ] 8" propellers (e.g. Gemfan 8040): 4 CW + 4 CCW per set, get 3 sets.
- [ ] Holybro **PM02 V3 (12S)** power module, analog, with a Molex 6P cable (the Power Brick Mini is not in stock in Ukraine, 2026-12-27). Examples from Ukrainian shops: [977 UAH](https://prom.ua/ua/p2812841316-modul-pitaniya-pm02.html), [1150 UAH](https://prom.ua/ua/m-7343640805954889549-modul-zhivlennya-holybro.html).
- [ ] Y-harness: 1 × XT60 to two 14 AWG leads to the ESC boards. No distribution board needed.
- [ ] Two ESC → MAIN signal harnesses: 8-pin SH 1.0 mm on one end, servo connectors on the other.
- [ ] Adapter plate for the 30.5 mm holes of the two ESCs, power wires, motor wire extensions.

## Batteries: we fly on the 6S Li-ion packs we already have
No new battery is needed. At full thrust 6S is too strong for this mass, so thrust is limited by `MOT_SPIN_MAX = 0.7`.

| Battery | Takeoff mass | Hover current | Hover time (80%) | Use |
|---|---|---|---|---|
| 6S1P Samsung 50S, 5000 | ~2.4 kg | ~21 A (21 A per cell out of 25) | up to ~5 min, with heat monitoring | bench setup; in the air only a short calm hover |
| **6S2P Samsung 40T or Molicel P42A, 8000** | ~2.8 kg | ~26 A (13 A per cell out of 35–45) | ~15 min | **main flight battery** |
| 4S LiPo 1200 | ~2.1 kg | ~26 A (22C) | ~2 min | bench and short tethered hops |
| 6S LiPo 1300 | ~2.2 kg | ~18 A (14C) | ~3.5 min | thrust stand for one pair |

6S hover simulation:

| | No limit | `SPIN_MAX` 0.7, `SPIN_MIN` 0.08 |
|---|---|---|
| Hover throttle | 0.14 | 0.27 (6S1P), 0.30 (6S2P) |
| Motors | some at minimum speed, uneven | all even |

- The 0.08 output at minimum still has to be checked in Motor Test: all motors must start and run steadily.
- Do not change `MOT_SPIN_MAX` after AutoTune, because the gain will change.
- Li-ion thresholds: warning 19.8 V, critical 18.6 V under load. Refine from the sag in the logs.
- **6S1P is not the main flight battery.** The Samsung 50S is rated [25 A continuous](https://www.imrbatteries.com/samsung-50s-21700-5000mah-25a-battery), and an independent test recommends [no more than 20 A, because at 25 A the cell heated above 85 °C](https://www.e-cigarette-forum.com/threads/bench-test-results-samsung-50s-25a-5000mah-21700.975569). Hover already takes ~21 A, and after an ESC board failure ~26 A is needed. Check the temperature after every hop; do not fly above 60 °C.
- 6S2P has a large margin: [Samsung 40T 35 A](https://www.18650batterystore.com/collections/21700-batteries/products/samsung-40t), [Molicel P42A 45 A](https://www.18650batterystore.com/products/molicel-p42a?qv=Kj5iSnqku) per cell, pack rated 90 A per the seller. After an ESC board failure ~32 A, i.e. 16 A per cell.
- For 4S, load [battery-4s-lipo.param](../prototype-x500/battery-4s-lipo.param) on top of the base file.

Assumptions: [Gemfan 8040 bench data at 25.2 V](https://rcdrone.top/products/speedybee-2807-1050kv-6s-brushless-motor) (300 g at 1.8 A, 500 g at 3.4 A, maximum 2870 g); 15% coaxial loss (estimate); 10 W electronics. Battery masses assumed (450, 870, 140, 210 g), to be weighed. The rest of the aircraft ~1.95 kg: frame 610, motors 376, ESCs with wires ~200, propellers ~90, mounts ~320, Cube with carrier ~150, sensors, receiver and power ~200 g.

## Motors
![Motors, top view](../images/x500-motors-top-view.svg)

| Arm | Upper | Lower | Letters in Motor Test |
|---|---|---|---|
| Front right | 1, CCW | 6, CW | A, B |
| Rear right | 4, CW | 7, CCW | C, D |
| Rear left | 3, CCW | 8, CW | E, F |
| Front left | 2, CW | 5, CCW | G, H |

Numbers and directions are taken from the ArduCopter 4.7.3 code; they match document [20](20-propulsion.md).

- **ESC A drives the upper motors, ESC B the lower ones.** If one board burns out, a complete quadcopter remains. In simulation it held altitude: it sank 0.3 m, throttle rose to 50–57%.
- Change direction by swapping two motor wires. Software reversal on the Cube's MAIN outputs [did not work for one user](https://discuss.ardupilot.org/t/bi-directional-dshot-on-iomcu-its-here/108221).
- There will be no motor rpm in the logs: the Cube's MAIN outputs do not support bidirectional DShot, and AUX has only 6 outputs. Tune the vibration filter by throttle or FFT.

## Connections
| What | Where | Note |
|---|---|---|
| ESC A, S1–S4 and GND | MAIN 1–4 | **Do not connect the VBAT pin of the ESC connector to the Cube**: it carries battery voltage |
| ESC B, S1–S4 and GND | MAIN 5–8 | same |
| 1000 µF capacitor | at the input of each ESC board | included with the ESC |
| PM02 V3 | POWER1 | Molex 6P cable; check the pins with a multimeter before power-up |
| DBR4 | TELEM2 (SERIAL2) | 5 V, GND, TX↔RX crossed. Not RCIN |
| GPS | GPS1 or CAN | GPS on a mast, away from power wires |
| Lidar, flow | CAN, GPS2 (SERIAL4) or I2C | depending on the model |
| Telemetry or Raspberry Pi | TELEM1 | later, the pilot display mockup |

Receiver and transmitter: 2.4 GHz only at first. The major ELRS version must match (3.x with 3.x). The DBR4 sub-GHz band is sold with a 903.5–926.9 MHz range; check the permitted frequencies for Ukraine.

### Power: Holybro PM02 V3
![Power wiring](../images/x500-power-wiring.svg)

The module sits between the battery and the ESCs: all motor current passes through it, and the Cube gets 5 V and measurements.

| Segment | Connector | Wire |
|---|---|---|
| Battery → PM02 V3 | XT60 | 12 AWG |
| PM02 V3 → Y-harness → two ESCs | XT60, then soldered to the "+" and "−" pads of each ESC | common part 12 AWG, leads 14 AWG |
| PM02 V3 → Cube | Molex 6P from the kit. The Cube port has a [2.0 mm CLIK-Mate](https://www.unmannedtechshop.co.uk/blogs/knowledge-base/cubepilot-power-brick-mini-power-selection-module-guide) socket; the JST-GH cable from the kit does not fit | 15 cm |
| ESC → Cube | [SH 1.0 mm, 8 pins](https://www.getfpv.com/speedybee-60a-3-6s-blheli-s-4-in-1-esc-30x30.html) to MAIN servo connectors | only S1–S4 and GND |

- No distribution board needed: each 4-in-1 board distributes power to its own 4 motors. The frame kit does not include one in its [contents list](https://www.getfpv.com/holybro-x500-v2-frame-kit.html).
- The module supplies [5.2 V, up to 3 A](https://docs.px4.io/v1.18/en/power_module/holybro_pm02). This is enough for the Cube, DBR4, GPS and lidar through the Cube's ports. Power a Raspberry Pi from a separate 5 V BEC connected after the module.
- **Before connecting to the Cube for the first time**, apply the battery to the module without the Cube and measure the cable: pins 1–2 should give ~5.2 V, 5–6 GND, 3 current, 4 voltage ([POWER1 port](https://ardupilot.org/copter/docs/common-thecubeorange-overview.html)). A different pinout can burn the Cube.
- Scales: `BATT_VOLT_MULT = 18.182`, `BATT_AMP_PERVLT = 36.364` ([ArduPilot forum, PM02 V3 with Cube Orange](https://discuss.ardupilot.org/t/holybro-pm02-v3-with-a-cube-orange/109431)).
- Do not buy the PM02D or PM03D: they are digital (I2C), while the parameters here are for an analog module. The PM07 is electrically suitable but larger, and comes only with JST-GH cables.
- Do not power the servo rail: DShot needs only signal and GND.
- Current: the PM02 V3 board handles 60 A, but [its XT60 connector with wire is rated 30 A continuous and 60 A for up to a minute](https://cdn.shopify.com/s/files/1/0604/5905/7341/files/Holybro_PM02_v3_PowerModule_Manual.pdf). Hover on 6S2P is ~26 A, so check the connector temperature. During an ESC board failure ~32 A: land immediately.
- Each ESC gets its own 1000 µF (35 V) capacitor from the kit, as close to the pads as possible.
- `BATT_MONITOR = 4`. Check the voltage with a multimeter, and the current against the charge put back into the battery.
- First power-up through a smoke stopper. Before power-up, check the polarity, and with a multimeter that there is no battery voltage on the MAIN connectors.

## Coaxial motor mount (first job once the frame arrives)
The stock mount holds one motor per arm. A fitting is needed that clamps the Ø16 mm tube and holds two motors coaxially, propellers facing outward.

**Requirements (initial)**
| Parameter | Value | Source |
|---|---|---|
| Tube | Ø16 mm, measure the actual diameter | Holybro |
| Motor holes | 4 × M3 on 19 mm | motor data; measure |
| Propeller | Ø203 mm (8") | ~150 mm remain between adjacent propellers (354 mm spacing) |
| Distance between propeller planes | 85–100 mm | [the H/D 0.41–0.65 recommendation](https://eprints.soton.ac.uk/342834/) gives 83–132 mm. The full-size aircraft has 0.20 D: that close will not fit on the X500, the tube and motors are in the way |
| Load | 56 N per pair, 84 N ultimate (×1.5) | two motors at full 6S thrust without losses; the 0.7 limit gives extra margin |
| Rotation on the tube | not allowed: clamp plus a through pin or bolt | reaction torque and thrust difference |
| Mass | ≤ 80 g per arm | mass budget |
| Material | trial: PETG-CF or PA-CF print; flight: 2–3 mm carbon plates or aluminum with standoffs | stiffness, vibration, motor heat |
| Wires | both motors' wires exit along the arm, no contact with the propeller | |

**±3° tilt.** Make the first version without tilt. The second with interchangeable 3° wedges, to test the full-size aircraft's idea: tilt about the arm axis should add yaw moment. Rule: a CCW rotor pulls clockwise around the center, a CW rotor counterclockwise. The wrong side cancels yaw control.

**Off-the-shelf alternative:** [Tarot 16 mm coaxial mount](https://www.flyingtech.co.uk/product/tarot-16mm-anti-vibration-coaxial-motor-mount/), 93 g, £19.50, stated holes 16/19/25/27 mm. The site describes the hole pattern as triangular, so compatibility with the motor's 4 holes is uncertain.

**Measure when the frame arrives (photos and calipers)**
1. Outer and inner tube diameter, length of the free end of the arm.
2. Stock motor mount: removable or bonded, hole spacing. Sources disagree: 16×16 or 16×16 and 19×19 mm.
3. Distance from the arm axis to the ground and to the landing gear tubes in the lower propeller zone (a circle of radius ~102 mm around the motor axis).
4. Motor height from the base to the propeller plane, M3 thread depth, wire length.
5. Mass of each part.

## ArduPilot parameters
File: [x500-x8-base.param](../prototype-x500/x500-x8-base.param), for ArduCopter 4.7.3, 6S Li-ion and 8" propellers. Load, reboot, load again.

- Firmware: the regular `CubeOrangePlus`. The `-bdshot` variant gives nothing here, since it applies to AUX.
- `BRD_IO_DSHOT = 1`: DShot on MAIN ([ArduPilot](https://ardupilot.org/copter/docs/common-thecubeorange-overview.html)).
- `RC_OPTIONS = 8992`: 420 kbaud for ELRS, fewer status messages, Yaapu telemetry, throttle check before takeoff.
- Channels: 5 arm, 6 mode (Stabilize / AltHold / Loiter), 7 free (later GPS ↔ flow), 8 emergency motor stop.
- As on the full-size aircraft: 0.5 m/s landing and a 30 m ceiling.
- Disable the Cube's internal compass after connecting an external one, as in 40.

**Simulator check (2026-12-27).** All parameters except `BRD_IO_DSHOT` were accepted by the simulator; that one exists only on a real board, and its name was checked against the code. The aircraft model is simplified, so this does not verify PIDs or vibration.

| Test, 6S Li-ion, 10 m altitude | Result |
|---|---|
| Hover 6S1P / 6S2P | 27 / 30% throttle, all motors even |
| Upper motor 1 failure (6S1P) | tilt up to 5°, yaw up to 8°/s, then stable, 0.1 m altitude loss |
| Failure of the whole ESC board B (6S1P / 6S2P) | 0.3 m altitude loss, 50 / 57% throttle |
| Landing | 0.50 m/s |

On 4S (2.5 kg mass) a failure of lower motor 5 was also checked: tilt up to 6.7°, then stable.

## Test plan
Move on only when the condition is met. No propellers before stage 4.

| # | Stage | Condition to proceed |
|---|---|---|
| 1 | Cube on the bench: firmware, sensors, transmitter, channels | loss of link triggers failsafe, arm and emergency stop work |
| 2 | Motor mount: measurement, model, trial, 84 N static load | no rotation and no cracks |
| 3 | Assembly, first power-up through a smoke stopper, Motor Test A–H without propellers | numbers and directions per the table |
| 4 | Stand: thrust of one pair, 6S LiPo, up to 70% throttle | thrust curve, current, heating obtained; refine `MOT_THST_EXPO` |
| 5 | Tether, Stabilize, then AltHold | vibration < 30 m/s², no oscillation |
| 6 | Free hover, vibration filter, AutoTune | parameters and log recorded |
| 7 | GPS and Loiter, lidar for landing, flow | landing ≤ 0.5 m/s; GPS ↔ flow switching without a jerk |
| 8 | In-flight failures over a soft surface: GPS, lidar, link, one motor, ESC board | behavior matches expectations, update 50 |

Before stages 6–8, check whether flying is permitted at that location (wartime restrictions, see 60).

## What carries over to the full-size aircraft (Octet)
| Carries over | Does not carry over |
|---|---|
| Frame type, motor numbers and directions | PIDs, filters, accelerations |
| Modes, channels, failsafes, geofence | ESC protocol: DShot here, DroneCAN or PWM there |
| EKF logic, GPS ↔ flow, lidar, compass | Level of magnetic interference from current |
| Checklists and test sequence | Response time of large propellers |
| Display mockup over MAVLink | 24S battery behavior |

## Open questions
1. Battery masses.
2. GPS, lidar and other models.
3. PM02 V3 module: does the cable connector fit the POWER1 port?
4. Will this Cube Orange+ later go on the full-size aircraft? Recommendation: no, use a separate unit after the prototype's crashes.

## Decisions
| Date | Decision | Rationale |
|---|---|---|
| 2026-12-27 | A separate prototype on an X500 V2 frame, 4×2 coaxial | Owner's decision: work out the Cube Orange+ and ArduPilot on small motors |
| 2026-12-27 | We design the paired motor mounts ourselves as soon as the frame arrives | Owner's decision: the frame has no mounts for 8 motors in pairs |
| 2026-12-27 | Prototype name Octode, full-size aircraft name Octet | Owner's decision, details in 00 |
| 2026-12-27 | Fly on the existing 6S2P Li-ion with a thrust limit; do not buy a 4S ~5000 | Batteries already bought; in simulation the 0.7 limit removes uneven motor operation |
