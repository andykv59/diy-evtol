# Octet eVTOL

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/octet-logo-dark.svg">
    <img src="images/octet-logo-light.svg" alt="Octet logo" height="90">
  </picture>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/octode-logo-dark.svg">
    <img src="images/octode-logo-light.svg" alt="Octode logo" height="90">
  </picture>
</p>

An open-source project to design and build a single-seat crewed eVTOL (electric vertical takeoff and landing aircraft) for private, non-commercial recreational flying.

The aircraft is named **Octet** (8 motors in 4 coaxial pairs). **Octode** is the small X500-based prototype used to work out the flight controller setup.

> **Safety notice.** This is an experimental, uncertified aircraft under active design. The documents here are working engineering notes, not a validated design. Calculations contain assumptions marked for verification by testing. Nothing in this repository has been flight-tested. Do not build or fly anything based on it without your own independent engineering review, testing and the approvals required where you live. You use this material entirely at your own risk.

## Key parameters

| Parameter | Value |
|---|---|
| Configuration | Coaxial octocopter (X8), elongated H-frame, pilot semi-reclined in the center |
| MTOW | 225 kg (pilot 85 kg) |
| Propulsion | 4 × T-Motor X-A16-24S coaxial modules (8 motors, 8 ESCs, 8 × 1.6 m EZ6324 propellers) |
| Frame | Welded 4130 chromoly steel space frame with a transverse roll hoop (~21.7 kg from the 3D model) |
| Booms | Steel 4130 center sections welded to the frame + folding carbon half-booms Ø80 × 2.5 mm; rear boom 190 mm higher than the front; transport width ~1.50 m |
| Battery | 24S Li-ion (21700 cells, candidate Molicel P50B) |
| Flight controller | CubePilot Cube Orange+ running ArduPilot |
| Speed | Cruise 60–70 km/h, maximum 100 km/h (software limit) |
| Landing gear | Four Ø50 × 80 mm rubber pads, design touchdown 0.9 m/s |
| Flight time | Target 15 min; current mass budget gives ~9 min |

See [00 Baseline Parameters and Decisions](docs/00-baseline-parameters-and-decisions.md) for the authoritative numbers and decision log.

## Status

Preliminary design of the full-size aircraft (frame model, strength analysis, bill of materials). A small X500-based coaxial prototype for working out the flight controller and ArduPilot setup is being assembled. Nothing has flown yet.

## Documentation

The project is organized into numbered work areas. Document 00 is the single source of truth for numbers; if another document disagrees, 00 wins.

| Document | Contents |
|---|---|
| [00 Baseline Parameters and Decisions](docs/00-baseline-parameters-and-decisions.md) | Key numbers, decision log, top-level open questions |
| [10 Airframe and Structure](docs/10-airframe.md) | Frame, booms, folding, landing gear |
| [10.1 Ø80 Boom Analysis](docs/10.1-boom-80mm-analysis.md) | Boom strength, stiffness and vibration analysis |
| [10.2 Frame Layout: Concept and Mass](docs/10.2-frame-layout-concept-and-mass.md) | Frame topology, joint requirements, frame mass by material |
| [10.3 Boom Mounting Joint](docs/10.3-boom-mounting-joint.md) | Boom-to-frame joint: clamps vs welded steel center section |
| [10.4 Boom Folding Hinge](docs/10.4-boom-folding-hinge.md) | Own and purchased folding hinges, folding geometry |
| [10.5 Frame Check for the New Boom Heights](docs/10.5-frame-check-new-boom-heights.md) | Frame shape, rubber pads, cockpit braces, pilot entry |
| [10.6 Overhead Pilot Protection](docs/10.6-overhead-pilot-protection.md) | Roll hoop selection and rollover analysis |
| [10.7 Mounting the Batteries, Electronics and Feet](docs/10.7-battery-electronics-and-feet-mounting.md) | Equipment layout, balance, cable routing, magnetic interference, display mount |
| [10.8 Frame Bill of Materials](docs/10.8-frame-bill-of-materials.md) | 4130 tube and sheet cut list |
| [10.9 Frame Strength Analysis](docs/10.9-frame-strength-analysis.md) | Flight loads, failures, parachute, falls, weld fatigue |
| [10.10 Boom Height Difference](docs/10.10-boom-height-difference-folding-options.md) | Boom height difference and folding options |
| [10.11 Bent Tubes Instead of Welding](docs/10.11-bent-tubes-instead-of-welding.md) | Where tube bending makes sense (rejected for the longerons) |
| [20 Propulsion](docs/20-propulsion.md) | T-Motor X-A16 modules, propellers, rotation directions |
| [30 Battery and Power](docs/30-battery-and-power.md) | Battery sizing and power |
| [40 Avionics and Control](docs/40-avionics-and-control.md) | Flight controller, sensors, GNSS, pilot display |
| [50 Safety and Testing](docs/50-safety-and-testing.md) | Safety systems and test plans |
| [60 Regulatory](docs/60-regulatory.md) | Regulatory questions (Ukraine) |
| [70 X500 Prototype](docs/70-x500-prototype.md) | Small coaxial prototype for flight controller and ArduPilot setup; parameter files in [prototype-x500/](prototype-x500/) |
| [90 Budget and Procurement](docs/90-budget-and-procurement.md) | Mass budget and purchasing list |
| [Technical Specification](docs/technical-specification.md) | Full aircraft specification |

## Third-party materials

Manufacturer documentation for purchased components (for example the T-Motor X-A16 3D model and EZ6324 propeller drawings) is not redistributed here. Get it from the manufacturer: [T-Motor X-A16-24S](https://shop.tmotor.com/products/x-a16-24-coaxial-uav-propulsion-system).

## License

- Hardware design and documentation: [CERN Open Hardware Licence Version 2, Strongly Reciprocal (CERN-OHL-S-2.0)](LICENSE).
- Firmware, configuration files and scripts: [GNU General Public License v3.0 (GPL-3.0-only)](LICENSE-CODE).

Unless a file states otherwise, files under `docs/` and `images/` are covered by CERN-OHL-S-2.0, and source code files are covered by GPL-3.0.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
